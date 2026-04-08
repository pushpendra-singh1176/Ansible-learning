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
nad into the host file we need to 