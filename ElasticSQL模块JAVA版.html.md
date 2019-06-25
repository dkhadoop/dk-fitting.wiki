>* Elasticsql是一个基于calcite构建的sql引擎。基于clacite框架之上开发的一款查询elasticsearch的sql引擎，使用户直接利用sql语句就可以查询elasticsearch。

>*Elasticsql测试代码
```
package com.dksou.fitting.elasticsql.test;


import org.junit.Before;
import org.junit.Test;

import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;
import java.util.Properties;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;
import java.util.function.Function;

public class SQLTest {
    private String[] sqlArray = {
                 "select * from orderitems limit 18",
            "select * from doc limit 10"
    };

    private Properties properties = new Properties();



    @Before
    public void prepare() {
        String jsonPath = "E:\\freerch13\\fitting2\\test\\src\\main\\java\\com\\dksou\\fitting\\elasticsql\\test\\elasticsearch-zips-model3.json";
        if (jsonPath.startsWith("file:"))
            jsonPath = jsonPath.substring("file:".length());

        properties.put("model", jsonPath);
        //in order to use '!=', otherwise we can just use '<>'
        properties.put("conformance", "ORACLE_10");
        //set this but useless. wonder why
        properties.put("caseSensitive", "false");
    }

    @Test
    public void testSelect() {
        String sql = sqlArray[sqlArray.length - 1];
        System.out.println("sql: " + sql);
        CalciteUtil.execute(properties, sql, (Function<ResultSet, Void>) resultSet -> {
            try {
                ResultSetMetaData metaData = resultSet.getMetaData();
                int count = metaData.getColumnCount();
                while (resultSet.next()) {
                    StringBuffer str = new StringBuffer();
                    for (int i = 1; i <= count; ++i) {
                        System.out.print(metaData.getColumnLabel(i).toLowerCase() + ": " +
                                (resultSet.getObject(i) != null ? resultSet.getObject(i).toString() : "null") + "    ");
                    }
                    System.out.println(str.toString());
                }
            } catch (SQLException e) {
                e.printStackTrace();
            }
            return null;
        });
    }

//    @Test
    public void testConcurrentSelect() {
        ExecutorService executorService = Executors.newFixedThreadPool(sqlArray.length);
        for (String sql : sqlArray)
            executorService.execute(new QueryRunnable(properties, sql));
        try {
            executorService.awaitTermination(10, TimeUnit.SECONDS);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }

    public static class QueryRunnable implements Runnable {
        private Properties properties;
        private String sql;

        public QueryRunnable(Properties properties, String sql) {
            this.properties = properties;
            this.sql = sql;
        }

        @Override
        public void run() {
            CalciteUtil.execute(properties, sql, (Function<ResultSet, Void>) resultSet -> {
                try {
                    ResultSetMetaData metaData = resultSet.getMetaData();
                    int count = metaData.getColumnCount();
                    synchronized (SQLTest.class) {
                        System.out.println(Thread.currentThread().getName() + ", sql: " + sql);
                        while (resultSet.next()) {
                            for (int i = 1; i <= count; ++i)
                                System.out.print(metaData.getColumnLabel(i).toLowerCase() + ": " +
                                        (resultSet.getObject(i) != null ? resultSet.getObject(i).toString() : "null") + "    ");
                            System.out.println();
                        }
                      
                        System.out.println();
                        System.out.println();
                    }
                } catch (Exception e) {
                    e.printStackTrace();
                }
                return null;
            });
        }
    }

}
```
>* Elasticsqlweb是基于springboot开发的elasticsql的web页面。


>*启动类
```
 com.dksou.DkEssqlApplication
```
>*在浏览器直接访问项目即可。

