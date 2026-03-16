# Initial Setup & Downloads

## VyOS Initial Setup
First, set up the proper network devices. This is required to actually access the networks.   
<img width="693" height="357" alt="image" src="https://github.com/user-attachments/assets/64602273-519d-4d06-97fd-0a476ca7a87c" />  

Now, setting up the hostname is required:  
1. `configure`
2. `set system host-name edge01-ken`
3. `commit`
4. `save`  
<img width="445" height="161" alt="image" src="https://github.com/user-attachments/assets/493fd86c-72b8-4430-ad6a-4b1aee93c1cb" />

## Assigning Interfaces
Currently nothing is set up. Lets check the interfaces and their MACs.  
`show interfaces` while in the configure menu.

Using the information, confirm which interface is for each network. Using this information use the following command to assign a name:  
`set interfaces ethernet ethX description "ABCD"` while in the configure menu.  
<img width="637" height="125" alt="image" src="https://github.com/user-attachments/assets/eb01b075-9e47-4507-8a2e-dfe5d9bc51cc" />  
  
To setup IP assignment, the following can be done:  
`set interfaces ethernet ethX address IPADDRESS/MASK`
<img width="949" height="143" alt="image" src="https://github.com/user-attachments/assets/812b644e-1574-409a-a5d1-87501f85ef05" />
<img width="949" height="143" alt="image" src="https://github.com/user-attachments/assets/812b644e-1574-409a-a5d1-87501f85ef05" />

