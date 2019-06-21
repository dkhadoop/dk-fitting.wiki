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
com.dksou.fitting.datasource.service.DKDBConf.java
com.dksou.fitting.datasource.service.DKDBInput.java
com.dksou.fitting.datasource.service.DKDBOutput.java
com.dksou.fitting.datasource.service.DKESHandle.java
com.dksou.fitting.datasource.service.DKFILEConf.java
com.dksou.fitting.datasource.service.DKFileInput.java
com.dksou.fitting.datasource.service.DKFileOutput.java
com.dksou.fitting.datasource.service.FileData.java
com.dksou.fitting.datasource.service.ResultEntity.java
```

**[<下一章-关系型数据库与大数据平台之间的数据导入导出>](关系型数据库与大数据平台之间的数据导入导出.html)** </br>

**[<回到-主页>](home)     [<回到-用户开发使用手册java版>](用户开发使用手册java版.html) [<回到-数据源(datasource)模块java版>](数据源(datasource)模块java版.html)** 