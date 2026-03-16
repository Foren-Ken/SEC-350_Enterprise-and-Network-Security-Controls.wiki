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

### Assigning Interfaces
Currently nothing is set up. Lets check the interfaces and their MACs.  
`show interfaces` while in the configure menu.

Using the information, confirm which interface is for each network. Using this information use the following command to assign a name:  
`set interfaces ethernet ethX description "ABCD"` while in the configure menu.  
<img width="637" height="125" alt="image" src="https://github.com/user-attachments/assets/eb01b075-9e47-4507-8a2e-dfe5d9bc51cc" />  
  
To setup IP assignment, the following can be done:  
`set interfaces ethernet ethX address IPADDRESS/MASK`
<img width="949" height="143" alt="image" src="https://github.com/user-attachments/assets/a6a78a51-c9c2-4ea5-b072-3ce953463d3f" />

### Gateway and DNS Setup
`set protocol static route 0.0.0.0/0 next-hop 10.0.17.2`  
`set system name-server 10.0.17.2`  
Now, the outside can be contacted through the router (if everything is working). 

### NAT Translation & DNS Forwarding (To Actually Allow Hosts To Use The Router)
`edit nat source rule 10`  
`set description "NAT FROM DMZ to WAN"`  
`set outbound-interface name eth0`  
`set source address 172.16.50.0/29`  
`set translation address masquerade`  
<img width="625" height="384" alt="image" src="https://github.com/user-attachments/assets/911f99a8-af65-451e-832a-acde196021f7" />

`edit nat source rule 20`  
`set description "NAT FROM LAN to WAN"`  
`set outbound-interface name eth0`  
`set source address 172.16.150.0/24`  
`set translation address masquerade`  
<img width="620" height="221" alt="image" src="https://github.com/user-attachments/assets/21310222-fd6d-4ed0-97e2-57e78444e679" />

`edit nat source rule 30`  
`set description "NAT FROM MGMT to WAN"`   
`set outbound-interface name eth0`  
`set source address 172.16.200.0/28`  
`set translation address masquerade`  
<img width="600" height="205" alt="image" src="https://github.com/user-attachments/assets/85ae9e16-df9c-401b-be87-4f02ad715e4b" />

`set service dns forwarding listen-address 172.16.50.2`  
`set service dns forwarding allow-from 172.16.50.0/29`  
`set service dns forwarding listen-address 172.16.150.2`  
`set service dns forwarding allow-from 172.16.150.0/24`  
`set service dns forwarding system`
<img width="808" height="342" alt="image" src="https://github.com/user-attachments/assets/cd314b9e-348a-4a72-a2ae-6d49a6677f4f" />

## nginx-ken setup: