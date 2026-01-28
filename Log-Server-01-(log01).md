#Log Server 01 172.16.50.5

## Initial Setup of Log Server 01
### Setting up network cards:
This process is to ensure that the device is on the correct network. This is a Proxmox view.   
<img width="1036" height="235" alt="image" src="https://github.com/user-attachments/assets/55a1672c-1801-4105-8d2b-6bc704d3ac7c" />

### Creation of accounts:
Using the command adduser kenuser I was able to create a new user called "kenuser".  
To make this user have permissions, I had used the command `usermod -aG wheel kenuser`.  
<img width="516" height="60" alt="image" src="https://github.com/user-attachments/assets/f6440d0b-5ed5-4b5f-9da1-cd6a0d683686" />

### Setting up IP Address
Using the built in wizard for this, found when using the command `nmtui` the IP address, Gateway, and DNS server can be properly configured.  
<img width="600" height="251" alt="image" src="https://github.com/user-attachments/assets/f123cadf-eec7-4fba-8323-fcbe084f6c76" />

## Setting Up rsyslog
rsyslog is a server logging software which allows the forwarding of log messages. 
### Installing rsyslog
1. The command `dnf install rsyslog` installs the software.  
<img width="633" height="115" alt="image" src="https://github.com/user-attachments/assets/a8d40937-7dfe-4a86-ae51-f77e689f6d3c" />   

2. Start the rsyslog service. This is done with the command `systemctl start rsyslog`   

3. Allow the required ports for the service. This is done using the command `firewall-cmd --zone=public --add-port=514/{udp,tcp} --permanent`    
<img width="757" height="48" alt="image" src="https://github.com/user-attachments/assets/0ded20ba-c5a5-4cc5-8c2e-aef4676c7513" />  

4. Restart the firewall with the command `firewall-cmd --reload`

5. Access the logs for rsyslog at `/etc/rsyslog.conf` and uncomment the messages related to port 514. The two are highlighted below: 
<img width="494" height="155" alt="image" src="https://github.com/user-attachments/assets/852cbf10-61b3-4d3d-99d3-904ab66925e9" />  

6. Restart the rsyslog status. This is done by using the command `systemctl restart rsyslog`
### Log Update:
To prevent logs from overlapping, having multiple events happen at exactly the same time, updating the /etc/rsyslog.conf file is required. The following highlighted item must be commented out:   
<img width="596" height="122" alt="image" src="https://github.com/user-attachments/assets/5dda7204-2480-46a1-850a-af897a0f23ba" />  
Rsyslog must be restarted to ensure this change is applied, this is done with the command `systemctl restart rsyslog`

### Log Change:
We are going to undo the following as we change the logging. Comment out the boxes:
<img width="494" height="155" alt="image" src="https://github.com/user-attachments/assets/d22a9122-8f4d-4edd-8675-7b36870281d2" />

1. The file located at https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf is going to be used for our server. Install this
2. Replace the file located at /etc/rsyslog.d with the installed file. This file will automatically create files based on the information being provided by other devices. 
3. Create the folder `/var/log/remote-syslog/`
4. Restart rsyslog and test on Web01 using the logger command.
5. All logs are now generated within the `/var/log/remote-syslog/` folder. This being separated by device hostname.