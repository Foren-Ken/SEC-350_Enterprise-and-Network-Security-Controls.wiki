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
### Creating Zones
Finally the device will match its name. Each network connected to the fw01 device will now have a firewall associated with it, controlling the flow of traffic between. The following will get us set up with the firewall creation:  
`set firewall zone WAN`  
`set firewall zone LAN`  
`set firewall zone DMZ`  
`set firewall zone WAN member interface eth0`  
`set firewall zone LAN member interface eth1`  
`set firewall zone DMZ member interface eth2`  
<img width="526" height="211" alt="image" src="https://github.com/user-attachments/assets/8bac8408-b0d2-41d7-b7b5-50c12cfc80bb" />  
Now the firewall is on complete lockdown, meaning that all data is stuck within their own regions. Good thing we don't rely too much on chrome remote desktop. 
### Creating Firewalls
Zones allow us to describe to the machine, on a level it understands, which interfaces are what to us. Now with this we can tell the firewall what "routes" should be allowed so we can apply firewall. Luckily, the firewalls and routes are created together:  
`set firewall ipv4 name [Name describing which zone to the other] default action drop` tells the firewall to block anything without exception.  
`set firewall ipv4 name [previously chosen name] default-log` telling the firewall when the default action happens, log that it did.  
`set firewall ipv4 name zone [To Zone] from [From Zone] firewall name [chosen name]` to set which zones are affected by the rule.  

Or a more specific method can be used:

`edit firewall ipv4 name [Name describing which zone to the other]`  
`set default-action drop`  
`set default-log`  
`top` (Returns to the top of the firewall hierarchy)  
`set firewall zone [to zone] from [from zone] firewall name [firewall name chosen]`  
<img width="997" height="329" alt="image" src="https://github.com/user-attachments/assets/ee975c92-962b-410e-b5ad-bea447e9b89c" />
<img width="420" height="530" alt="image" src="https://github.com/user-attachments/assets/5c710d4f-d9ea-4397-bc95-feeb8b5a8727" />

Two being done at once:  
<img width="998" height="483" alt="image" src="https://github.com/user-attachments/assets/af4ea51e-a802-4a23-ba38-72e305452b5f" />


### Creating Rules
Quick Tips:
`show firewall ipv4 name (NAME) rule (RULE)` provides info about rules.   
`show firewall ipv4 name (NAME)` provides info about the firewall itself.   

Like creating the firewalls, a similar method can be used to create rules.
`edit firewall ipv4 name [name of firewall]`  
`edit rule 10`   
`set X`  
`set Y`   
`set Z`
`up`  
`edit rule 20`  
(Same thing as before)  
`top` can be used to re-navigate to the top of the hierarchy, this allows a new firewall to be accessed. Two `up` can also serve the same in the scenario.  
<img width="724" height="555" alt="image" src="https://github.com/user-attachments/assets/ab3426a5-02c5-42cf-ab00-c50a9b92f1a5" />

This can be visualized when viewing the results of `show firewall` in the config menu. 

DMZ-to-LAN Rules:
|#|Specification|
|-|-|
|Rule 1| Allow if Connection is Established|
|Rule 10| Allow if the destination address is 172.10.200.10 and the port destination is either 1515 or 1514/tcp|
<img width="474" height="406" alt="image" src="https://github.com/user-attachments/assets/277ab4c1-1c02-406e-86df-f4b16e1c4e12" />

DMZ-to-WAN Rules:
|#|Specification|
|-|-|
|Rule 1| Allow if Connection is Established|
<img width="372" height="200" alt="image" src="https://github.com/user-attachments/assets/e32fb31a-9534-42d9-be19-0114161a6a21" />

***

WAN-to-LAN Rules:
|#|Specification|
|-|-|
|Rule 1|Allow if Connection is Established|
<img width="379" height="200" alt="image" src="https://github.com/user-attachments/assets/5398e8f3-71a8-4f7a-a431-c8adc25854ab" />

WAN-to-DMZ Rules:
|#|Specification|
|-|-|
|Rule 10|Allow if the target address is 172.16.50.3 and port destination is 80/tcp|
<img width="474" height="305" alt="image" src="https://github.com/user-attachments/assets/6fe229c1-f5ea-4763-baff-385e258e251a" />

***

LAN-to-DMZ Rules:
|#|Specification|
|-|-|
|Rule 1|Allow if Connection is Established|
|Rule 10|Allow if destination port is 80/tcp|
|Rule 20|Allow if source is 172.16.150.10 and destination is 22/tcp|
<img width="481" height="607" alt="image" src="https://github.com/user-attachments/assets/9e194a3c-021b-4aa9-bfe8-9743acf58fdb" />

LAN-to-WAN Rules:
|#|Specification|
|-|-|
|Rule 1|Allow if Connection is Established|
<img width="349" height="180" alt="image" src="https://github.com/user-attachments/assets/7aacaeb8-53f4-4fd3-86a7-44be970a943b" />

## Setting port forwarding for WEB01:
Instead of letting the outside know the IPs within the DMZ, simply setting a rule "If anything from WAN wants to use port 80, automatically send them over to the webserver. Also, why let the webserver know anything about the outside network? Might as well make the router seem as if its the source".   
<img width="400" height="242" alt="image" src="https://github.com/user-attachments/assets/33f3794b-49c4-4e9b-80da-81ed78dfc961" />  

If done correctly, the router will seem like the webserver to the client.   
<img width="312" height="66" alt="image" src="https://github.com/user-attachments/assets/99bdd69c-e530-4bff-be4a-0b716e22aab0" />  

## Setting port forwarding for jump-ken   
Similar to before, but with a couple changes:    
<img width="393" height="237" alt="image" src="https://github.com/user-attachments/assets/2c538cf1-4cf1-4e14-bf55-c95ac313d484" />   
Since the interaction is not piggybacking off a previous rule like portforwarding for WEB01, we must create a firewall rule which support traffic from WAN to the jumpbox at 172.16.40.4. This is done with the following:    
<img width="542" height="162" alt="image" src="https://github.com/user-attachments/assets/28b0f9a0-24d3-47a1-a62f-3c35fbdcaf92" />

