The first project is the use ansible to update 3 remote server using ansible 

1. first we create 4 vertual machine 3 is server and 1 is master and connect master machine to cmd using ssh key and in time of creating machine we use same key-pair to create master machine and servers 

2. after that we download ansible into master machine to manage all the servers 

3. command of installing ansible 

sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible

# use command to sure the ansible is download or not
ansible --version

4. it is medetry to edit host file for connecting the server susing master 
# path sudo vim/etc/host 
for updating the host file we fistly collect all servers public ip address to edit file 
and into the host file we need to add the server id address like this
into the bottom of EX.2

[Servers]
Server_1 ansible_host=(public ip of the server1)
Server_2 ansible_host=(public ip of the server2)
Server_3 ansible_host=(public ip of the server3)

if we need 2 server of devlopment evn and 1 server is production env so we can configure like this 
[dev_server]
Server_1 ansible_host=(public ip of the server1)
Server_2 ansible_host=(public ip of the server2)
[prd_server]
Server_3 ansible_host=(public ip of the server3)
