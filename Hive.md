OLTP： 如银行转账  
OLAP： 如商品推荐系统  

模型：星形，雪花模型  

### 1.3 什么是Hive
* 建立在Hadoop HDFS上的数据仓库架构
* 可以进行数据的提取转化加载（ETL）
* 定义了简单的类似SQL查询语言，成为HQL，允许熟悉SQL的用户查询数据
* 允许熟悉MapReduce开发者的开发自定义mapper和reducer来处理内建的mapper和reducer无法完成的复杂的分析工作
* Hive 是SQL解析引擎，他将SQL语句转移成M/R Job然后再hadoop执行
* Hive 的表其实就是HDFS的目录/文件

### 2.1 
   Hive  元数据：存在数据库中——表明，分区及其属性，表的属性，表数据，所在的目录         
   HQL 执行过程：解析器——编译器——优化器                                                                                                                         