# fw-mgmnt (172.16.150.3, 172.16.200.2)
The Management Firewall aims to provide a barrier and bridge between the mgmt network and the LAN network. 
|Interface Name|MAC Address|IP Address|Network Name|Net Address & CIDR|
|-|-|-|-|-|
|net0|BC:24:11:4C:40:50|172.16.150.3|LAN Connection|172.16.150.0/24|
|net1|BC:24:11:B1:1B:50|172.16.200.2|MGMT Connection|172.16.200.0/28|

## Initial Setup
### Network Device Setup
Due to the virtualization of the firewall01 device, the three network devices must be set up. This was done in the Proxmox "Hardware" tab, adding new "Network Devices" to support the "LAN" and "MGMT". 
<img width="1025" height="292" alt="image" src="https://github.com/user-attachments/assets/09b9c62b-53d6-426c-aba9-dbfc6cc65a12" />
### Changing Host Name
Using the "Configure", "Commit", "Save", and "Exit" scheme, the following should be done to change the hostname:
1. `configure` to access the config mode
2. `set system host-name fw-mgmt-ken` to change the hostname
3. `commit` to commit changes
4. `save` to save changes
5. `exit` to exit
<img width="405" height="145" alt="image" src="https://github.com/user-attachments/assets/6538bd44-ef72-465c-8440-db34cfe4bf67" />

### Assigning Interfaces
To check the assigned interfaces, use the command `show interfaces` in the config mode.   
To remove dhcp for an interface's IP assignment, the command `delete interfaces Ethernet ethX address dhcp`. My assignments did not have DHCP assignment, so I did not do this, but it can be useful.  
***
To set up static IP assignment, the following commands can be used:
1. `set interfaces Ethernet ethX description "Description"` creates the interface assignment's description. This is useful for sorting.
2. `set interfaces ethernet ethX address IPADDRESS/MASK`
<img width="652" height="126" alt="image" src="https://github.com/user-attachments/assets/11338848-5456-4b80-9322-e3d9229d5fef" />

With these two together, the following table should be made: (Outside of config mode with the command "show interface")
<img width="720" height="206" alt="image" src="https://github.com/user-attachments/assets/8027a1cb-238a-4b3a-8fcb-59b662bf9d4a" />
### Gateway Setup
The router may be able to route between the LAN and MGMT network, but it has no idea where to send requests to unknown domains to. This is where the default gateway must be set up. This is easily done with the following in the configure menu:  
`set protocols static route 0.0.0.0/0 next-hop 172.16.150.2`  
While setting this up, it would be good to also set up DNS. This is done with the following in the config menu:  
`set system name-server 172.16.150.2`  
<img width="700" height="82" alt="image" src="https://github.com/user-attachments/assets/33c0effc-7b38-4775-88bd-57ca9bb7844b" />

The following test was done to confirm both DNS and the default gateway works:  
<img width="720" height="175" alt="image" src="https://github.com/user-attachments/assets/62dd520f-d535-4724-8802-ddba3e9e20ec" />
<!--
### NAT Translation
While the router works to allow information transfer between hosts in each LAN, cross LAN communication is impossible since NAT is not set up. NAT allows the single IP address which the fw01 device has been given to be "loaned" out to hosts on the network to interact with other networks with. To do this, more configuring is required on the VyOS router:
1. A rule must be made in the configure menu. In this example, rule 10 will be created with the description "NAT FROM MGMT to LAN". The following command was used: `set nat source rule 10 description "NAT FROM MGMT to LAN"`
2. Choosing the outbound interface, the interface which will be "loaned", required the WAN network to be configured. The following command allows the rule to use the WAN interface for NAT reasons: `set nat source rule 10 outbound-interface name eth0`
3. The source network has to be configured so that fw01 understand who to allow the "lending" of the IP address to. This is done with the following command: `set nat source rule 10 source address 172.16.200.0/28` which allows the entirety of the network to borrow the address. 
4. To finally tell fw01 what you plan on doing, the following command states that the rule will be used to masquerade for the DMZ network. The command `set nat source rule 10 translation address masquerade` is used to convey this.  
<img width="690" height="113" alt="image" src="https://github.com/user-attachments/assets/d55c55f0-51ad-4615-baac-153bc29be8db" />
--> 

### DNS Forwarding
Now with NAT, its a great time to introduce DNS. This configuration will allow the MGMT network to be able to learn the addresses from domain names, providing the ability to resolve addresses like google.com into the machine usable address.
1. Luckily, making a rule is not required to allow DNS translation. To start the process, the IP address of the router's net interface must be specified. This interface will be given the role of "listening" and responding to DNS resolution requests. This is done with the following command: `set service dns forwarding listen-address 172.16.200.2`
2. Now, the allowed addresses which can request for their DNS questions to be resolved must be defined. To do this, the following can be used `set service dns forwarding allow-from 172.16.200.0/28`
3. Finally, the VyOS firewall just needs confirmation that DNS is being forwarded. This is done with the command `set service dns forwarding system`  
<img width="687" height="119" alt="image" src="https://github.com/user-attachments/assets/87094f39-2904-4cec-8520-e51cbeaeb992" />

## Setting up RIP
There are two routers, this one and the edge router. Instead of NATing so many times, we can just have the routers share their routing tables with each other.   The following is simply what is necessary to do so (in the config menu):  
1. `set protocols rip interface eth0` allows rip to be broadcasted on eht0 (my LAN network)
2. `set protocols rip network 172.16.200.0/28` to broadcast the DMZ network on rip.  
<img width="558" height="194" alt="image" src="https://github.com/user-attachments/assets/a540709f-b2ec-41f6-9629-4b07fb8ae985" />

## Setting up the Firewall
`set firewall zone MGMT`
`set firewall zone LAN`
`set firewall zone MGMT member interface eth1`
`set firewall zone LAN member interface eth0`

### LAN to MGMT  
`set firewall ipv4 name LAN-to-MGMT default-action drop`  
`set firewall ipv4 name LAN-to-MGMT default-log`  
`set firewall zone MGMT from LAN firewall name LAN-to-MGMT`  
`set firewall ipv4 name LAN-to-MGMT rule 10 action accept`  
`set firewall ipv4 name LAN-to-MGMT rule 10 destination port 1515,1514`  
`set firewall ipv4 name LAN-to-MGMT rule 10 protocol tcp`  
`set firewall ipv4 name LAN-to-MGMT rule 10 destination address 172.16.200.10`  
`set firewall ipv4 name LAN-to-MGMT rule 10 description "Allow Wazuh replies to Wazuh Device`  


### MGMT to LAN  
`set firewall ipv4 name MGMT-to-LAN default-action drop`  
`set firewall ipv4 name MGMT-to-LAN default-log`  
`set firewall zone LAN from MGMT firewall name MGMT-to-LAN `  
`set firewall ipv4 name MGMT-to-LAN rule 20 action accept`  
`set firewall ipv4 name MGMT-to-LAN rule 20 source port `  
`set firewall ipv4 name MGMT-to-LAN rule 20 protocol tcp`  
`set firewall ipv4 name MGMT-to-LAN rule 20 destination address 172.16.150.10`  
`set firewall ipv4 name MGMT-to-LAN rule 20 description "Allow mgmt01 in LAN to SSH into Wazuh device`  
