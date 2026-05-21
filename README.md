# Cisco Ansible Automation Setup Guide

This repository contains a complete guide for preparing Linux and Cisco devices for automation using Ansible.

---

# Requirements

## Linux Management Server Packages

Install the following packages on your Linux management server or PC:

- openssh-server
- iproute2
- python3
- python3-pip
- ansible

---

# 1. Update Linux Packages

```bash
sudo apt update
```

---

# 2. Install Required Packages

```bash
sudo apt install -y \
openssh-server \
iproute2 \
python3 \
python3-pip \
ansible
```

---

# 3. Install Python Libraries

Install Paramiko and pylibssh support:

```bash
pip3 install paramiko
```

```bash
pip3 install paramiko ansible-pylibssh --break-system-packages
```

> Some Linux distributions block global pip installation.
>
> `--break-system-packages` fixes this issue.

---

# 4. Configure SSH for Old Cisco Devices

Some old Cisco routers and switches use legacy SSH algorithms that modern Linux systems block by default.

Create or edit SSH config file:

```bash
nano ~/.ssh/config
```

Paste this configuration:

```ssh
Host 192.168.10.*
    User admin
    KexAlgorithms +diffie-hellman-group1-sha1
    HostKeyAlgorithms +ssh-rsa
    Ciphers +aes128-cbc,aes192-cbc,aes256-cbc,3des-cbc
    MACs +hmac-sha1,hmac-sha1-96
    StrictHostKeyChecking no
    UserKnownHostsFile /dev/null
```

---

# 5. Fix SSH Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/config
```

---

# 6. Create Ansible Inventory File

Create inventory file:

```bash
nano host.ini
```

Paste:

```ini
[cisco]
SW1 ansible_host=<HOST_IP>

[cisco:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_user=username
ansible_password=password
ansible_become=yes
ansible_become_method=enable
ansible_become_password=enable_password
```

---

# Example Inventory File

```ini
[cisco]
SW1 ansible_host=192.168.10.11
SW2 ansible_host=192.168.10.12

[cisco:vars]
ansible_connection=ansible.netcommon.network_cli
ansible_network_os=cisco.ios.ios
ansible_user=admin
ansible_password=cisco123
ansible_become=yes
ansible_become_method=enable
ansible_become_password=cisco123
```

---

# 7. Test SSH Connection

Before using Ansible, test SSH manually:

```bash
ssh admin@192.168.10.11
```

If login works, continue.

---

# 8. Run Ansible Command

Run Cisco command using Ansible:

```bash
ansible -i host.ini cisco -m ios_command -a "commands='show version'"
```

---

# Example Output

```text
SW1 | SUCCESS => {
    "changed": false,
    "stdout": [
        "Cisco IOS Software..."
    ]
}
```

---

# Useful Commands

## Ping Cisco Device

```bash
ping 192.168.10.11
```

---

## Show Inventory

```bash
ansible-inventory -i host.ini --list
```

---

## Show Interface Brief

```bash
ansible -i host.ini cisco -m ios_command -a "commands='show ip interface brief'"
```

---

# Cisco Device Configuration Example

Configure Cisco switch/router before using Ansible.

```cisco
enable
configure terminal

hostname SW1

ip domain-name lab.local

username admin secret cisco123
enable secret cisco123

crypto key generate rsa
ip ssh version 2

line vty 0 4
login local
transport input ssh

interface vlan 1
ip address 192.168.10.11 255.255.255.0
no shutdown
```

---

# Troubleshooting

## Permission Denied

Check:

- Username
- Password
- Enable password
- SSH enabled on device

---

## SSH Algorithm Error

Ensure SSH config contains:

```ssh
KexAlgorithms +diffie-hellman-group1-sha1
HostKeyAlgorithms +ssh-rsa
```

---

## Paramiko Warning

Install required libraries again:

```bash
pip3 install paramiko ansible-pylibssh --break-system-packages
```

---

# Project Structure

```text
.
├── host.ini
├── README.md
└── playbooks/
```

---

# Author

Created for Cisco network automation using Ansible on Linux.

---
