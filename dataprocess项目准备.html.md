本章节主要介绍了数据与大数据平台之间的导入导出，根据文中所讲解的方法，只要将数据和平台之间的参数一一对应正确，就可以完成数据与平台间的导入导出工作。

> 开发注意事项：

> 1.导入依赖Maven pom文件

```
        <dependency>
            <groupId>org.apache.thrift</groupId>
            <artifactId>libthrift</artifactId>
            <version>0.11.0</version>
        </dependency>
```

> 2.导入客户端类文件：

```
com.dksou.fitting.dataprocess.service.DataAnalysisService.java
com.dksou.fitting.dataprocess.service.DataCleanKerberosService.java
com.dksou.fitting.dataprocess.service.DataStaticKerberosService.java
com.dksou.fitting.dataprocess.service.DataStaticService.java
com.dksou.fitting.dataprocess.service.DedupeKerberosService.java
com.dksou.fitting.dataprocess.service.DedupeService.java
com.dksou.fitting.dataprocess.service.FormatFieldService.java
com.dksou.fitting.dataprocess.service.FormatRecService.java
com.dksou.fitting.dataprocess.service.SelectFieldService.java
com.dksou.fitting.dataprocess.service.SelectRecService.java
```
