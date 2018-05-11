## 一、MapReduce 概述

Hadoop MapReduce is a software framework for easily writing applications which process vast amounts of data (multi-terabyte data-sets) in-parallel on large clusters (thousands of nodes) of commodity hardware in a reliable, fault-tolerant manner. 
 * 源自于Google的MapReduce论文
* 有点：处理海量数据离线处理&易开发&易运行
* 缺点： 不擅长实时流式处理

wordcount: 统计文件中每个单词出现的次数

input     Splitting     Mapping      Shuffing       Reducing      Final result  
 ![](https://github.com/hekuang/hadoop/blob/master/Snipaste_2018-05-06_19-16-53.png)

### Map Reduce 阶段

* Map阶段 ： Map Tasksn    数据 > map  > shuff1.
* Reduce阶段： Reduce Tasks  
(input) <k1, v1> -> map -> <k2, v2> -> combine -> <k2, v2> -> reduce -> <k3, v3> (output)
### 核心概念
* Split : 交由MapReduce作业来处理的数据块，MapReduce中最小的计算单元（HDFS：blocksize，默认与Split一一对应）
* InputFormat
* OutputFormat
* Combiner
* Partitioner

![](https://github.com/hekuang/hadoop/blob/master/Snipaste_2018-05-08_10-50-27.png)

### MapReduce 架构1.x
![MapReduce 1.x 架构](https://github.com/hekuang/hadoop/blob/master/MapReduce%201.x%20%E6%9E%B6%E6%9E%84.png)
* JobTRacker : JT
>  作业管理者，将作业分解成一堆任务：Task（MapTask和ReduceTask）  
> 然后分配给TaskTracker运行   
>  作业监控，容错处理  （一定时间JT未收到TT心跳信息，TT可能挂了，TT上运行的会到其他TT上运行）

* TaskTracker： TT
> 任务的执行者，TT上执行Task
> 与JT进行交互：执行，启动，停止作业，发送心跳信息给JT

* MapTask
> 自己开发的map任务交由给Task处理
> 解析每条记录的数据，交给自己的map方法处理
> 将map的输出结果写到本地磁盘(有些作业只有map没哟reduce >>>　HDFS)

* ReduceTask
> 将Map Task输出的数据进行读取  
  按照数据分组传给我们自己变细的reduce方法处理  
  输出结果到HDFS  
>
### MapReduce 架构之 2.x
![MapReduce2.x](https://github.com/hekuang/hadoop/blob/master/Snipaste_2018-05-11_07-50-56.png)
使用IDEA Maven开发wc：
* 开发
* 编译 D:\Documents\Spark\hadooptrain>mvn clean package -DskipTests
* 上传 D:\Documents\Spark\hadooptrain\target>scp hadoop-train-1.0.jar hadoop@master:~/lib
* 运行 hadoop jar /home/hadoop/lib/hadoop-train-1.0-SNAPSHOT.jar com.imooc.hadoop.madreduce.WordCountApp hdfs://master:8020/hello.txt hdfs://master:8020/output/wc
**相同的代码，脚本再次执行报错 重复执行报错**
```
security.UserGroupInformation: PriviledgedActionException as:hadoop (auth:SIMPLE) cause:org.apache.hadoop.mapred.FileAlreadyExistsException: Output directory hdfs://master:8020/output/wc already exists
Exception in thread "main" org.apache.hadoop.mapred.FileAlreadyExistsException: Output directory hdfs://master:8020/output/wc already exists
```
1.手动删除输出文件  `hadoop fs -rm -r /output/wc`
2.通过代码

```java
 // 准备清理已存在的输出目录
        Path outputPath = new Path(args[1]);
        FileSystem fileSystem = FileSystem.get(configuration);
        if(fileSystem.exists(outputPath)){
            fileSystem.delete(outputPath,true);
            System.out.println("output file exists, but it has deleted");
        }

```
### MapReduce编程之Combiner

* 本地的reducer
* 减少Map Tasks输出的数据量以及数据网络传输量
* Combiner 案例开发
* **使用场景** : 求和，次数(不适合求平均等)

 ![](https://github.com/hekuang/hadoop/blob/master/combiner.png)

hadoop jar /home/hadoop/lib/hadoop-train-1.0-SNAPSHOT.jar com.imooc.hadoop.madreduce.CombinerApp hdfs://master:8020/hello.txt hdfs://master:8020/output/wc

### MapReduce编程之Partitioner
* Partitioner 决定MapTask输出的数据交由哪个Reduce Task处理
* 默认实现：分发的key的hash值对Reduce Task个数取模

 hadoop jar /home/hadoop/lib/hadoop-train-1.0-SNAPSHOT.jar com.imooc.hadoop.madreduce.PartitionerApphdfs://master:8020/partitioner hdfs://master:8020/output/partitioner

### MapReduce编程之 jobhistory

* 记录已经运行完的MapReduce信息到指定的HDFS目录下
* 默认为开启
sbin/mr-jobhistory-daemon.sh start historyserver

#### 开启聚合
在yarn-site.xml中添加  **需要重启yarn和jobhistory**
```
<!-- 开启日志聚合 -->
<property>
<name>yarn.log-aggregation-enable</name>
<value>true</value>
</property>
```
