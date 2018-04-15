安装linux虚拟机，配置hadooop
修改hostname:
step1:
vi hostnamectl set-hostname hadoop-node-01
step2:
vi /etc/hosts
127.0.0.1   hadoop-noe-01
::1    hadoop-node-01
step3:
reboot
修改hosts

关闭防火墙
关闭：systemctl stop firewalld.service
禁止开机启动：systemctl disable firewalld.service

