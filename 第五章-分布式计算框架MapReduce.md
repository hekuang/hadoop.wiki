## MapReduce 概述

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
 