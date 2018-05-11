## YARN 产生背景
* MapReduce 1.x 存在问题：单点故障，节点压力大不易扩展  
* JobTracker : 负责资源管理和作业调度
* TaskTracker : 

 YARN : 不同计算框架可以共享同一个HDFS集群上的数据，享受整体的资源调度   
 XXX on YARN   Yet Another Rsesource Negotiator

## YARN 架构
 YARN 架构 
[http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html](http://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/YARN.html)

* ResouceManager ：RM   
   整个集群同一时间提供服务的RM只有**一个**，负责集群资源的统一调度和管理  
  监控NM， 一旦NM挂掉，该NM运行的任务需要告诉我们的AM来如何进行 处理
  处理客户端请求：提交一个作业，杀手一个作业  

* NodeManager : NM  
  整个集群有多个，负责本身节点资源管理和利用  
  定时向RM汇报本节点的资源使用情况  
  接受并处理来自RM的各种命令： 启动Container
  处理来自AM的命令
  单个节点的资源管理

* ApplicationMaster :　AM
  每一个应用程序对已个AM：MR、Spark。复制应用程序的管理  
  为应用程序向RM申请资源（core，memory），再分配给内部task  
  需要与NM通信，启动/停止task，task运行在container里，am也是

* Countainer  
  封装类CPU， Memory等资源的一个容器  
  是一个任务运行的抽象  

* Client
  提交作业  
  查询作业的运行进度  
  杀死作业  

## YARN执行流程

## YARN 环境搭建
[官网](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/SingleCluster.html)
* 本次版本 hadoop-2.6.0-cdh5.7.0
* yarn-site.xml      etc/hadoop/yarn-site.xml

```
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
      <property>
        <name>yarn.log-aggregation-enable</name>
        <value>true</value>
    </property>
```
* mapred-site.xml   etc/hadoop/mapred-site.xml  
cp mapred-site.xml.template to mapred-site.xml  
```
    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>
    <property>
        <name>mapreduce.jobhistory.address</name>
        <value>master:10020</value>
    </property>

         <property>
        <name>mapreduce.jobhistory.webapp.address</name>
        <value>master:19888</value>
    </property>

         <property>
        <name>mapreduce.jobhistory.done-dir</name>
        <value>/history/done</value>
    </property>

         <property>
        <name>mapreduce.jobhistory.intermediate-done-dir</name>
        <value>/history/done_intermediate</value>
    </property>
```
* 启动   $ sbin/start-yarn.sh
* 验证 ResourceManager - http://localhost:8088/
*　提交Mr作业到YARN上运行  
hadoop jar  /home/hadoop/app/hadoop-2.6.0-cdh5.7.0/share/hadoop/mapreduce/hadoop-mapreduce-examples-2.6.0-cdh5.7.0.jar pi 2 3



