### 方法名称：createTopic
> 方法作用：
	```  
	指定Kafka的broker创建指定队列。
	```  
</br>

> 方法签名：
	```  	
	createTopic(topicName,partitions,replicationFactor)
	```  
</br>

> 返回：
	```  
	空—正确，非空：错误信息
	```  
</br>

> 签名参数说明：
```  
topicName 队列名称
partitions 分区数量
replicationFactor topic中数据的副本数量

```  
</br>



> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.DKStreamProducerService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	import java.util.List;


	public class DKStreamPruducerClient {

	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    DKStreamProducerService.Client client;

	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);


		TMultiplexedProtocol dkStreamDataService = new TMultiplexedProtocol(tProtocol, "DKStreamProducerService");
		client = new DKStreamProducerService.Client(dkStreamDataService);

		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }

	    @Test
	    public void  createTopic() throws TException {

		String topicName = "testTopic10";
		int partitions = 1;
		int replicationFactor = 1;
		client.createTopic(topicName,partitions,replicationFactor);
	    }
	    }
	}



### 方法名称：queryAllTopic

> 方法作用：
	```  
	查询所有topic，包括已经被标记删除，还没有删除的topic。
	```  
</br>

> 方法签名：
	```  	
	List<String> queryAllTopic()
	```  
</br>

> 返回：
	```  
	list
	```  
</br>


> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.DKStreamProducerService;
import org.apache.thrift.TException;
import org.apache.thrift.protocol.TBinaryProtocol;
import org.apache.thrift.protocol.TMultiplexedProtocol;
import org.apache.thrift.protocol.TProtocol;
import org.apache.thrift.transport.TSocket;
import org.apache.thrift.transport.TTransport;
import org.apache.thrift.transport.TTransportException;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;

import java.util.List;


public class DKStreamPruducerClient {

    public static final String SERVER_IP = "localhost";
    public static final int SERVER_PORT = 9877;
    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
    TTransport tTransport;
    DKStreamProducerService.Client client;

    @Before
    public void Before() throws TTransportException {
        tTransport=new TSocket( SERVER_IP,SERVER_PORT );
        TProtocol tProtocol = new TBinaryProtocol(tTransport);


        TMultiplexedProtocol dkStreamDataService = new TMultiplexedProtocol(tProtocol, "DKStreamProducerService");
        client = new DKStreamProducerService.Client(dkStreamDataService);

        tTransport.open();
    }
    @After
    public void close(){
        tTransport.close();
    }

    @Test
    public void  createTopic() throws TException {

        String topicName = "testTopic10";
        int partitions = 1;
        int replicationFactor = 1;
        client.createTopic(topicName,partitions,replicationFactor);
    }







### 方法名称：deleteTopic
> 方法作用：
	```  
	删除指定队列。
	```  
</br>

> 方法签名：
	```  	
	deleteTopic(topicName)
	```  
</br>

> 返回：
	```  
	空—正确，非空：错误信息
	```  
</br>

> 签名参数说明：
```  
topicName 队列名称

```  
</br>



> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.DKStreamProducerService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	import java.util.List;


	public class DKStreamPruducerClient {

	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    DKStreamProducerService.Client client;

	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);
		TMultiplexedProtocol dkStreamDataService = new TMultiplexedProtocol(tProtocol, "DKStreamProducerService");
		client = new DKStreamProducerService.Client(dkStreamDataService);

		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }

	    @Test
	    public void  deleteTopic() throws TException {
		String topicName = "testTopic10";
		client.deleteTopic(topicName);
	    }
	}






### 方法名称：topicIsExists

> 方法作用：
	```  
	判断一个topic是否已经存在。
	```  
</br>

> 方法签名：
	```  	
	topicIsExists(String topicName)
	```  
</br>


> 签名参数说明：
```  
topicName 队列名称

```  
</br>



> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.DKStreamProducerService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;
	import java.util.List;
	public class DKStreamPruducerClient {
	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    DKStreamProducerService.Client client;

	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);


		TMultiplexedProtocol dkStreamDataService = new TMultiplexedProtocol(tProtocol, "DKStreamProducerService");
		client = new DKStreamProducerService.Client(dkStreamDataService);
		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }
	    @Test
	    public void  topicIsExists() throws TException {
		String topicName = "testTopic10";
		boolean b = client.topicIsExists(topicName);
		System.out.println("b->" + b);
	    }
	}








### 方法名称：streamDataToTopic

> 方法作用：
	```  
	发送一条String类型消息到指定的topic队列。
	```  
</br>

> 方法签名：
	```  	
	streamDataToTopic(String topicName, String key, String message)
	```  
</br>


> 签名参数说明：
```  
topicName: 队列名称
key: key名称,如果无可以指定null
message: 需要发送的消息

```  
</br>



> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.DKStreamProducerService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	import java.util.List;


	public class DKStreamPruducerClient {

	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    DKStreamProducerService.Client client;

	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);


		TMultiplexedProtocol dkStreamDataService = new TMultiplexedProtocol(tProtocol, "DKStreamProducerService");
		client = new DKStreamProducerService.Client(dkStreamDataService);
		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }
	    @Test
	    public void  streamDataToTopic() throws TException {
		for (int i = 0; i<3; i++){
		    client.streamDataToTopic("my-topic",Integer.toString(i),Integer.toString(i));
		}
	    }
	}



### 方法名称：StartHdfs

> 方法作用：
	```  
	kafka数据写入指定hdfs路径。
	```  
</br>

> 方法签名：
	```  	
	StartHdfs()
	```  
</br>


> 返回：
	```  
	空—正确，非空：错误信息
	```  

</br>



> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.JavaKafkaConsumerHighAPIHdfsService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	public class JavaKafkaConsumerHighAPIHdfsClient {

	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    JavaKafkaConsumerHighAPIHdfsService.Client client;

	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);
		TMultiplexedProtocol javaKafkaConsumerHighAPIHdfsService = new TMultiplexedProtocol(tProtocol, "JavaKafkaConsumerHighAPIHdfsService");
		client = new JavaKafkaConsumerHighAPIHdfsService.Client(javaKafkaConsumerHighAPIHdfsService);
		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }
	    @Test
	    public void  one(){
		try {
		    String startHdfs = client.StartHdfs();
		    System.out.println("startHdfs->" + startHdfs);
		} catch (TException e) {
		    e.printStackTrace();
		}
	    }
	}







### 方法名称：StartES

> 方法作用：
	```  
	kafka数据写入指定ES中。
	```  
</br>

> 方法签名：
	```  	
	StartES()
	```  
</br>


> 返回：
	```  
	成功信息，错误信息抛出
	```  

</br>

> 程序清单: 
	  	
	import com.dksou.fitting.stream.service.JavaKafkaConsumerHighAPIESService;
	import org.apache.thrift.TException;
	import org.apache.thrift.protocol.TBinaryProtocol;
	import org.apache.thrift.protocol.TMultiplexedProtocol;
	import org.apache.thrift.protocol.TProtocol;
	import org.apache.thrift.transport.TSocket;
	import org.apache.thrift.transport.TTransport;
	import org.apache.thrift.transport.TTransportException;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	public class JavaKafkaConsumerHighAPIESClient {

	    public static final String SERVER_IP = "localhost";
	    public static final int SERVER_PORT = 9877;
	    public static final int TIMEOUT = 300000;//容易连接超时 要增大时间
	    TTransport tTransport;
	    JavaKafkaConsumerHighAPIESService.Client client;
	    @Before
	    public void Before() throws TTransportException {
		tTransport=new TSocket( SERVER_IP,SERVER_PORT );
		TProtocol tProtocol = new TBinaryProtocol(tTransport);
		TMultiplexedProtocol javaKafkaConsumerHighAPIESService = new TMultiplexedProtocol(tProtocol, "JavaKafkaConsumerHighAPIESService");
		client = new JavaKafkaConsumerHighAPIESService.Client(javaKafkaConsumerHighAPIESService);

		tTransport.open();
	    }
	    @After
	    public void close(){
		tTransport.close();
	    }
	    @Test
	    public void  one(){

		try {
		    String startHdfs = client.StartES();
		    System.out.println("startHdfs->" + startHdfs);
		} catch (TException e) {
		    e.printStackTrace();
		}
	    }
	}








