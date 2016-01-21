# 课前作业任务

## 任务目标

你的任务是编写一段简单的 Ansible Playbook（Ansible 的自动化脚本），并通过它自动化安装好一台 Apache 服务器（服务器可以使用 Vagrant 虚拟机）。

## 验收标准

假设你写的 Playbook 文件名是 `apache.yml`，inventory 文件名是 `inventory`，那么运行如下命令：
```
ansible-playbook apache.yml -i inventory
```
如果 Playbook 执行成功，则浏览器访问服务器（例如 http://192.168.33.10/ ）会显示出 Apache 的欢迎界面。

## 提示 & 参考文档

- 你可以用 Vagrant 启动一台虚拟机作为服务器，以供你的 Ansible 脚本自动化安装 Apache 软件包。Vagrant 安装方法[参见这里](https://github.com/richardzone/ansible-training-workshop/wiki/Vagrant%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87)
- Ansible CLI 的安装方法[参见这里](https://github.com/richardzone/ansible-training-workshop/wiki/Ansible-%E5%AE%89%E8%A3%85)
- Inventory 文件写法[参见这里](https://github.com/richardzone/ansible-training-workshop/wiki/Ansible-Inventory-%E6%96%87%E4%BB%B6%E5%86%99%E6%B3%95)
- Ansible Playbook 写法可以参见：
  1. [Ansible 官网文档](http://docs.ansible.com/ansible/playbooks_intro.html)
  2. [DigitalOcean 网站上一篇不错的教程](https://www.digitalocean.com/community/tutorials/how-to-create-ansible-playbooks-to-automate-system-configuration-on-ubuntu)