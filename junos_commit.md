# junos_commit
- video

This module performs a commit on the Junos device. There are multiple parameters that can be included in this task, however, the only parameter that is required is the host. The optional parameters are comment, confirm, logfile, passwd, port, timeout, and user. 

In the example below, we first give our playbook a name. In this case, the name is "Commit." The name is optional but is highly recommended as it describes the task we will be executing. 

Next, we define the host to be junos-all. In our host file, we defined a group called junos-all which includes the IP of the Junos device we are using. This is how the playbook knows which device to perform the task on. 

Next, we state that the connection is local which just means that all the tasks and handlers will be run on the Ansible control host. This is the only connection type Ansible for Junos supports. 

The line after is roles. This is just a way to automate include directory statements. So in the example below were including the directory Juniper.junos. 

The vars_prompt defines certain variables needed to perform the task. Here, we need the username to log into the junos device and password. 

Lastly, we have the tasks. In the example below we only have one task called "confirm the commit" which just uses the "junos_commit" command on the junos device. In order to commit, the hostname, username, and password is all passed in and populates the Jinja template. Then the commit is executed and the result is outputted on the screen of whether the commit was successful or not. 
  

To execute the commit, run the following line:
```
ansible-playbook -i all.inv commit.yaml
```
when all.inv is the inventory file and commit.yaml is the playbook. 
```
---
- name: Commit
  hosts: junos-all
  connection: local
  gather_facts: no
  roles:
    - Juniper.junos
  vars_prompt:
    - name: ADMUSER
      prompt: Username
      private: no
    - name: ADMPASS
      prompt: password
      private: yes
  tasks:
    - name: Confirm the commit
      junos_commit:
        host: "{{ inventory_hostname }}"
        user: "{{ ADMUSER }}"
        passwd: "{{ ADMPASS }}"
        comment: "commit confirmed
```
Output:
```
PLAY [Commit] ******************************************************************

TASK [Confirm the commit] ******************************************************
changed: [10.164.1.92]

PLAY RECAP *********************************************************************
10.164.1.92                : ok=1    changed=1    unreachable=0    failed=0   
```
If you connect to your device and execute the command: show system commit on the command line, you should see your commit in the list of commits.




