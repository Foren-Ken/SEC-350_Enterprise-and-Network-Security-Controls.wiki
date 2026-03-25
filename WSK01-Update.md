The following was done for the workstation device

Now setting up the network with the following:   
`Set-NetIPInterface -InterfaceAlias "Ethernet" -Dhcp Enabled`  
`Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ResetServerAddress`   
`ipconfig /release`  

<img width="876" height="199" alt="image" src="https://github.com/user-attachments/assets/f22e0c0a-df76-4c5d-9f2a-38b1649e23c3" />

The following were done to check if it worked:  
`ipconfig /release`   
`ipconfig /renew`  
`ipconfig /all`  

<img width="377" height="157" alt="image" src="https://github.com/user-attachments/assets/a4484d6a-85fc-4009-980c-311e91a743c4" />  

<img width="554" height="379" alt="image" src="https://github.com/user-attachments/assets/7ccbfd7d-f7c0-4bab-a61d-206d80036c20" />  

