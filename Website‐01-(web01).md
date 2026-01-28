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

## Port Utilization for httpd
Webservers must use ports to connect to their clients. The firewall on Rocky Linux is very secure by default, requiring express action to enable the required ports:
1. The firewall in intractable using the command `firewall-cmd`. To open ports, the following command can be used `firewall-cmd --zone=public --add-port={80,443}/tcp`. To add services, which will in turn add the ports required, the following can be done `firewall-cmd --zone=public --add-service={http,https}`. To make these changes permanent, add the flag `--permanent` to the previously mentioned commands. (Interesting note, the public zone is for all connections, yet there is a zone specifically made for a DMZ. I wonder how DMZ and public differs? 🤔 )
2. To refresh the firewall with the new changes, the command `firewall-cmd --reload` can be used.  
<img width="761" height="246" alt="image" src="https://github.com/user-attachments/assets/8834f73d-220a-4ade-9d2d-214a55b8dabd" />

## rsyslog Setup
Setting up rsyslog to send log information automatically to the log server serves to protect the trail of evidence. To do that, the following steps should be followed:
1. `dnf install rsyslog` to install the software
2. `systemctl start rsyslog` to start the service
3. `systemctl enable rsyslog` this may not work, it did not for me, but it ensure that it starts on boot.
4. `systemctl status rsyslog` to check if its working properly.
5. `nano /etc/rsyslog.d/sec350.conf`
6. `user.notice @172.16.50.5` to send over the rsyslog data to the log server using UDP (using @@ uses TCP).  
<img width="780" height="110" alt="image" src="https://github.com/user-attachments/assets/e0d769ba-d44f-4f35-acba-1e7f433a6cd5" />   

7. Exit the file, and restart rsyslog with the command `systemctl restart rsyslog`  

## Testing rsyslog
To test the config to see if it worked, the following can be done:  
1. Start actively looking into the `/var/log/messages` file using the command `tail -f /var/log/message` 
2. Use the command `logger -t test RANDOMTEXTFROMWEB01TOLOG01` to create a log to be sent over
3. Check if the message made it through in the log01 updating log view. 
<img width="487" height="142" alt="image" src="https://github.com/user-attachments/assets/f491767d-1a11-403b-a5e6-dae25185a1e9" />

### Log Update:
To prevent logs from overlapping, having multiple events happen at exactly the same time, updating the /etc/rsyslog.conf file is required. The following highlighted item must be commented out:   
<img width="596" height="122" alt="image" src="https://github.com/user-attachments/assets/99814528-2eeb-4080-a361-f663b8de2fa3" />  
Rsyslog must be restarted to ensure this change is applied, this is done with the command `systemctl restart rsyslog`
In the `/etc/rsyslog.d/sec350.conf` document from earlier, add the line `authpriv.* @172.16.50.5` to allow authorization logs (logins) to be sent to the log server. 

