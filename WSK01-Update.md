The following was done for the workstation device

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