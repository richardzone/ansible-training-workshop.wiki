## 任务

使用 Ansible 自动化安装好一台 Apache 服务器。

## Vagrant环境准备

Ansible需要一套主机集群作为部署对象, 在这里我们选择使用Vagrant启动一些虚拟机作为待配置的目标机器. 这里介绍如何准备一套合适的Vagrant环境.

###  软件准备

如果你已经安装好最新的Vagrant和VirtualBox，请略过此步骤。

- Vagrant: 非常简单,在<http://www.vagrantup.com/downloads>下载对应平台的安装包, 双击安装即可.
- Provider: Vagrant需要一个虚拟化软件作为Provider, Vagrant默认支持VirtualBox, 我们也推荐使用VirtualBox作为作业环境,可以在<https://www.virtualbox.org/wiki/Downloads>下载

Note： 如果网络环境不好，可以在<http://pan.baidu.com/s/1kUnHr2B>下载所需的软件。

### 预配置Vagrant

我们需要一个Vagrant配置文件来启动虚拟机, 这里我们使用最新版的Ubuntu作为目标系统环境, 需要运行下列命令来初始化一个配置文件.由于种种网络原因，我们推荐使用我们预先下载的存储在[云盘](http://pan.baidu.com/s/1kUnHr2B#path=%252Fansible-training-source)的virtualbox.box文件。

```bash
vagrant boxes add ubuntu/trusty64 [下载的vbox文件路径]  # 网络环境好忽略此步
vagrant init ubuntu/trusty64
```

### 配置虚拟机 IP

为了ansible能够有一个服务器的访问地址，我们需要给虚拟机设置一个ip。

上一步操作会在命令所在路径生成一个Vagrantfile配置文件，打开，将其中的

```ruby
# Create a private network, which allows host-only access to the machine
# using a specific IP.
# config.vm.network "private_network", ip: "192.168.33.10"
```

更改为

```ruby
# Create a private network, which allows host-only access to the machine
# using a specific IP.
config.vm.network "private_network", ip: "192.168.33.10"
```

### 启动虚拟机

在你生成的Vagrantfile配置文件所在目录运行下面命令, 第一次运行, Vagrant会去下载系统镜像, 可能耗时比较慢.

```bash
vagrant up
```

如果没有报错, 那么恭喜你, 本次作业的Vagrant环境和虚拟机,都配置完成. 大家可以单独输入`vagrant`命令熟悉下Vagrant的一些基本命令.

## Ansible CLI 安装
在Mac下，首先我们需要安装pip
```bash
sudo easy_install pip
```
然后我们使用pip安装ansible

```bash
sudo pip install ansible
```
这里安装比较简单，如果是其它的系统可以参考官方文档：[Installation](http://docs.ansible.com/ansible/intro_installation.html)

下面我们可以检查 Ansible 是否可以顺利通过 SSH 控制我们的 Vagrant 虚拟机。

首先创建 `inventory` 文件指定受控的主机列表和连接所用的登录信息，目前我们只有一台受控主机：

```
[apache]
192.168.33.10 ansible_user=vagrant ansible_ssh_pass=vagrant
```

然后运行命令：
```bash
ansible -m ping -i inventory all
```

看到 `SUCCESS` 字样说明 Ansible 可以顺利连接受控主机。

## 编写 Playbook

Playbook 是 Ansible 的自动化脚本。**你的任务是编写 Playbook，自动在 Vagrant 虚拟机上安装 Apache 服务器。**

## 运行 Playbook

运行：
```
ansible-playbook apache.yml -i inventory
```

如果 Playbook 执行成功，则浏览器打开 http://192.168.33.10/ 会显示出 Apache 的欢迎界面。

Note： vagrant创建的主机默认用户名和密码均为`vagrant`