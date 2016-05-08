## 安装docker
- rpm -Uvh http://dl.Fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
- yum -y install docker-io

## 启动docker
service docker start

## 加入开机启动
chkconfig docker on

## 常用命令
| 命令 | 描述 |
| :-- | :-- |
| docker pull centos:latest | 从docker.io中下载centos镜像到本地 /var/lib/docker/graph |
| docker images | 查看已下载的镜像 |
| docker run -i -t centos /bin/bash | 启动一个容器 |
| docker imr image_id | 删除镜像 |
| docker rmi $(docker images | grep none | awk '{print $3}' | sort -r) | 删除所有镜像 |
| docker ps -a | 查看所有容器 |
| docker start container | 开启一个容器 |

