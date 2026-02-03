# Workstation-1 172.16.150.50
The Workstation (wks01) device aims at replicating a standard Windows device found on the LAN network. 

## Initial Setup
### Creation of the KenUser account:
Since we are working with a Windows device, the methods of creating new users is far different. For this, I plan on using powershell to create the new user, though CMD would work just as well.  
The command used to create the initial account is the following: `New-LocalUser -Name "KenUser" -Password (Read-Host -AsSecureString "pass")` <- Name of Variable  
To add the user to the admin group, the command `Add-LocalGroupMember -Group "Administrators" -Member "KenUser". 
<img width="719" height="180" alt="image" src="https://github.com/user-attachments/assets/0dd763e6-0426-41c5-acf7-bf48d7f63e32" />
### Changing Host Name
A simple cmdlet can be used to change the host name:   
`Rename-Computer -NewName "wks01-ken" -Restart`   
I am unable to take a screenshot of this command since the `-restart` restarts the computer in order for the command to work.  
<img width="295" height="79" alt="image" src="https://github.com/user-attachments/assets/7d9083b0-9ff0-4552-800a-f4f301ff74c2" />

### Configuring IP 
PowerShell truly is an amazing scripting language since it also gives the ability to manipulate IP addresses (quite simply). The following can be done to achieve the desired IP address (changes may need to be made).
`Get-NetAdapter` allows a user to see what the name of the network adapter is. This is important when setting specific IPs/Mask/Prefix to a network adapter.  
<img width="839" height="184" alt="image" src="https://github.com/user-attachments/assets/9f7ccb42-5ea2-4a09-9260-d5fb4146448b" />  

With the known network adapter, now the following command can be used:  
`New-NetIPAddress -InterfaceAlias "[Insert Found Network Adapter Name]" -IpAddress 172.16.150.50 -PrefixLength 24 -DefaultGateway 172.16.150.2`
<img width="975" height="437" alt="image" src="https://github.com/user-attachments/assets/c514a210-7c35-42f8-822b-6ac9ede8aece" />  
With this knowledge, the DHCP server can be set up too: 
`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddress "172.16.150.2"`
<img width="774" height="34" alt="image" src="https://github.com/user-attachments/assets/79237caf-a7dd-46b6-bcf7-aec6bd5e53e5" />
