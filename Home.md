#HADOOP配置指南 V1.0
##* 系统要求
在搭建HADOOP大礼包之前，请先在集群中**每台机器**上确认系统环境
>1. JDK（建议使用oracle-jdk），Scala，Python已正确安装，并配置环境变量，建议安装在/usr/lib目录下，每台机器的配置**应该相同**
>2. hostname有没有配置好（建议格式：name.domain.com），hostname设置要求：master机的hostname为hostname.xx.com;>>slave机为slave[i].xx.com；
>3. 有没有配置ssh免密码登陆。
>4. ssh_config和sshd_config的port设置是否相同
>5. 设置root可以远程登录
>6. 关防火墙，关SElinux
>7. 在hosts里面添加集群里所有机器的信息，也可以配置专门的dns服务器

##* hadoop的安装
>先在master上安装，再把hadoop程序传到其他机器上

>安装步骤
>>1. 在([Hadoop主页](http://hadoop.apache.org/releases.html))下载2.7版本的binary文件，解压到安装目录（建议为/usr/local）
>>2. 把hadoop目录加到环境变量中
>>3. 设置hadoop配置文件(位置 HADOOP_HOME/etc/hadoop)(样本均保存在本repo中)
>>3.1. 设置hadoop_env.sh
    `export JAVA_HOME=jdk安装目录`

>>3.2. 设置**core-site.xml**

>>3.3. 设置**hdfs-site.xml**

>>3.4. 设置**mapred-site.xml**

>>3.5. 设置**yarn-site.xml**

>>3.6. 设置slave文件

>4. 把hadoop复制到其他机器上，相同位置

##* Spark安装

>>在([Spark主页](http://spark.apache.org/downloads.html))下载对应hadoop版本的spark，解压复制到(usr/local)

>>把spark目录加到环境变量中

>>设置配置文件

>>**$SPARK_HOME/conf/spark-env.sh**

>>**$SPARK_HOME/conf/slaves**

>>配置完之后，把spark传到其他机器上

##*启动服务

>>`$HADOOP_HOME/bin/hdfs namenode -format`
>>`$HADOOP_HOME/sbin/start-all.sh`

>>`$SPARK_HOME/sbin/staart-all.sh`




