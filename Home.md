# 第一章：大数据概述
![bigdate](https://upload-images.jianshu.io/upload_images/6344527-595a1a27404828ff.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
![]( https://upload-images.jianshu.io/upload_images/6344527-4b9a19ede0b91703.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

4V
量大，类多，价值，速度

**设计技术**
数据采集
数据存储
数据处理/分析/挖掘
可视化

**技术架构上带来的挑战**
实时性的技术挑战
经典数据库技术并没有考虑数据的多类别
对现有数据库管理技术的挑战
对网络架构，数据中心，运维的挑战
数据隐私
数据源复杂多样

**存储于分析**
容量    MapReduce

读写速度   Big Table

计算效率 GFS




如何学好


> 官网，官网，官网

> 英文，英文，英文

> 项目实战，对知识点进行巩固

> 社区活动：meetup，开源社区大会，线下沙龙

> 多动手，多练习，贵在坚持



# 第二章 初识Hadoop
### 用处
搜索引擎

基于日志分析

商业智能

数据挖掘



**核心组件之分布式文件系统HDFS**
扩展性，容错性，海量数量存储

将文件切分成指定大小的数据块，以多副本的方式存储在多个机器上   Block Repliction





**资源调度系统YARN**
（Yet Another Resource  Negotiator）

负责整个集群资源的管理和调度

扩展性，容错性，多框架资源统一调度


![](https://upload-images.jianshu.io/upload_images/6344527-53498b9f013a070a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)



******分布式计算框架MapReduce******
扩展性，容错性，海量离线数据处理

**狭义的Hadoop**

适合大数据分布式存储（HDFS)，分布式计算（MapReduce）和资源调度（YARN)的平台

**广义的Hadoop**

Hadoop 生态系统，每一个子系统解决一个特定的问题域

开源，社区活跃

MapReduce 后的计算框架

Hive  SQLquery

R语言

Mahout

pig

Oozie

Zookeeper 管理，分布式协调服务

Flume  Log Collector 日志收集，分布式的

Sqoop DataExchange

HBASE 数据库，



Hadoo常用发行版以及选择

Apache Hadoop  （后面会出现问题）

CDH ： Cloudera Distributed Hadoop（冲突少，）

HDP： Hortonworks Data Platform（）



第三章  分布式文件系统HDFS

普通的分布式：难以大数据处理（难以并行处理），节点存储不均匀。

HDFS： Hadoop Distributed File System

源于Google的GFS论文

发布于2003年，HDFS是GFS克隆版

设计目标：巨大的分布式文件系统 /
                   运行在普通硬件上 
                     易扩展，为用户提供性能不错的文件存储服务/ 



HDFS 架构：
1 Master（NameNode/ NN) 带 N 个 Slaves（DateNode/ DN）
A typical deployment has a dedicated machine that runs only the NameNode software.
The architecture does not preclude running multiple DataNodes on the same machine but in a real deployment that is rarely the case.

（HDFS/YARN/HBase 都是这样）

1个文件被拆分为多个Block

NN : 1.负责客户端请求的相应       
        2.负责元数据（文件的名称，副本系数，Block存放的DN）的管理

DN：1.存储用户的文件对应的数据库（Block）
        2.定期向NN发送心跳信息，汇报本身以及其所有Block信息和健康状况

The number of copies of a file is called the replication factor of that file  （副本因子，副本系数）

副本机制



副本


HDFS副本存放策略：


HDFS 环境搭建
1.jdk安装

2.ssh安装






























































































































