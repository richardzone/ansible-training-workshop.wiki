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
192.168.33.10 ansible_ssh_user=vagrant ansible_
```

然后运行命令：
```bash
ansible -m ping -i inventory all --ask-pass
```

看到 `SUCCESS` 字样说明 Ansible 可以顺利连接受控主机。
