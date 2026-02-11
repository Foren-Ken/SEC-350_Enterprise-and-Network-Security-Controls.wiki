# Firewall 01 10.0.17.122, 172.16.50.2, 172.16.150.2
The Firewall 01 device provides both the ability to route and control what types of data is transferred. This router sits at the border of the WAN, LAN, and DMZ network, allowing interconnection between all three.
|Interface Name|MAC Address|IP Address|Network Name|Net Address & CIDR|
|-|-|-|-|-|
|eth0|BC:24:11:CA:D0:3C|10.0.17.122|WAN Connection|10.0.17.0/24|
|eth1|BC:24:11:20:85:2C|172.16.150.2|LAN Connection|172.16.150.0/24|
|eth2|BC:24:11:C8:AA:91|172.16.50.2|DMZ Connection|172.16.50.0/29|

Notice that the "Configure" menu within VyOS allows for tab completion. This shows available commands and aids in auto completing. Very handy. 


## Initial Setup of Firewall 01
### Network Device Setup
Due to the virtualization of the firewall01 device, the three network devices must be set up. This was done in the Proxmox "Hardware" tab, adding new "Network Devices" to support the "WAN", "LAN", and "DMZ".
<img width="965" height="330" alt="image" src="https://github.com/user-attachments/assets/56ee870b-a8b6-4991-ac23-86ee2a985e0f" />

### Changing Hostname
VyOS uses a "Configure", "Commit", "Save", and "Exit" scheme to make changes. To change the hostname the following was done:
1. `configure` to access the configure mode to change something
2. `set system host-name fw01-ken` to change the hostname of the system
3. `commit` to actually establish the change
4. `save` to save the changes
5. `exit` to exit the "configure" mode.  
<img width="392" height="179" alt="image" src="https://github.com/user-attachments/assets/41008c37-6332-4e6a-b33a-f96b155f3b22" />

### Assigning Interfaces 
VyOS is a routing OS, usually meaning that multiple interfaces will be managed by the same machine. To check which interfaces are currently recognized by the OS, the command `show interaces` within the `configure` mode will display each recognized interface and some information about them. In my case, I have three different listed interfaces.  
<img width="273" height="322" alt="image" src="https://github.com/user-attachments/assets/b842edc1-0e17-4ca7-89b7-7642c1bbb01c" />  

***

Since we are working with static IPs (and a router likely should not have a dynamic IP address) remove dhcp dependency for any interface with the following command `delete interfaces Ethernet ethX address dhcp` where "ethX" is the name of the interface. I did not have this happen, so I did not use this command.  

***

To set a description for each interface, the command `set interfaces Ethernet ethX description "Description"` can be used. This is important for organization and may be represented in logs.  
<img width="277" height="370" alt="image" src="https://github.com/user-attachments/assets/2158cf4f-c10e-4a76-8d40-7acfe43e8baf" />  
This viewing is improved when outside the configure area. The `show interfaces` command show a neatly made table:
<img width="720" height="180" alt="image" src="https://github.com/user-attachments/assets/e26c1196-488e-40ee-8998-57f83f7ccab7" />  

***

To actually set up IP addresses for each of the interfaces, the command `set interfaces ethernet ethX address IPADDRESS/MASK` can be used.   
<img width="603" height="242" alt="image" src="https://github.com/user-attachments/assets/97901b3a-cb94-49f3-9d59-e3c37805b17f" /> <--- Mistake here   

eth1 would not be used for both the `172.16.150.2/24` and `172.16.50.2/29` addresses . To remove addresses from interfaces, use the command `delete interfaces ethernet ethX address IPADDRESS/MASK`

<img width="720" height="321" alt="image" src="https://github.com/user-attachments/assets/e900aad3-e73b-4c18-945d-10f9d9554a25" />

### Gateway and DNS Setup
Now having these different networks interconnected is great, and should allow for different devices to communicate, but we have no way to route to the internet. The following instructions will solve this issue:  
The command `set protocols static route 0.0.0.0/0 next-hop 10.0.17.2` within the configure menu allows the VyOS device to send all traffic which has traffic which cannot be accessed via the the adjacent networks ("LAN", "DMZ", or "350-WAN") to be sent to the next router which is closer to the edge boundary between Champlain College's network and the internet.  
<img width="658" height="53" alt="image" src="https://github.com/user-attachments/assets/a0ff3dfe-8e85-42d9-aa88-ec75cc21c022" />  
To allow for DNS, the command `set system name-server 10.0.17.2` can be used. Instead of 10.0.17.2, another DNS domain can also be used for an actual network.  
<img width="426" height="51" alt="image" src="https://github.com/user-attachments/assets/a3ad630d-37c0-4f30-a406-68695b7c6ff6" />  
To ensure that the setup works, the following ping to google.com uses both the DNS and the default gateway. 
<img width="719" height="146" alt="image" src="https://github.com/user-attachments/assets/cbccab9d-8741-4b9c-bcaa-3d92e67f8e88" />  

Now the fw01 VyOS device should allow hosts within the DMZ and LAN to route to the internet and each other. 

## NAT Translation
While the router works to allow information transfer between hosts in each LAN, cross LAN communication is impossible since NAT is not set up. NAT allows the single IP address which the fw01 device has been given to be "loaned" out to hosts on the network to interact with other networks with. To do this, more configuring is required on the VyOS router:
1. A rule must be made in the configure menu. In this example, rule 10 will be created with the description "NAT FROM DMZ to WAN". The following command was used: `set nat source rule 10 description "NAT FROM DMZ to WAN"`
2. Choosing the outbound interface, the interface which will be "loaned", required the WAN network to be configured. The following command allows the rule to use the WAN interface for NAT reasons: `set nat source rule 10 outbound-interface name eth0`
3. The source network has to be configured so that fw01 understand who to allow the "lending" of the IP address to. This is done with the following command: `set nat source rule 10 source address 172.16.50.0/29` which allows the entirety of the network to borrow the address. 
4. To finally tell fw01 what you plan on doing, the following command states that the rule will be used to masquerade for the DMZ network. The command `set nat source rule 10 translation address masquerade` is used to convey this. 
<img width="660" height="238" alt="image" src="https://github.com/user-attachments/assets/2e149d51-ad1b-4f28-90db-75f6fd859219" />

## DNS Forwarding
Now with NAT, its a great time to introduce DNS. This configuration will allow the DMZ network to be able to learn the addresses from domain names, providing the ability to resolve addresses like google.com into the machine usable address.
1. Luckily, making a rule is not required to allow DNS translation. To start the process, the IP address of the router's net interface must be specified. This interface will be given the role of "listening" and responding to DNS resolution requests. This is done with the following command: `set service dns forwarding listen-address 172.16.50.2`
2. Now, the allowed addresses which can request for their DNS questions to be resolved must be defined. To do this, the following can be used `set service dns forwarding allow-from 172.16.50.0/29`
3. Finally, the VyOS firewall just needs confirmation that DNS is being forwarded. This is done with the command `set service dns forwarding system`  
<img width="625" height="207" alt="image" src="https://github.com/user-attachments/assets/3e6f2fdf-5993-4de2-a4b6-9d325004fc94" />

## Setting up LAN Network:
### NAT Translation for LAN:
Like before for the "NAT FROM DMZ to WAN" rule, a new rule must be made for "NAT FROM LAN to WAN"
1. The rule must be made in the VyOS router, this will use the command `set nat source rule 20 description "NAT FROM LAN to WAN"`.
2. Choosing the outbound interface, the interface which will be "loaned", required the WAN network to be configured. The following command allows the rule to use the WAN interface for NAT reasons: `set nat source rule 20 outbound-interface name eth0`
3. The source network has to be configured so that fw01 understand who to allow the "lending" of the IP address to. This is done with the following command: `set nat source rule 20 source address 172.16.150.0/24` which allows the entirety of the network to borrow the address.
4. To finally tell fw01 what you plan on doing, the following command states that the rule will be used to masquerade for the DMZ network. The command `set nat source rule 20 translation address masquerade` is used to convey this.
<img width="632" height="207" alt="image" src="https://github.com/user-attachments/assets/fa42f6dc-df95-4ee4-ae2f-38d9719c6194" />

### DNS Forwarding for LAN
Now with NAT, its a great time to introduce DNS. This configuration will allow the LAN network to be able to learn the addresses from domain names, providing the ability to resolve addresses like google.com into the machine usable address.
1. Luckily, making a rule is not required to allow DNS translation. To start the process, the IP address of the router's net interface must be specified. This interface will be given the role of "listening" and responding to DNS resolution requests. This is done with the following command: `set service dns forwarding listen-address 172.16.150.2`
2. Now, the allowed addresses which can request for their DNS questions to be resolved must be defined. To do this, the following can be used `set service dns forwarding allow-from 172.16.150.0/24`
3. The last step we had done before `set service dns forwarding system` does not have to be done since it was already configured.
<img width="651" height="146" alt="image" src="https://github.com/user-attachments/assets/49019488-96dd-41ee-a832-5acadf41b18c" />

## Log Setup
In the configure, use the command `set system syslog remote 172.16.50.5 facility authpriv level info` to send log info to the log server

## NAT Translation for MGMT:
While it may seem odd to need to make a rule for MGMT (since its not connected) it will be necessary when RIP is set up. The following steps are for setting up NAT for MGMT

1. The rule must be made in the VyOS router, this will use the command `set nat source rule 30 description "NAT FROM MGMT to WAN"`.
2. Choosing the outbound interface, the interface which will be "loaned", required the WAN network to be configured. The following command allows the rule to use the WAN interface for NAT reasons: `set nat source rule 30 outbound-interface name eth0`
3. The source network has to be configured so that fw01 understand who to allow the "lending" of the IP address to. This is done with the following command: `set nat source rule 30 source address 172.16.200.0/28` which allows the entirety of the network to borrow the address.
4. To finally tell fw01 what you plan on doing, the following command states that the rule will be used to masquerade for the DMZ network. The command `set nat source rule 30 translation address masquerade` is used to convey this.  
<img width="657" height="132" alt="image" src="https://github.com/user-attachments/assets/4d2f13d5-d11a-4e8e-be06-f1d01ccfc7fc" />

## Setting up RIP
There are two routers, this one and the mgmt one. Instead of NATing so many times, we can just have the routers share their routing tables with each other.   The following is simply what is necessary to do so (in the config menu):  
1. `set protocols rip interface eth1` allows rip to be broadcasted on eht1 (my LAN network)
2. `set protocols rip network 172.16.50.0/29` to broadcast the DMZ network on rip. 
<img width="518" height="65" alt="image" src="https://github.com/user-attachments/assets/9ca72551-3cd0-45a3-9262-c86f653f1c89" />

## Setting up the Firewall
### Blocking Networks 
Finally the device will match its name. Each network connected to the fw01 device will now have a firewall associated with it, controlling the flow of traffic between. The following will get us set up with the firewall creation:  
`set firewall zone WAN`  
`set firewall zone LAN`  
`set firewall zone DMZ`  
`set firewall zone WAN member interface eth0`  
`set firewall zone LAN member interface eth1`  
`set firewall zone DMZ member interface eth2`  
<img width="526" height="211" alt="image" src="https://github.com/user-attachments/assets/8bac8408-b0d2-41d7-b7b5-50c12cfc80bb" />  
Now the firewall is on complete lockdown, meaning that all data is stuck within their own regions. Good thing we don't rely too much on chrome remote desktop. 

### Creating Routes
Quick Tips:
`show firewall ipv4 name (NAME) rule (RULE)` provides info about rules.
`show firewall ipv4 name (NAME)` provides info about the firewall itself. 

This network is far too airgapped, making it very inefficient, so we have to loosen the restraints more. This is how its done: 

`set firewall ipv4 name WAN-to-DMZ default-action drop`
`set firewall ipv4 name WAN-to-DMZ default-log`
`set firewall zone DMZ from WAN firewall name WAN-to-DMZ`

`set firewall ipv4 name DMZ-to-WAN default-action drop`
`set firewall ipv4 name DMZ-to-WAN default-log`
`set firewall zone WAN from DMZ firewall name DMZ-to-WAN`
<img width="639" height="272" alt="image" src="https://github.com/user-attachments/assets/722192cb-7489-4473-8d07-a0c60597c70a" />

**Allowing WAN to DMZ:  **
`set firewall ipv4 name WAN-to-DMZ rule 10 action accept`  
`set firewall ipv4 name WAN-to-DMZ rule 10 protocol tcp`  
`set firewall ipv4 name WAN-to-DMZ rule 10 destination port 80`  
`set firewall ipv4 name WAN-to-DMZ rule 10 destination address 172.16.50.3`  
`set firewall ipv4 name WAN-to-DMZ rule 10 description "Allow HTTP to DMZ webserver ONLY"`  
<img width="721" height="274" alt="image" src="https://github.com/user-attachments/assets/7a3e5b53-69cc-4112-bd5e-a8bcbe6d4ca4" />  
Issue now is that info can get in, but not out.  
`show firewall ipv4 name WAN-to-DMZ` allows viewing of the ruleset

**Allowing DMZ to WAN:  **
`set firewall ipv4 name DMZ-to-WAN rule 1 action accept`  
`set firewall ipv4 name DMZ-to-WAN rule 1 state established`  
`set firewall ipv4 name WAN-to-DMZ rule 1 description "Allow response to WAN IF RELATED"`   
<img width="679" height="63" alt="image" src="https://github.com/user-attachments/assets/e09cc08d-4d25-4df8-9d89-8962a1298dd3" />
<img width="720" height="33" alt="image" src="https://github.com/user-attachments/assets/03f07ef2-b08d-452c-a4c9-560622626d7c" />

**Allowing DMZ to LAN:**
`set firewall ipv4 name DMZ-to-LAN default-action drop`  
`set firewall ipv4 name DMZ-to-LAN default-log`  
`set firewall zone LAN from DMZ firewall name DMZ-to-LAN`  

`set firewall ipv4 name DMZ-to-LAN rule 10 action accept`  
`set firewall ipv4 name DMZ-to-LAN rule 10 protocol tcp`  
`set firewall ipv4 name DMZ-to-LAN rule 10 destination port 1515,1514`  
`set firewall ipv4 name DMZ-to-LAN rule 10 destination address 172.16.200.10`  
`set firewall ipv4 name DMZ-to-LAN rule 10 description "Allow Wazah Agent to Communicate with Wazah Server"`  
<img width="719" height="257" alt="image" src="https://github.com/user-attachments/assets/1199e880-1aec-426e-ac3e-13243bc42615" />  

`set firewall ipv4 name DMZ-to-LAN rule 20 action accept`  
`set firewall ipv4 name DMZ-to-LAN rule 20 protocol tcp`  
`set firewall ipv4 name DMZ-to-LAN rule 20 source port 22`  
`set firewall ipv4 name DMZ-to-LAN rule 20 destination address 172.16.150.10`  
`set firewall ipv4 name DMZ-to-LAN rule 20 description "Allow mgmt01 to SSH into any device found on this network."`  
<img width="721" height="296" alt="image" src="https://github.com/user-attachments/assets/17d91c39-af99-49d8-aa9d-e39e2591a74c" />

`set firewall ipv4 name DMZ-to-LAN rule 30 action accept`  
`set firewall ipv4 name DMZ-to-LAN rule 30 protocol tcp`  
`set firewall ipv4 name DMZ-to-LAN rule 30 source port 80`  
`set firewall ipv4 name DMZ-to-LAN rule 30 destination address 172.16.150.50`  
`set firewall ipv4 name DMZ-to-LAN rule 30 description "Allow wks01 to browse web01."`  

**Allowing LAN to DMZ:**
`set firewall ipv4 name LAN-to-DMZ default-action drop`  
`set firewall ipv4 name LAN-to-DMZ default-log`  
`set firewall zone DMZ from LAN firewall name LAN-to-DMZ` 

`set firewall ipv4 name LAN-to-DMZ rule 1 action accept`  
`set firewall ipv4 name LAN-to-DMZ rule 1 state established`  
`set firewall ipv4 name LAN-to-DMZ rule 1 description "Allow response to DMZ IF Established"`   
<img width="719" height="160" alt="image" src="https://github.com/user-attachments/assets/d1f982f5-59ca-49d8-a129-d9137aa8ee59" />

**Allowing LAN to WAN:**
`set firewall ipv4 name LAN-to-WAN default-action drop`  
`set firewall ipv4 name LAN-to-WAN default-log`  
`set firewall zone WAN from LAN firewall name LAN-to-WAN`  

`set firewall ipv4 name LAN-to-WAN rule 1 action accept`  
<img width="648" height="186" alt="image" src="https://github.com/user-attachments/assets/b81ba5fa-d3c3-4b7c-a6df-083e216d5453" />

**Allowing WAN to LAN:**
`set firewall ipv4 name WAN-to-LAN default-action drop`  
`set firewall ipv4 name WAN-to-LAN default-log`  
`set firewall zone LAN from WAN firewall name WAN-to-LAM`  

`set firewall ipv4 name WAN-to-LAN rule 1 action accept`  
`set firewall ipv4 name WAN-to-LAN rule 1 state established`  
<img width="663" height="238" alt="image" src="https://github.com/user-attachments/assets/ec359a90-2541-4b0d-82f5-427c2902006b" />
