## 安装docker
- rpm -Uvh http://dl.Fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
- yum -y install docker-io

## 启动docker
service docker start

## 加入开机启动
chkconfig docker on

## 从docker.io中下载centos镜像到本地 /var/lib/docker/graph
docker pull centos:latest

## 查看已下载的镜像
docker images

## 启动一个容器
docker run -i -t centos /bin/bash

