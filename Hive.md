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

### 2.1 HQL执行过程
   Hive  元数据：存在数据库中——表明，分区及其属性，表的属性，表数据，所在的目录         
   HQL 执行过程：解析器——编译器——优化器      
![Hive体系结构](https://upload-images.jianshu.io/upload_images/6344527-6a7357e21e2ff2b1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   

### 3.1 Hive 安装模式

    嵌入，本地，远程  
* 嵌入模式：Hive命令创建目录
* 本地模式&远程模式： 

### 4.1 Hive管理只CLI（命令行方式）
   如何进入： hive --service cli  
* 清屏：Ctrl+L 或者！clear
* 查看数据仓库中的表： show tables
* 查看数据仓库内置的函数： show functions
* 查看表结构： desc
* 查看HDFS上的文件 ： dfl -ls 目录
* 执行liunx操作： ！命令
* 执行HQL语句： select  from
*hive -S 静默模式，不显示调试信息  
* hive -e '命令'  直接执行，不进入hive

                                                                                                              