### Creation of User + Host Name Setup:  
The following command was used to create the new user account:   
`New-LocalUser -Name "KenUser" -Password (Read-Host -AsSecureString "password")`   
<img width="722" height="132" alt="image" src="https://github.com/user-attachments/assets/51af3965-1caa-4802-99ee-410c51de69c3" />   
The following Adds KenUser to the admin group:    
`Add-LocalGroupMember -Group "Administrators" -Member "KenUser"   
The following changes the name and restarts the device:   
`Rename-Computer -NewName "traveler-ken" -Restart` 
<img width="609" height="54" alt="image" src="https://github.com/user-attachments/assets/3ef9c616-dee2-45dc-a547-514ef30a3f5c" />  

Now setting up the network with the following:   
`New-NetIPAddress -InterfaceAlias "[Insert Found Network Adapter Name]" -IpAddress 172.16.200.11 -PrefixLength 28 -DefaultGateway 172.16.200.2`   
<img width="840" height="539" alt="image" src="https://github.com/user-attachments/assets/81b39090-8b2f-4a45-8077-a991cb4961ce" />   
Now the Dns is set with the following:   
`DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddress "172.16.200.2"`  
<img width="745" height="53" alt="image" src="https://github.com/user-attachments/assets/77e3adc7-a841-4c60-be6e-370a5a27dd61" />  

The following were done to check if it worked:  
`ipconfig /release`   
`ipconfig /renew`  
`ipconfig /all`  
