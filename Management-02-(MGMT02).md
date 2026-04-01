# MGMT02 172.16.200.11
The Workstation (wks02) device aims at replicating a standard Windows device found on the LAN network. 

## Initial Setup
### Creation of the KenUser account:
Since we are working with a Windows device, the methods of creating new users is far different. For this, I plan on using powershell to create the new user, though CMD would work just as well.  
The command used to create the initial account is the following: `New-LocalUser -Name "KenUser" -Password (Read-Host -AsSecureString "pass")` <- Name of Variable  
To add the user to the admin group, the command `Add-LocalGroupMember -Group "Administrators" -Member "KenUser". 
<img width="809" height="298" alt="image" src="https://github.com/user-attachments/assets/bc452f51-7264-42f1-9288-d9afac6c4758" />

### Changing Host Name
A simple cmdlet can be used to change the host name:   
`Rename-Computer -NewName "mgmt02-ken" -Restart`   
I am unable to take a screenshot of this command since the `-restart` restarts the computer in order for the command to work.  
<img width="251" height="83" alt="image" src="https://github.com/user-attachments/assets/fc8521a7-ed25-4e1a-938e-728eae972e45" />

### Configuring IP 
PowerShell truly is an amazing scripting language since it also gives the ability to manipulate IP addresses (quite simply). The following can be done to achieve the desired IP address (changes may need to be made).
`Get-NetAdapter` allows a user to see what the name of the network adapter is. This is important when setting specific IPs/Mask/Prefix to a network adapter.  
<img width="838" height="115" alt="image" src="https://github.com/user-attachments/assets/c1e8b55a-d96e-4a25-9f5d-75ec7a9c3a5f" />

With the known network adapter, now the following command can be used:  
`New-NetIPAddress -InterfaceAlias "[Insert Found Network Adapter Name]" -IpAddress 172.16.200.11 -PrefixLength 28 -DefaultGateway 172.16.200.2`
<img width="971" height="424" alt="image" src="https://github.com/user-attachments/assets/e425e125-4f1a-4802-bf65-53f591510b51" />

With this knowledge, the DHCP server can be set up too: 
`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddress "172.16.200.2"`
<img width="770" height="35" alt="image" src="https://github.com/user-attachments/assets/6c93935f-aeb4-4089-95be-659a823b88f5" />

## RDP Setup:
For Lab 9.1, I need to have traveler access RDP by using the jumpbox. The following are the steps required to complete this task:
1. Install RDP on both devices (traveler and mgmt02)
2. Set firewall rules to allow RDP (TCP/3389) through both firewalls if the source is 172.16.50.4 and destination is 172.16.200.11. 
3. Create local admin on Windows Server

### Installation of RDP:
On both devices, the following setting was turned to "ON"
<img width="802" height="305" alt="image" src="https://github.com/user-attachments/assets/878df477-9c33-45c6-910c-1629ef6050a6" />

### Setting up Firewall:
The following was set to the LAN/MGMT Firewall:  
LAN -> MGMT:  
<img width="565" height="190" alt="image" src="https://github.com/user-attachments/assets/67ebd474-af0b-4df3-a409-7c4affa5ce4b" />

MGMT -> LAN:  
N/A since rule "1" allows access if the state is established already. MGMT02 will never reach out, only inwards.   
  
The following is for the WAN/LAN/DMZ firewall:   
DMZ -> LAN:   
<img width="313" height="187" alt="image" src="https://github.com/user-attachments/assets/e97615ab-c8fd-4757-9d18-e4dfa4a44404" />

LAN -> DMZ:   
<img width="355" height="198" alt="image" src="https://github.com/user-attachments/assets/98160594-b468-4e94-92a1-b298faa47557" />
