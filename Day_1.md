# 安装linux虚拟机，配置hadooop
## 修改hostname:
- vi hostnamectl set-hostname hadoop-node-01
- vi /etc/hosts
127.0.0.1   hadoop-noe-01
::1    hadoop-node-01
- reboot
## 修改hosts
- 192.168.226.128 hadoop-node-01 hadoop01
##关闭防火墙
- 关闭：systemctl stop firewalld.service
- 禁止开机启动：systemctl disable firewalld.service

## 服务器间的免密码登陆
- 配置host vi /etc/hosts  192.168.226.128 hadoop-node-01 hadoop01
- 生成密钥 ssh-keygen -t rsa 四次回车
- 将密钥拷贝到其他的服务器  ssh-copy-id hadoop02
- test 在hadoop01上生成文件 touch test.cn 拷贝至hadoop02 scp test.cn hadoop02:/root

## linux安卓rz sz 
- yum install lrzsz
- rz 从win 到 linux  sz 反之

## 配置JDK
- rz jdk 
- 解压： tar -zxvf jdk-8u````.tar.gz
- 修改配置文件 vi /etc/profile
- JAVA_HOME=/export/servers/jdk1.8.0_161    CLASSPATH=.:$JAVA_HOME/lib.tools.jar    PATH=$JAVA_HOME/bin:$PATH
- export JAVA_HOME CLASSPATH PATH
- 重载： source /etc/profile
- 验证： java -version

## 端口
- netstat -ntlp
## HDFS基本统计信息
- hdfs dfsadmin -report

