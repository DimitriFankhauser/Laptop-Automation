# Automation of my setup 

## Scenario
What if you accidentally nuked your Laptop because you played around with forces beyond your comprehension? What if you just want to get back to your proper setup as before? That is when you use this playbook. 

## Use Case
This automation is built for Fedora Linux, because that is what I use. This playbook can be used for the following scenarios (and more): 
- You want to setup a Dev VM on AWS (see associated Terraform-Folder)
- You have an old Laptop lying around. You must have Ansible installed there and the Target machine needs to have

This playbook can also be run against your own (local) environment. Check out the Ansible Documentation [here](https://docs.ansible.com/projects/ansible/latest/inventory/implicit_localhost.html)


## Results

Installation of the following Software

- VIM
- 1Password
- Visual Studio Code
- Oh My ZSH
- git 
- Firefox 
- ZSH
- SDKMAN!
- Java 21.0.9 Temurin (through SDKMAN!)

It will further create my typical Directory Structure and clone my [Pre-Thesis Task ](https://github.com/DimitriFankhauser/thesis_preliminary). The playbook will also set ZSH as the default Shell 

### SSH Instructions 
Use the following instructions if you have a setup like mine with an old Laptop as Backup lying around. 

**Setup**

0. install [Fedora](https://www.fedoraproject.org/workstation/download) on your target machine and update your target system by running `sudo yum update`
1. make sure that openssh server is installed: `rpm -qa | grep openssh-server`
2. install openssh server `sudo dnf install openssh-server`
3. enable ssh daemon `sudo systemctl enable sshd`
4. start ssh daemon `sudo systemctl start sshd`
5. check if ssh daemon is running `sudo systemctl status sshd`
6. test the connection `ssh user@hostname`
7. create an SSH Keypair on your local machine in order to connect via Keypair to it `ssh-keygen -t ed25519 -f ./mykeypair`
8. upload your public key to the target machine `ssh-copy-id -i ./mykeypair.pub user@hostname`
9. check that you can connect via keypair `ssh -i mykeypair user@hostname`
10. Disable Password Authentication by setting `PasswordAuthentication no`in the file `/etc/ssh/sshd_config` on the target machine. Then restart the Service by running `systemctl restart sshd`. 

11. install Ansible on the machine from where you're running this. Instructions can be found [here](https://docs.ansible.com/projects/ansible/latest/installation_guide/intro_installation.html)

12. set username and hostname in the `inventory.yaml`and run the playbooks via `ansible-playbook -i inventory.yaml laptop-automation.yaml -K`

In case of a Lab Environment or even a productive server make sure to check [this](https://thepcspy.com/read/making-ssh-secure/) guide for further instructions on how to harden your SSH-Server

**Tear Down**
1. run `sudo systemctl stop sshd` on the target machine to disable your SSH Daemon again. 

