# Road Warrior 10.0.17.22
The Road Warrior (RW) device in the network serves to test and ensure the firewall and router works as expected. To ensure this, the RW device must be properly configured to act as if it were a client to the services provided by the managed network. 

## Initial Setup of Road Warrior:
### ChampUser Password Change
The default password used for each VM is very similar to one another, due to this and since this is a security class, it is beneficial to change default passwords to new login credentials. This was simply done by utilizing the `passwd` command while logged into ChampUser.  
The following depicts the changes made:  
<img alt="Image Showing Screenshot of Command" src="https://github.com/user-attachments/assets/58b030b0-910e-42b2-a0c7-f80cd87d1ffc" />

### Creation of the KenUser Account
Just to ensure I keep my account creation skills sharp. I had used the `adduser` command to create the kenuser. In addition, the command `usermod -aG sudo kenuser` was utilized to add the new user to the accounts capable of sudo.  
<img width="586" height="553" alt="image" src="https://github.com/user-attachments/assets/03f045d3-6855-4d49-8dfc-e10e22f3e129" />

### Change of Hostname:
Using the command `hostnamectl set-hostname rw01-ken` I was successfully able to change the hostname of the device. 
<img width="507" height="290" alt="image" src="https://github.com/user-attachments/assets/c8cb0b32-1abd-496f-945e-0722820fe767" />

### Defining IP Address
The virtual machine was not set with the proper static IP to interact with the WAN network. To solve this, multiple steps had to be completed.
1. Discovering the name of the network device:  
This was done by reviewing the output of `ip a` to see the name of the device after the device "lo". In this case, the device on the RW01 device is ens18
<img width="1009" height="250" alt="image" src="https://github.com/user-attachments/assets/05f95bbe-8715-4c80-b074-2d3e874eeab2" />
