# Ansible-launch-nginx-tomcat
Ansible Infrastructure Setup Project

Ansible-- is open- source automation tools used to configure servers , deploy applications , manage infrastructure , and IT tasks.
It lets you automate repetitive system administration tasks without installing software on the machines you're managing.
Ansible uses a control node (your computer or a management server) to connect to managed nodes (servers) over SSH (for Linux/macOS) or WinRM (for Windows).

A typical workflow looks like this:

Define your servers in an inventory.
Write automation tasks in a playbook using YAML.
Run the playbook.
Ansible connects to each server and executes the tasks.

# Step 1.1: Verify the active state of the SSH Daemon
$ sudo systemctl status sshd
# Step 1.2: Update the local apt package definitions index
$ sudo apt update
# Step 1.3: Install core system management utilities
$ sudo apt install software-properties-common -y
# Step 1.4: Add the official stable Ansible upstream PPA repository
$ sudo add-apt-repository --yes --update ppa:ansible/ansible

# Step 2.1: Perform the full Ansible package installation
$ sudo apt install ansible -y
# Step 2.2: Verify the installation and path specifications
$ ansible --version
# Step 2.3: Ensure Python 3 runtime engine environment compatibility
$ python3 -V

#Navigate to your local downloads directory
cd ~/Downloads
# Securely upload the Identity Key to the Master Control Node
scp -i "keypair.pem" keypair.pem ubuntu@<YOUR_MASTER_NODE_PUBLIC_IP>:/home/ubuntu/

$ chmod 400 keypair.pem
$ ls -la keypair.pem

# Step 4.1: Start the agent environment in the active shell background scope
eval $(ssh-agent -s)
# Step 4.2: Register your private identity file key to the agent memory
$ ssh-add keypair.pem
# Step 4.3: Verify registered memory identities and structural fingerprints
$ ssh-add -l

# Verify secure connection to Node 1
$ ssh ubuntu@172.31.14.40
# Verify secure connection to Node 2
$ ssh ubuntu@172.31.13.236
# Verify secure connection to Node 3
$ ssh ubuntu@172.31.6.37

$ cd /etc/ansible
$ sudo nano hosts

Append the exact target structure details at the end of the file container, making sure the target path
configuration properly matches your primary active private key file name:
[servers]
node1 ansible_host=172.31.14.40
node2 ansible_host=172.31.13.236
node3 ansible_host=172.31.6.37
[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=/home/ubuntu/080626.pem
ansible_python_interpreter=/usr/bin/python3

$ ansible servers -m ping

SUCCESS PINGED PRIVATE IPS:
node1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

$ vi nginx.yml

NGINX YAML FILE:
--- hosts: servers
  become: yes
  tasks:
    - name: Install nginx
      apt:
        name: nginx
        state: present
        update_cache: yes
    - name: Start nginx
      service:
        name: nginx
        state: started
        enabled: yes

$ ansible-playbook -i hosts nginx.yml
$ ansible servers -a "systemctl status nginx"

TOMCAT YAML FILE:
---
- hosts: servers
  become: yes

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install Java
      apt:
        name: default-jdk
        state: present

    - name: Install Tomcat
      apt:
        name: tomcat10
        state: present

    - name: Start Tomcat
      service:
        name: tomcat10
        state: started
        enabled: yes

  $ ansible-playbook -i hosts nginx.yml
