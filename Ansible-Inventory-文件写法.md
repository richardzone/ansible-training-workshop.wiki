Inventory 实际上就是一个文件，它包含了运行 Ansible 的受控端机器的列表。它类似如下样子：

```
[webservers]
foo.example.com
bar.example.com

[dbservers]
10.17.2.54
10.18.2.55
```

在你完成作业时，如果你使用 Vagrant 在本地启动虚拟机作为服务器，则你创建的 `inventory` 文件大概看起来会是这个样子：

```
[webserver]
192.168.33.10 ansible_ssh_user=vagrant ansible_ssh_private_key_file=${VAGRANTBOX_PATH}/.vagrant/machines/default/virtualbox/private_key
```

其中 `${VAGRANTBOX_PATH}` 是你的 `Vagrantfile` 文件所在目录。


有疑问可以参考官方文档：http://docs.ansible.com/ansible/intro_inventory.html