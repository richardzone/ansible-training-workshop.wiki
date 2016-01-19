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

### 配置虚拟器ip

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

下面我们可以用ansible命令检查一下
首先编辑ansible默认Inventory(受控资源列表)
```bash
sudo mkdir /etc/ansible
sudo vim /etc/ansible/hosts
```

然后运行命令：
```bash
ansible -m ping -u vagrant --ask-pass 192.168.33.10
```




## 编写 Playbook

Playbook 是 Ansible 的自动化脚本。DigitalOcean 有一篇非常好的[使用 Ansible 自动化部署 Apache 服务器](https://www.digitalocean.com/community/tutorials/how-to-configure-apache-using-ansible-on-ubuntu-14-04)的教程，强烈推荐完整阅读。

什么？你说太长不看？
以下是教程里面最终完成的 Ansible Playbook，我们帮你添加了一些中文注释（任何疑问请参看英文原版文档和 Ansible 官方文档）：
```
---
# Ansible 的语法是 YAML，注释以 "#" 开头
- hosts: apache                     # 指定脚本操作的是哪个服务器群组，这里群组是 Apache
  sudo: yes                         # Playbook 中的命令需要以 root 权限执行

  vars:
    http_port: 80
    domain: example.com

  tasks:                            # Playbook 的最小执行单元是一个 Task

    - name: install packages
      apt: name={{ item }} update_cache=yes state=latest    # apt 是 Ansible 内置的一个 module，功能是调用系统的 apt 包管理器
      with_items:                   # 这是 Ansible 中循环的语法，with_items 下面的两个值会被依次代入上面的命令中
        - apache2
        - git

    - name: enabled mod_rewrite
      apache2_module: name=rewrite state=present
      notify:
        - restart apache2

    - name: apache2 listen on port {{ http_port }}
      lineinfile: dest=/etc/apache2/ports.conf regexp="^Listen " line="Listen {{ http_port }}" state=present
      notify:
        - restart apache2

    - name: apache2 virtualhost on port {{ http_port }}
      lineinfile: dest=/etc/apache2/sites-available/000-default.conf regexp="^<VirtualHost \*:" line="<VirtualHost *:{{ http_port }}>"
      notify:
        - restart apache2

    - name: create virtual host file
      template: src=virtualhost.conf dest=/etc/apache2/sites-available/{{ domain }}.conf       # 创建网站配置

    - name: disable apache default site
      command: a2dissite 000-default.conf
      notify:
        - restart apache2

    - name: a2ensite {{ domain }}
      command: a2ensite {{ domain }}            # 调用 Apache 服务器自带的 a2ensite 命令启用上面的网站
      args:
        creates: /etc/apache2/sites-enabled/{{ domain }}.conf
      notify:
        - restart apache2

    - name: clone basic html template
      git: repo=https://github.com/do-community/ansible-apache-tutorial.git dest=/var/www/example.com update=no      # 调用 git 克隆一个示例网站

  handlers:
    - name: restart apache2
      service: name=apache2 state=restarted
```

最后把以上文件保存为 `apache.yml`。

上面的 Playbook 用到了 `virtualhost.conf` 文件作为 Apache 服务器的配置，所以需要创建该文件，内容如下：

```
<VirtualHost *:{{ http_port }}>
    ServerAdmin webmaster@{{ domain }}
    ServerName {{ domain }}
    ServerAlias www.{{ domain }}
    DocumentRoot /var/www/{{ domain }}
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

## 使用 Playbook 配置 Apache 服务器

别先急着运行程序，你需要一份inventory指定待部署的虚拟主机, 下面是一份配置文件, 在`apache.yml`所在目录存为`inventory`。

```ini
[apache]
192.168.33.10 ansible_user=vagrant ansible_ssh_pass=vagrant
```

然后在 Terminal 运行：
```
ansible-playbook apache.yml -i inventory
```

最后，如果 Playbook 执行成功，则浏览器打开 http://192.168.33.10/ 会显示出 `Greetings!` 字样。

Note： vagrant创建的主机默认用户名和密码均为`vagrant`