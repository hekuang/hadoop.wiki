### 卸载jdk 
`apt-get remove openjdk*`  
echo $JAVA_HOME

1. apt install  openjdk-9-jdk-headless


> 其实就是没有权限进行sudo，解决方法如下（这里假设用户名是cuser）：

> 1.切换到超级用户：$ su

> 2.打开/etc/sudoers文件：$vi /etc/sudoers

> 3.修改文件内容：

> 找到“root    ALL=(ALL)       ALL”一行，在下面插入新的一行，内容是“cuser   ALL=(ALL)       ALL”，然后在vi键入命令“wq!”保存并退出。

> 注：这个文件是只读的，不加“!”保存会失败。

> 4.退出超级用户：$ exit

> 5.可以尽情使用sudo了。

[https://blog.csdn.net/timothy93bp/article/details/77679000](Ubuntu16.04系统中创建新用户)


### cent os 防火墙
查询防火墙状态:  
[root@localhost ~]# service   iptables status

停止防火墙:  
[root@localhost ~]# service   iptables stop 

启动防火墙:  
[root@localhost ~]# service   iptables start 

重启防火墙:  
[root@localhost ~]# service   iptables restart 

永久关闭防火墙:  
[root@localhost ~]# chkconfig   iptables off

永久关闭后启用:  
[root@localhost ~]# chkconfig   iptables on

* 50070 无法访问 可以尝试关闭防火墙，再去访问

### 禁用SELINUX
目录： /etc/sysconfig/selinux     安全强化的liunx
* enforcing 记录并阻止 
* permissive 记录不阻止
* disable  禁用  
reboot重启后生效

### 时间同步  
cp /usr/share/zoneinfo/Asia/Shanghai  /etc/localtime 

### [Linux VPS 添加 SWAP 交换分区（虚拟内存）](http://codebay.cn/post/7494.html)

### IP设置
```
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```
 [ip与主机](http://ke.dajiangtai.com/index71.do)
ip地址     主机名 域名 别名 别名的域名。（第一排ipv4 ，第二排ipv6）
联通：保证每一台机器都有其他所有的ip对应关系
传送到各个主机：   
（如果报错，安装yum install -y openssh-clients） -y 代表直接确认    
scp /etc/hosts root@mslaves:/etc  