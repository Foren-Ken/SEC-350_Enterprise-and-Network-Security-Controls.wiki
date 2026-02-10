Wazah 172.16.200.10
This is my log collection VM, it uses/will use Wazah.

## Initial Setup:
### Creation of KenUser Account
Just to ensure I keep my account creation skills sharp. I had used the `adduser` command to create the kenuser. In addition, the command `usermod -aG sudo kenuser` was utilized to add the new user to the accounts capable of sudo.  
<img width="598" height="400" alt="image" src="https://github.com/user-attachments/assets/ed12bb84-f6df-4efa-a1d8-ef8f25cc4887" />

### Change of Hostname:
Using the command `hostnamectl set-hostname wazuh-ken` I was successfully able to change the hostname of the device.  
<img width="565" height="95" alt="image" src="https://github.com/user-attachments/assets/0ff02bae-bdf6-48aa-9f54-6e81939fae39" />

### Setting up Netplan:
Check interface name with `ip a`  
<img width="805" height="206" alt="image" src="https://github.com/user-attachments/assets/aaffed7e-9b6f-40d7-ba82-440cee6fdedb" />
Check if netplan already exists by checking if a file exists with `ls /etc/netplan`  
<img width="415" height="47" alt="image" src="https://github.com/user-attachments/assets/721b0c60-7317-4c05-b53e-b22c59114147" />
Edit existing netplan. I added the following:  
<img width="794" height="328" alt="image" src="https://github.com/user-attachments/assets/72cf48a3-81ce-4647-a496-5c3398281a9f" />

### Hardening Netplan
Netplan should really only be accessible to root users due to the value of controlling the data flow (especially the default gateway IP due to how malicious actors can use it).
To do this, simply change the permissions on the file to 600 (only accessible to root) to protect it. This can be done using the command `sudo chmod 600 /etc/netplan/50-cloud-init.yaml`

### Testing and Verifying Netplan Config
The newly set netplan has not been imitated yet. To do this, simply use the command `sudo netplan try` to "try' the current configuration. When using the "try" argument, it will give a 120 second grace period where if no action is made, it will revert to the previous netplan. This is especially important when configuring remote systems to prevent accidentally shutting one's self out of the device and having to go on-site to fix it. There is also `sudo netplan apply` which instantly changes the netplan without the safety period.  
<img width="655" height="176" alt="image" src="https://github.com/user-attachments/assets/36cca6f8-a93d-426b-a755-4f62cd5ca7da" />

## Setting up Wazuh
### Installation
Using the command "curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a -i" allows for the installation of the packages necessary for Wazuh. The -i allows the installer to ignore minimum requirements. 
<img width="1158" height="133" alt="image" src="https://github.com/user-attachments/assets/47b3d83b-6537-4dd6-9fcf-aa59950d02b3" />
Once the installation is done, a login will be provided. This allows a user to access the web portal located at the IP of the Wazuh device. 
<img width="1750" height="668" alt="image" src="https://github.com/user-attachments/assets/53ecd783-3938-4a46-9bd4-9fb65c12bb17" />

### Agent Groups
To create a group for the agents, the following menu should be looked into:  
Wazuh Logo -> Management -> Groups  
<img width="653" height="298" alt="image" src="https://github.com/user-attachments/assets/3df7e225-9aba-45ed-b2a7-84f07bd90369" />  
From the new page, click the "add new group" button, add a name, then save.    
<img width="656" height="304" alt="image" src="https://github.com/user-attachments/assets/bd181419-d56a-4151-acae-003e25b8d3e0" />  
### Agent Deployment  
(Notice, this requires chkonfig to be installed on Web01 since that will be the target. This will have to also be done for future hosts).   
<img width="494" height="124" alt="image" src="https://github.com/user-attachments/assets/38ea38d4-4492-476c-8f09-2adbcd6694d6" />  

To deploy an agent, simply head from Wazuh Logo -> Agents   
<img width="302" height="217" alt="image" src="https://github.com/user-attachments/assets/5df0f264-973c-4971-9883-8e2a64f50525" />  
For this example, the following configuration was set (though this should match the target device which the agent will be installed onto. Remember the IP is to get back to the Wazuh device):   
Redhat/CentOS | CentOS6 or Higher | x86_64 Architecture | 172.16.200.10 | Linux  
<img width="854" height="669" alt="image" src="https://github.com/user-attachments/assets/e47525ad-b131-4c64-9019-b87125c92124" />
At the bottom of the page, an installation link will be provided. This is to be used on the target device which the agent is expected to be on. Depending on the device, the command will be different.  
<img width="1632" height="95" alt="image" src="https://github.com/user-attachments/assets/0b438c35-807e-4d52-8555-fde8d5afe13d" />
At the very bottom of the document, the required commands to activate the service is shown. Copy and paste them into the terminal connected to the target device and run it to have the client connect to the Wuzah device.  
<img width="1280" height="145" alt="image" src="https://github.com/user-attachments/assets/02333367-1f10-4ebb-8187-21c3071f8b91" />
 
### Reading the Data
Head back to the agents screen and a whole new look will be shown:  
<img width="357" height="246" alt="image" src="https://github.com/user-attachments/assets/2a9b36f8-d0d4-4d09-8743-17e6fa83a63e" />
From this dashboard, every device with the Wazuh agent installed will be shown, by clicking on one, more information can be shown about the agent.  
<img width="1221" height="450" alt="image" src="https://github.com/user-attachments/assets/b598a188-1d8c-4c35-997f-c5d8ee4bbb98" />
When reviewing each host listed, a similar menu will be shown. This dashboard within the dashboard provides comprehensive info on the client. Look into the "Security Events" to view logs on the device selected:  
<img width="932" height="456" alt="image" src="https://github.com/user-attachments/assets/b33c1dd4-98bf-4c78-a596-6847625c3339" />

### True Location of the Files:
The info shown by the portal are stored at these locations:
1. `/var/ossec/` is the parent directory to all the data collected by Wazuh.
2. `/var/ossec/etc/` contains config files
3. `/var/ossec/logs` contains logs
4. `/var/ossec/bin` contains binaries used by agents