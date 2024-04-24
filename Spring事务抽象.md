## Spring事务抽象概述 ##
### JDBC事务时代

我们先回到开始，看看如何使用JDBC事务

```java
Connection connection;
try {
    //1.加载数据库驱动程序
    Class.forName("com.mysql.jdbc.Driver");
    //2.获得数据库连接
    connection = DriverManager.getConnection(url, username, password);
    //3.开启事务
    connection.setAutoCommit(false);
    //4.执行CRUD
    Statement sql = connection.createStatement();
    sql.executeUpdate("UPDATE xx ....");
    sql.executeUpdate("UPDATE xx ....");
    //5-1.提交事务
    connection.commit();    
} catch (SQLException e) {
    e.printStackTrace();
    try{
        //5-2.回滚
        connection.rollback();
    } catch (SQLException ex){
        ...
    }
} finally {
	try {
            //6.关闭连接
            connection.close();
   	} catch (SQLException e) {
            ...
        }
  }
}

```

痛点：

1. 要写很多代码重复这个过程
2. 需要显式事务控制
3. .需要显式异常处理

### Spring事务

- Spring 针对 Java Transaction API (JTA)、JDBC、Hibernate 和 Java Persistence API
(JPA) 等事务 API，实现了一致的编程模型
- Spring 的声明式事务功能更是提供了简洁的事务配置方式
- 大多数Spring Boot 项目只需要在方法上标记 @Transactional注解即可一键开启方法的事务配置
- Spring事务本质还是数据库对事务的支持，数据库不支持事务，Spring就无法提供事务功能

## Spring事务抽象原理详解
Spring的事务抽象是用统一的抽象来处理不同数据访问技术的事务处理，帮助我们开启事务和关闭事务

### 事务抽象的核心接口

#### PlatformTransactionManager

```java
public interface PlatformTransactionManager {

    TransactionStatus getTransaction(TransactionDefinition definition) throws TransactionException;

    void commit(TransactionStatus status) throws TransactionException;

    void rollback(TransactionStatus status) throws TransactionException;
}
```



| 类型      | 对应实现                     |
| --------- | ---------------------------- |
| JDBC      | DataSourceTransactionManager |
| JPA       | JapTransactionManager        |
| Hibernate | HibernateTransactionManager  |
| JTA       | JtaTransactionManager        |

DataSourceTransactionManager, HibernateTransactionManager, JtaTransactionManager都是它的实现类

这是种常见的编程思想，定义好方法，然后对于不同的情况做不同的实现，装配时选择特定的实现

事务管理器使用案例：

```java
@Configuration
public TransactionManagerConfiguration {
    @Bean
    public PlatformTransactionManager transactionManager(@Qualifier("defaultDatasource") DataSource datasource){
	JpaTransactionManager transactionManager = new JpaTransactionManager();
    	transactionManager.setDataSource(datasource);
    	return transactionManager;
    }
}
```

#### TransactionDefinition

定义与Spring兼容的事务属性的接口

四个主要属性：

- Propagation：Spring事务的传播属性

- Isolation: 事务隔离属性

- Timeout：事务超时属性

- Read-only：只读事务标志

Spring事务的传播属性, 就是定义在存在多个事务同时存在的时候，spring应该如何处理这些事务的行为。

| 常量                      | 值   | 常量解释                                                     |
| :------------------------ | ---- | :----------------------------------------------------------- |
| PROPAGATION_REQUIRED      | 0    | 支持当前事务，如果当前没有事务，就新建一个事务，是 Spring 默认的事务传播属性 |
| PROPAGATION_REQUIRES_NEW  | 1    | 新建事务，如果当前存在事务，把当前事务挂起。新建的事务将和被挂起的事务没有任何关系，是两个独立的事务，外层事务失败回滚之后，不能回滚内层事务执行的结果，内层事务失败抛出异常，外层事务捕获，也可以不处理回滚操作 |
| PROPAGATION_SUPPORTS      | 2    | 支持当前事务，如果当前没有事务，就以非事务方式执行           |
| PROPAGATION_MANDATORY     | 3    | 支持当前事务，如果当前没有事务，就抛出异常                   |
| PROPAGATION_NOT_SUPPORTED | 4    | 不支持事务，如果当前存在事务，就把当前事务挂起               |
| PROPAGATION_NEVER         | 5    | 不支持事务，如果当前存在事务，则抛出异常                     |
| PROPAGATION_NESTED        | 6    | 如果一个活动的事务存在，就在当前事务里面再起一个事务。如果没有活动事务，则按REQUIRED属性执行。它使用了一个单独的事务，这个事务拥有多个可以回滚的保存点。内部事务的回滚不会对外部事务造成影响。只对DataSourceTransactionManager事务管理器有效 |

事务隔离属性

| 常量                       | 值   | 脏读 | 不可重复读 | 幻读 | 解释                                                         |
| :------------------------- | ---- | ---- | ---------- | ---- | :----------------------------------------------------------- |
| ISOLATION_DEFAULT          | -1   |      |            |      | PlatfromTransactionManager 默认的隔离级别，使用数据库默认的事务隔离级别 |
| ISOLATION_READ_UNCOMMITTED | 1    | yes  | yes        | yes  | 事务最低的隔离级别，充许另外一个事务可以看到这个事务未提交的数据。这种隔离级别会产生脏读，不可重复读和幻像读 |
| ISOLATION_READ_COMMITTED   | 2    | no   | yes        | yes  | 保证一个事务修改的数据提交后才能被另外一个事务读取。另外一个事务不能读取该事务未提交的数据 |
| ISOLATION_REPEATABLE_READ  | 3    | no   | no         | yes  | 这种事务隔离级别可以防止脏读，不可重复读。但是可能出现幻像读 |
| ISOLATION_SERIALIZABLE     | 4    | no   | no         | no   | 最高代价但最可靠的事务隔离级别，事务被处理为串行化执行       |

#### TransactionStatus

```java
public interface TransactionStatus extends TransactionExecution, SavepointManager, Flushable {

    boolean hasSavepoint();

    @Override
    void flush();

}
```

### 声明式事务
#### 做法
使用@Transactional注解表明需要事务支持,基于AOP实现
```java
@Transactional
public void doSomething(Long  id, String name) {
    //数据库操作
}
```

#### 基本原理
1. 在相关的类和方法上加上@Transactional表明需要事务支持
2. Spring启动时生成相关的bean，扫描带有@Transactional的类和方法并为这些类和方法生成代理，AOP与事务性元数据的组合产生了一个AOP代理，该代理将TransactionInterceptor与适当的TransactionManager实现结合使用，并根据@Transaction的相关参数进行相关配置注入，在代理中实现开启正常提交事务和异常回滚事务的操作
3. 以MySQL为例，真正的数据库层事务提交和回滚是通过binlog/redo log实现

![Spring Transaction](https://docs.spring.io/spring/docs/current/spring-framework-reference/images/tx.png)

**补充：AOP代理简介**

AOP的两种实现：
1. JDK动态代理：代理对象必须实现接口，利用反射机制生成一个实现代理接口的匿名类
2. Cglib代理：字节码生成库，不需要有接口，为了解决接口依赖的代理问题，对代理对象类的class文件加载进来，通过修改其字节码生成子类来处理

JDK动态代理使⽤⽅法
1. 提供⼀个基础的接口，作为被调⽤类型和代理类之间的统⼀入口
2. 实现InvocationHandler，对代理对象⽅法的调⽤，会被分派到其invoke ⽅法来真正实现调⽤
3. 通过 Proxy类，调⽤其newProxyInstance ⽅法，⽣成⼀个实现了相应基础接口的代理类实例

## 在SpringBoot中使用声明式事务

### 基本用法

在SpringBoot中使用声明式事务只需两步：

1. 在Application上加@EnableTransactionManagement

2. 在对应想开启事务管理的类或方法上添加@Transactional注解


#### 实验1：不加@Transactional

1. 修改RecordTagMappingDaoImpl中的batchInsertRecordTagMapping方法,使其直接抛异常

```java
@Override
public void batchInsertRecordTagMapping(List<Tag> tags, Long recordId) {
    throw new RuntimeException("Throw exception after insertRecord.");
}
```

2. 创建一条新记录

```json
POST http://localhost:8080/v1.0/records
{
    "userId": 2,
    "amount": 10000.5,
    "note": "testing transaction",
    "category": "INCOME",
    "tagList": [
        {
            "id": 2
        },
                {
            "id": 6
        }
    ]
}
```

3. 查询数据库`hcas_record`表，可以观察到有新条目插入

```sql
select * from hcas_record where user_id = 2;
```

4. 用`hcas_record`里面新条目的`record_id` (我们的上一条结果record id为22）查询`hcas_record_tag_mapping`，发现并没有任何新条目产生（因为抛异常了，没有插入是正常行为）

```sql
select * from hcas_record_tag_mapping where record_id = 22;
```

**结论：当执行两个sql中出错时，没有@Transactional会产生脏数据**

#### 实验2：加@Transactional

1. 修改RecordTagMappingDaoImpl中的batchInsertRecordTagMapping方法,使其直接抛异常

```java
@Override
public void batchInsertRecordTagMapping(List<Tag> tags, Long recordId) {
    throw new RuntimeException("Throw exception after insertRecord.");
}
```

2. 创建一条新记录

```json
POST http://localhost:8080/v1.0/records
{
    "userId": 2,
    "amount": 10000.5,
    "note": "testing transaction",
    "category": "INCOME",
    "tagList": [
        {
            "id": 2
        },
                {
            "id": 6
        }
    ]
}
```

3. 查询数据库`hcas_record`表，可以观察到没有新条目插入

```sql
select * from hcas_record where user_id = 2;
```

4. 查询`hcas_record_tag_mapping`，发现也没有任何新条目产生（因为抛异常了，没有插入是正常行为）

```sql
select * from hcas_record_tag_mapping where record_id = 22;
```

**结论：当执行两个sql中出错时，有@Transactional不会产生脏数据即使第一条sql可以正常执行**

