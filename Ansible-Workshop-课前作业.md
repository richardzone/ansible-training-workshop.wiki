## Vagrant环境准备

Ansible需要一套主机集群作为部署对象, 在这里我们选择使用Vagrant启动一些虚拟机作为待配置的目标机器. 这里介绍如何准备一套合适的Vagrant环境.

###  软件准备

- Vagrant: 非常简单,在http://www.vagrantup.com/downloads下载对应平台的安装包, 双击安装即可.
- Provider: Vagrant需要一个虚拟化软件作为Provider, Vagrant默认支持VirtualBox, 我们也推荐使用VirtualBox作为作业环境,可以在https://www.virtualbox.org/wiki/Downloads下载

### 预配置Vagrant

我们需要一个Vagrant配置文件来启动虚拟机, 这里我们使用最新版的Ubuntu作为目标系统环境, 需要运行下列命令来初始化一个配置文件.

```bash
vagrant init ubuntu/trusty64
```

### 启动虚拟机

在你生成的Vagrantfile配置文件所在目录运行下面命令, 第一次运行, Vagrant会去下载系统镜像, 可能耗时比较慢.

```bash
vagrant up
```

如果没有报错, 那么恭喜你, 本次作业的Vagrant环境和虚拟机,都配置完成. 大家可以单独输入`vagrant`命令熟悉下Vagrant的一些基本命令.

## Ansible CLI 安装（明兴）

## 编写 Playbook（梓懿）

## 使用 Playbook 配置 Apache 服务器（一山）