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
	  	
	import com.dksou.freerch.stream.service.DKStreamProducerService;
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
### 方法名称：
### 方法名称：
### 方法名称：
### 方法名称：
### 方法名称：
### 方法名称：
### 方法名称：
### 方法名称：
