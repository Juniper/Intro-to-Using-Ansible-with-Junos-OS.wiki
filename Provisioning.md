# Provisioning: junos_commit

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/a-oqF17ssgg/0.jpg)](https://www.youtube.com/watch?v=a-oqF17ssgg)

This module performs a commit on the Junos device. There are multiple parameters that can be included in this task, however, the only parameter that is required is the host. The optional parameters are comment, confirm, logfile, passwd, port, timeout, and user. 

In the example below, we have two tasks. To execute both tasks we connect to the device using the management port. The first one adds two lines of set commands to the device's configuration (click [here](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/wiki/junos_install_config) to get a more in depth explanation of junos_install_config). To see the set commands, click [here](https://github.com/Juniper/Intro-to-Using-Ansible-with-Junos-OS/blob/master/library/newUser.set). 

The second task utilizes the "junos_commit" command to save the changes to the configuration file. In order to commit, the hostname, username, and password is all passed in and populates the Jinja template. Then the commit is executed and we give the device 5 minutes maximum to confirm that the commit occurred. Finally, the result is outputted on the screen of whether the commit was successful or not. 
  
To execute the playbook, run the following line:
```
ansible-playbook -i all.inv commit.yaml
```
where all.inv is the inventory file and commit.yaml is the playbook. 
```
---
- name: Commit
  hosts: junos-ssh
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
    - name: push two set commands to config
      junos_install_config:
        host: "{{ inventory_hostname }}"
        user: "{{ ADMUSER }}"
        passwd: "{{ ADMPASS }}"
        replace: no
        overwrite: no
        confirm: 5
        file: newUser.set
    - name: Confirm the commit
      junos_commit:
        host: "{{ inventory_hostname }}"
        user: "{{ ADMUSER }}"
        passwd: "{{ ADMPASS }}"
        comment: "commit confirmed"
```
Output:
```
PLAY [Commit] ********************************************************************************************************************************

TASK [push two set commands to config] *******************************************************************************************************
ok: [core1]

TASK [Confirm the commit] ********************************************************************************************************************
changed: [core1]

PLAY RECAP ***********************************************************************************************************************************
core1                      : ok=2    changed=1    unreachable=0    failed=0   

```

If you connect to your device and execute the command: 
```
show system commit
```

 on the command line, you should see your commit in the list of commits.