# Milestone 7: Deploying & Post Provisioning of BlueX Linux Servers

### Goal: deploy 5 linux servers

***

# Prerequisites

* Complete Lab 5
* Relevant Resources to Remember:
    * [SYS480 Network Assignments](https://docs.google.com/spreadsheets/d/1rl8BrMFa16staXtScZQOiQx9QQJQ-XNm-N5b4oof9lY/edit?gid=0#gid=0)
    * SuperMicro **main** IP: **192.168.3.151**
    * SuperMicro **management** IP: **192.168.3.201**
    * NET user: **** password: <!--  -->
    * MGMT user: **** password: <!--  -->
    * 480-fw user: **vyos** password: <!--vyos-->
    * xubuntu-wan user: **anthony** password: <!--mang0BreaksRecords.-->
    * dc1 user: **administrator** password: <!--mang0BreaksRecords.-->

## Creating Rocky Base VM

Install the vm like you would any vm. Be sure to note of the stuff that will slow you down:
* Don't forget about thin provision
* use this to sysprep the machine [Rocky Sysprep](https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/rhel-sealer.sh)

## DHCP on fw-blue1 and a static (or dynamic) route on 480-fw
adding a route so that DHCP can interface with the rocky and ubuntu machines
```
route add -net 10.0.5.0/24 10.0.17.200
netstat -r
```
adding a static route for dhcp
```
config
set protocols static route 10.0.5.0 /24 next-hop 10.0.17.200
commit
save
```

### running the ansible playbook to setup dhcp server
This is the network configuration file for ansible. Don't forget to add the vars information so it can be accessed by ansible.
```
vyos:
  hosts:
    10.0.17.200:
      hostname: blue23-fw
      lan_ip: 10.0.5.2
      lan: 10.0.5.0/24
      dhcp_name_server: 10.0.5.5
      shared_network: BLUE1
      dhcp_domain: blue1.local
      mac: 00:50:56:b9:d6:fe

  vars:
    ansible_python_interpreter: /usr/bin/python3
    ansible_connection: network_cli
    ansible_network_os: vyos
    ansible_user: vyos
```

This is the ansible playbook for DHCP
```
- name: vyos network config
  hosts: vyos
  tasks:
  - name: Retrieve vyos version info
    vyos_command:
      commands: show version
    register: version
  - debug:
      var: version.stdout_lines

  - name: configure vyos dhcp
    vyos_config:
      save: yes
      lines:
      - set service dhcp-server global-parameters 'local-address {{ lan_ip }};'
      - set service dhcp-server shared-network-name {{ shared_network }} authoritative
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} default-router '{{ lan_ip }}'
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} name-server '{{ dhcp_name_server }}'
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} domain-name '{{ dhcp_domain }}'
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} lease '86400'
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} range {{ shared_network }}-POOL start '10.0.5.75'
      - set service dhcp-server shared-network-name {{ shared_network }} subnet {{ lan }} range {{ shared_network }}-POOL stop '10.0.5.125'
```

run the following command to setup dhcp
```
ansible-playbook -i inventories/fw-blue1-vars.yaml --ask-pass vyos-blue.yml
```
## Post Provisioning Rocky-1-3 with Ansible
rocky playbook
* add a public key for the deployer user
* create a sudoers drop-in file for no password elevation to root by deployer
* change the hostname
* change the dhcp ip address to static (10.0.5.10,11,12)
```
# This is for Milestone 7.3
- name: rocky config
  hosts: rocky
  tasks:
  - name: Create the .ssh directory if it is not there
    file:
      path: "/home/{{ ansible_user }}/.ssh"
      state: directory
      mode: 0700
  - name: Create authorized_keys file
    file:
      path: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      state: touch
      mode: 0644
  - name: Copy over key block and append to authorized_keys
    blockinfile:
      dest: "/home/{{ ansible_user }}/.ssh/authorized_keys"
      block: "{{ public_key }}"

  - name: Create sudoers drop in file for 480
    file:
      path: /etc/sudoers.d/480
      state: touch
      mode: 0400
    become: yes

  - name: Create a drop in entry in /etc/sudoers.d/480
    blockinfile:
      dest: /etc/sudoers.d/480
      block: "{{ ansible_user }} ALL=(ALL) NOPASSWD: ALL"
    become: yes

  - name: Set the hostname
    hostname:
      name: "{{ hostname }}"
    become: yes
  
  - name: Add host to hosts file
    lineinfile:
      path: /etc/hosts
      line: '127.0.1.1 {{ hostname }}'
    become: yes

  - name: run nmcli
    nmcli:
      conn_name: "{{device}}"
      ip4: "{{lan_ip}}/24"
      gw4: "{{gateway}}"
      state: present
      type: ethernet
      dns4:
        - "{{name_server}}"
        - "{{gateway}}"
      method4: manual
    become: yes

  - name: bounce the box
    shell: "sleep 5 && shutdown -r"
    become: yes
    async: 1
    poll: 0
  
```

associated .yaml file
```
# This is for Milestone 7.3
linux:
  hosts:
  children:
    rocky:
      hosts:
        10.0.5.75:
          hostname: rocky-1
          lan_ip: 10.0.5.10
        10.0.5.76:
          hostname: rocky-2
          lan_ip: 10.0.5.11
        10.0.5.77:
          hostname: rocky-3
          lan_ip: 10.0.5.12
      vars:
        device: ens34

  vars:
    public_key: "output from the `cat id_rsa.pub` goes here"
    ansible_user: anthony
    prefix: 24
    gateway: 10.0.5.2
    name_server: 10.0.5.5
    domain: blue1.local
    
```

run the playbook
```
ansible-playbook -i inventories/linux.yaml --ask-pass rocky-playbook.yml -K
```

## Post Provisioning Ubuntu 1-2 with Ansible
**Remember:**
* add a public key for the deployer user
* create a sudoers drop-in file for no password elevation to root by deployer
* change the hostname
* change the dhcp ip address to static (10.0.5.10,11,12)

Ubuntu playbook
```
- name: Post-provision Ubuntu VMs
  hosts: all
  gather_facts: true
  become: true

  tasks:
    - name: Add anthony public key
      authorized_key:
        user: anthony
        state: present
        key: "{{ lookup('file', '~/.ssh/ansible_key.pub') }}"

    - name: Create sudoers drop-in for anthony
      copy:
        dest: /etc/sudoers.d/anthony
        content: "anthony ALL=(ALL) NOPASSWD: ALL\n"
        mode: '0440'
        validate: 'visudo -cf %s'

    - name: Set hostname
      hostname:
        name: "{{ target_hostname }}"

    - name: Update /etc/hosts with new hostname
      lineinfile:
        path: /etc/hosts
        regexp: '^127\.0\.1\.1'
        line: "127.0.1.1 {{ target_hostname }}"
        state: present

    - name: Drop netplan config for ubuntu1
      copy:
        src: templates/netplan-ubuntu1.yaml
        dest: /etc/netplan/00-installer-config.yaml
        mode: '0600'
      when: target_hostname == "ubuntu1-anthony"

    - name: Drop netplan config for ubuntu2
      copy:
        src: templates/netplan-ubuntu2.yaml
        dest: /etc/netplan/00-installer-config.yaml
        mode: '0600'
      when: target_hostname == "ubuntu2-anthony"

    - name: Apply netplan
      shell: netplan apply
      async: 10
      poll: 0


```

Ubuntu Inventory file
```
all:
  vars:
    ansible_user: anthony
    ansible_ssh_private_key_file: ~/.ssh/ansible_key
    ansible_become: true
    ansible_become_method: sudo
  hosts:
    ubuntu1:
      ansible_host: 10.0.5.80
      target_hostname: ubuntu1-anthony
      target_ip: 10.0.5.30
    ubuntu2:
      ansible_host: 10.0.5.79
      target_hostname: ubuntu2-anthony
      target_ip: 10.0.5.31

```
