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
## SSH Keygen
I had added the required functionality:  
<img width="529" height="215" alt="image" src="https://github.com/user-attachments/assets/fa6367ae-7667-44de-878b-76d10eab4715" />  

Using this, I had created a keypair:  
<img width="501" height="158" alt="image" src="https://github.com/user-attachments/assets/61582507-bc0b-4d0c-909e-9b9aa63c2517" />  

With this, I had SCPed the public key to the target device:  
<img width="981" height="45" alt="image" src="https://github.com/user-attachments/assets/d981880a-5350-4c38-b3e9-8e7c6540ce58" />  

I then SSHed into the device to move the key to the authorized keys folder: 
<img width="478" height="85" alt="image" src="https://github.com/user-attachments/assets/0d5f0e00-0016-4819-8824-bd43e9c195ff" />  

With this, I was able to SSH into the device without a password:  
<img width="833" height="453" alt="image" src="https://github.com/user-attachments/assets/f0cc22fe-bfed-4890-a365-7c8bbae6441d" />

