# Workstation-2 172.16.200.11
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

