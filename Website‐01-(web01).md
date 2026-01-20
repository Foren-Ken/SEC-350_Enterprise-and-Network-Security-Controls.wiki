# Website-01 172.16.50.3
This website serves to serve client systems HTTP and HTTPS connections. Possibly other protocols to test out firewall configuration. 


## Initial Setup of Website 01
### Setting up network cards:
This process is to ensure that the device is on the correct network. This is a Proxmox view. 
<img width="697" height="267" alt="image" src="https://github.com/user-attachments/assets/b30b928f-7b11-4acf-9664-fc5310093eaf" />

### Creation of accounts:
Using the command `adduser kenuser` I was able to create a new user called "kenuser".  
To make this user have permissions, I had used the command `usermod -aG wheel kenuser`.  
<img width="401" height="126" alt="image" src="https://github.com/user-attachments/assets/b108b42c-7cd8-46c5-8212-f297d5bf1a54" />

### Changing Host Name
The command `hostnamectl set-hostname web01-ken` provided the ability to change the hostname.  
<img width="565" height="35" alt="image" src="https://github.com/user-attachments/assets/e9bb7bff-6905-4c64-808d-4ed5a3b8ea89" />  

### Setting up IP Address
Using the built in wizard for this, found when using the command `nmtui` the IP address, Gateway, and DNS server can be properly configured.   
<img width="571" height="256" alt="image" src="https://github.com/user-attachments/assets/4236faba-6278-4458-8441-40401c71e673" />  
This successfully allowed me to ping the router.   
<img width="504" height="130" alt="image" src="https://github.com/user-attachments/assets/c2c82b07-b5bc-4a7a-ad61-514df830f9da" />

## Setting up httpd
Httpd allows for websites on Rocky Linux, luckily this is exactly what we want. 
1. Installing httpd with the following command `dnf install httpd`.  
<img width="650" height="113" alt="image" src="https://github.com/user-attachments/assets/32c9b0e2-be20-4baa-b2ec-c45645b05615" />
 
2. The service must be started. Enabling should also be done for the service to auto-start. To start the service, the command `systemctl start httpd` should be used. If enabling the service, the command `systemctl enable httpd`    
<img width="919" height="165" alt="image" src="https://github.com/user-attachments/assets/060ad344-423f-41f3-9252-098cbed518fa" />
