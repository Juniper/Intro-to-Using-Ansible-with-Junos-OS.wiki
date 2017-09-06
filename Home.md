![ansible image](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/blob/master/resources/ansible.png)

# Table of Contents
1. [Juniper and Ansible](#junos-os-and-ansible)
2. [Technical Use Cases](#technical-use-cases)
3. [Installing Ansible](#installing-ansible)
4. [Junos Ansible Module Keys](#junos-ansible-module-keys)
4. [Ansible and Junos Use Cases](#ansible-and-junos-os-use-cases)
   1. [Initial Installation](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Initial-Installation) 
   2. [Health Checks](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Health-Checks)
   3. [Provisioning](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Provisioning)
5. [FAQ](#faq)

# Junos OS and Ansible
There are multiple ways for the Junos OS and Ansible to work together.  Ansible includes [core modules](http://docs.ansible.com/ansible/latest/list_of_network_modules.html#junos) as part of the basic installation.  We decided to utilize the [Juniper provided modules](https://github.com/Juniper/ansible-junos-stdlib) because these modules are supported by Juniper and work with our routing, switching, and security platforms starting with release 12.3. 

# Technical Use Cases

Ansible can be used by both servers and network equipment. Currently, all 6 hardware platforms within Junos OS can utilize Ansible. 

Ansible is also very versatile and can be used for many different situations other than network infrastructure. Some examples include:

* Install a configuration on multiple devices
* Deploy an app or software on multiple devices
* Security patching on multiple devices
* Update an app, environment, etc. 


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
ansible 2.3.1.0
  config file = 
  configured module search path = Default w/o overrides
  python version = 2.7.6 (default, Oct 26 2016, 20:32:47) [GCC 4.8.4]
```
```  
automation@automation:~/ansible/gitProj$ ansible-galaxy list
- Juniper.junos, 1.4.2
```
Make sure there is an output for both commands. If not, the playbooks will not work. 

Once everything is installed, create a folder where you will save all of your playbooks. You will also want to create an [inventory file](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/blob/master/library/all.inv) (file extension is .inv) that defines the hosts and groups, otherwise, Ansible will use the host file in the /etc/ansible/ directory. If you are writing your own inventory file, you will execute the playbook using the following command:
```
ansible-playbook -i inventory_file.inv playbook_name.yaml
```

# Junos Ansible Module Keys

While each playbook task has different parameters, the keys stay consistent for all playbooks. These keys are
* name - name is optional but is highly recommended as it describes the task we will be executing.
* hosts - in our host file, we defined two groups: junos-tel and junos-ssh. These two groups can define either IP addresses or hostnames of our device. In my [example](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/blob/master/library/all.inv) both groups define the hostname of my device. 
* connection - we state that the connection is local which just means that all the tasks and handlers will be run on the Ansible control host. This is the only connection type Ansible for Junos supports.
* gather_facts - boolean value that says whether to get the host-specific fact variables from the target host.
* roles - way to automate include directory statements. So in the example playbooks listed below were including the directory Juniper.junos.
* vars_prompt - is an optional module key that defines certain variables needed to perform the task. Here, we need the username and password to log into the Junos device. Instead of prompting the user to input these variables you can also hardcode it in by changing vars_prompt to just vars. Click [here](http://docs.ansible.com/ansible/latest/playbooks_variables.html#variables-defined-in-a-playbook) for an example.

# Ansible and Junos OS Use Cases

This page will go over three different use cases.

1. Initial Installation
    * Pushing a configuration file after zeroising the device.
      [junos_install_config](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Initial-Installation)
2. Health checks
    * Getting device facts through ssh. [junos_get_facts](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Health-Checks)
3. Provisioning
    * Pushing two lines to the config and committing the changes. [junos_commit](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/Provisioning) 

# FAQ

Q: Does Ansible support Python 3.0?

A: Currently, Ansible does not support Python 3.0. To make sure your code will run smoothly make sure to install Python 2.X. For instructions on how to install Python 2.X on your machine click [here](https://wiki.python.org/moin/BeginnersGuide/Download). 

Q: Do I have to write different playbooks for different Junos OS hardware platforms?

A: No. As long as the devices are listed in your host file you include in your playbook, the playbook will work for any Junos OS platform. 

Q: What is the difference between core and galaxy modules? 

A: Core modules use NETCONF and/or SSH to connect to the device. Click [here](http://docs.ansible.com/ansible/latest/list_of_network_modules.html#junos) to see all current core modules.
Galaxy modules connect to the device with PyEz. Click [here](http://junos-ansible-modules.readthedocs.io/en/1.4.2/) to see all current galaxy modules. 