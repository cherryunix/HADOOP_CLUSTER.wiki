#HADOOP配置指南 V1.0
##* 系统要求
在搭建HADOOP大礼包之前，请先在集群中每台机器上确认系统环境
>1. JDK（建议使用oracle-jdk），Scala，Python已正确安装，并配置环境变量，建议安装在/usr/lib目录下，每台机器的配置**应该相同**
>2. hostname有没有配置好（建议格式：name.domain.com），hostname设置要求：master机的hostname为hostname.xx.com;>>slave机为slave[i].xx.com；
>3. 有没有配置ssh免密码登陆。
>4. ssh_config和sshd_config的port设置是否相同
>5. 设置root可以远程登录

##* hadoop的安装
>先在master上安装，再把hadoop程序传到其他机器上
>安装步骤
>>1. 在([Hadoop主页](http://hadoop.apache.org/releases.html))下载2.7版本的binary文件，解压到安装目录（建议为/usr/local）
>>2. 把hadoop目录加到环境变量中
>>3. 设置

