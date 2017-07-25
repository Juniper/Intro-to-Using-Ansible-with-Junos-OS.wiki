
# Table of Contents
1. [Juniper and Ansible](#juniper-and-ansible)
2. [Technical Use Cases](#technical-use-cases)
3. [Installing Ansible](#installing-ansible)
4. [Playbooks](#playbooks)
   1. junos_install_config
   2. junos_get_facts
   3. junos_commit

# Juniper and Ansible
Core vs. Juniper (pros and cons)

# Technical Use Cases

# Installing Ansible

Steps to install Ansible
Prereqs:
1. Python 2.6 or 2.7
2. [PyPi](https://pypi.python.org/pypi)
3. [PyEz](https://www.juniper.net/documentation/en_US/junos-pyez/topics/task/installation/junos-pyez-server-installing.html)
4. [Netconify](https://github.com/Juniper/py-junos-netconify)

As root user enter 
```
sudo pip install ansible    
sudo ansible-galaxy install Juniper.junos 
 ``` 
on the command line. 

To confirm that ansible is installed on your machine, enter: 
```
automation@automation:~$ ansible --version
ansible 2.1.0.0
  config file = /etc/ansible/ansible.cfg
  configured module search path = Default w/o overrides
```

Next, install the Junos modules for Ansible by typing in the command:  
```  
sudo ansible-galaxy install Juniper.junos
```
Once everything is installed, create a folder where you will save all of your playbooks. You will also want to create an inventory file (file extension is .inv) that defines the hosts and groups, otherwise, Ansible will use the host file in the etc/ansible/ folder. If you are writing your own inventory file, you will execute the playbook using the following command:
```
ansible-playbook -i inventory_file.inv playbook.yaml
```
# Playbooks

1. [junos_get_facts](https://github.com/Juniper/ansible-junos-examples/wiki/junos_get_facts)
2. [junos_commit](https://github.com/Juniper/ansible-junos-examples/wiki/junos_commit)
3. [junos_install_config](https://github.com/Juniper/ansible-junos-examples/wiki/junos_install_config)