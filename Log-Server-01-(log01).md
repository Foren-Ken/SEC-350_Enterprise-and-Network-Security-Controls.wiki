#Log Server 01 172.16.50.5

## Initial Setup of Log Server 01
### Setting up network cards:
This process is to ensure that the device is on the correct network. This is a Proxmox view.   
<img width="1036" height="235" alt="image" src="https://github.com/user-attachments/assets/55a1672c-1801-4105-8d2b-6bc704d3ac7c" />

## Creation of accounts:
Using the command adduser kenuser I was able to create a new user called "kenuser".  
To make this user have permissions, I had used the command `usermod -aG wheel kenuser`.  
<img width="516" height="60" alt="image" src="https://github.com/user-attachments/assets/f6440d0b-5ed5-4b5f-9da1-cd6a0d683686" />

## Setting up IP Address
Using the built in wizard for this, found when using the command `nmtui` the IP address, Gateway, and DNS server can be properly configured.  
<img width="600" height="251" alt="image" src="https://github.com/user-attachments/assets/f123cadf-eec7-4fba-8323-fcbe084f6c76" />
