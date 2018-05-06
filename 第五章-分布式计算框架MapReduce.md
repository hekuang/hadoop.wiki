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

