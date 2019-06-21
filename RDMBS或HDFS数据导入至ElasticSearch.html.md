1. ### RDBMS数据导入至ElasticSearch

   > 方法签名

   `void dbToEs(String connect,String username, String password, String table, String esIpAndPort,String esClusterName, String esIndexName, String esTypeName, String numMappers, String where, String queueName)`

   > 返回

   `无返回值，失败项目抛出异常`

   > 方法参数说明

   ```
   connect:DBC连接字符串
   username：数据库用户名
   password: 数据库密码
   table:关系数据库表名，数据从该表中获取
   esIpAndPort: 连接elasticsearch的地址及端口（eg:192.168.1.126：9200，端口默认为9200
   esClusterName:为连接elasticsearch的集群名称
   esIndexName:为要导出到elasticsearch的索引名称
   esTypeName :为要导出到的类型名称
   numMappers:启动的map来并行导入数据，最好不要将数字设置为高于集群的节点数
   where : 从关系数据库导入数据时的查询条件，示例：–where “id = 2”
   queueName:指定MapReduce作业提交到的队列（为mapreduce.job.queuename此参数设置），默认default
   ```

   > 程序清单

   ```java
   package com.dksou.fitting.datasource.test;

   import com.dksou.fitting.datasource.service.DKESHandle;
   import org.apache.thrift.TException;
   import org.apache.thrift.protocol.TBinaryProtocol;
   import org.apache.thrift.protocol.TMultiplexedProtocol;
   import org.apache.thrift.protocol.TProtocol;
   import org.apache.thrift.transport.TSocket;
   import org.apache.thrift.transport.TTransport;
   import org.apache.thrift.transport.TTransportException;
   import org.junit.Before;

   public class DKESHandleClientTest {
       String serverIP = "192.168.1.71";
       int serverPort = 9870;
       TTransport transport;
       DKESHandle.Client client;


       @Before
       public void open() throws TTransportException {
           transport = new TSocket(serverIP, serverPort);
           transport.open();
           TProtocol protocol = new TBinaryProtocol(transport);
           TMultiplexedProtocol tMultiplexedProtocol = new TMultiplexedProtocol(protocol, "DKESHandleService");
           client = new DKESHandle.Client(tMultiplexedProtocol);
       }

       public void testdDbToEs() throws TException {
           String connect = "";
           String username = "";
           String password = "";
           String table = "";
           String esIpAndPort = "";
           String esClusterName = "";
           String esIndexName = "";
           String esTypeName = "";
           String numMappers = "";
           String where = "";
           String queueName = "";
           client.dbToEs(connect, username, password, table, esIpAndPort, esClusterName, esIndexName, esTypeName, numMappers, where, queueName);
       }
   }
   ```

2. ### HDFS数据导入至ElasticSearch

   > 方法签名

   `void hdfsToEs(String esIpAndPort, String esClusterName, String esIndexName, String esTypeName, String exportDir, String numMappers, String fileSeparator, String queueName)`

   > 返回

   `无返回值，失败抛出异常`

   > 方法参数说明

   ```
   esIpAndPort：连接elasticsearch的地址及端口（eg:192.168.1.126：9200，端口默认为9200
   esClusterName：为连接elasticsearch的集群名称
   esIndexName： 为要导出到elasticsearch的索引名称
   esTypeName：为要导出到的类型名称
   exportDir：要从hdfs导出的目录
   numMappers：启动的map来并行导入数据，最好不要将数字设置为高于集群的节点数
   fileSeparator： 指定各字段的分隔符，默认为英文逗号
   queueName：指定MapReduce作业提交到的队列（为mapreduce.job.queuename此参数设置），默认default
   ```

   > 程序清单

   ```java
   package com.dksou.fitting.datasource.test;

   import com.dksou.fitting.datasource.service.DKESHandle;
   import org.apache.thrift.TException;
   import org.apache.thrift.protocol.TBinaryProtocol;
   import org.apache.thrift.protocol.TMultiplexedProtocol;
   import org.apache.thrift.protocol.TProtocol;
   import org.apache.thrift.transport.TSocket;
   import org.apache.thrift.transport.TTransport;
   import org.apache.thrift.transport.TTransportException;
   import org.junit.Before;

   public class DKESHandleClientTest {
       String serverIP = "192.168.1.71";
       int serverPort = 9870;
       TTransport transport;
       DKESHandle.Client client;


       @Before
       public void open() throws TTransportException {
           transport = new TSocket(serverIP, serverPort);
           transport.open();
           TProtocol protocol = new TBinaryProtocol(transport);
           TMultiplexedProtocol tMultiplexedProtocol = new TMultiplexedProtocol(protocol, "DKESHandleService");
           client = new DKESHandle.Client(tMultiplexedProtocol);
       }

       //jdbc:sqlserver://192.168.4.155;username=sa;password=sa;database=pi --table=pi_item_master --target-dir /user/cloudcomputing/output -m 3
       public void testSqlServerToEs() throws TException {
           String connect = "";
           String table = "";
           String esIpAndPort = "";
           String esClusterName = "";
           String esIndexName = "";
           String esTypeName = "";
           String numMappers = "";
           String where = "";
           String queueName = "";
           client.sqlServerToEs(connect, table, esIpAndPort, esClusterName, esIndexName, esTypeName, numMappers, where, queueName);
       }
   }
   ```

3. ### SQL Server数据库数据导入至ElasticSearch

   > 方法参数说明

   `void sqlServerToEs(String connect, String table, String esIpAndPort,String esClusterName, String esIndexName, String esTypeName, String numMappers, String where, String queueName)`

   > 返回

   `无返回，失败则抛出异常`

   > 方法参数说明

   ```
   connect：JDBC连接字符串
   table：关系数据库表名，数据从该表中获取
   esIpAndPort：连接elasticsearch的地址及端口（eg:192.168.1.126：9200，端口默认为9200
   esClusterName：为连接elasticsearch的集群名称
   esIndexName：为要导出到elasticsearch的索引名称
   esTypeName：为要导出到的类型名称
   numMappers：启动的map来并行导入数据，最好不要将数字设置为高于集群的节点数
   where：从关系数据库导入数据时的查询条件，示例：–where “id = 2”
   queueName：指定MapReduce作业提交到的队列（为mapreduce.job.queuename此参数设置），默认default
   ```

   > 程序清单

   ```
   package com.dksou.fitting.datasource.test;

   import com.dksou.fitting.datasource.service.DKESHandle;
   import org.apache.thrift.TException;
   import org.apache.thrift.protocol.TBinaryProtocol;
   import org.apache.thrift.protocol.TMultiplexedProtocol;
   import org.apache.thrift.protocol.TProtocol;
   import org.apache.thrift.transport.TSocket;
   import org.apache.thrift.transport.TTransport;
   import org.apache.thrift.transport.TTransportException;
   import org.junit.Before;

   public class DKESHandleClientTest {
       String serverIP = "192.168.1.71";
       int serverPort = 9870;
       TTransport transport;
       DKESHandle.Client client;


       @Before
       public void open() throws TTransportException {
           transport = new TSocket(serverIP, serverPort);
           transport.open();
           TProtocol protocol = new TBinaryProtocol(transport);
           TMultiplexedProtocol tMultiplexedProtocol = new TMultiplexedProtocol(protocol, "DKESHandleService");
           client = new DKESHandle.Client(tMultiplexedProtocol);
       }
       public void testHdfsToEs() throws TException {
           String esIpAndPort = "";
           String esClusterName = "";
           String esIndexName = "";
           String esTypeName = "";
           String exportDir = "";
           String numMappers = "";
           String fileSeparator = "";
           String queueName = "";
           client.hdfsToEs(esIpAndPort, esClusterName, esIndexName, esTypeName, exportDir, numMappers, fileSeparator, queueName);
       }
   }
   ```
**[<上一章-本地文件与大数据平台之间导入导出>](本地文件与大数据平台之间导入导出.html) [<下一章-SQL工具类(sqlutils)模块JAVA版>](SQL工具类(sqlutils)模块JAVA版.html)**</br>

**[<回到-主页>](home)[<回到-用户开发使用手册java版>](用户开发使用手册java版.html) [<回到-数据源(datasource)模块java版>](数据源(datasource)模块java版.html)** 