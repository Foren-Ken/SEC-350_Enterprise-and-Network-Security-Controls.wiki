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

### Setting up RIP
`set protocol rip interface eth1`  
`set protocol rip network 172.16.50.0/29`  
<img width="645" height="85" alt="image" src="https://github.com/user-attachments/assets/be50d1ce-3c41-4c1a-9fad-2da31e3f4aa5" />

## nginx-ken setup (Uses Ubuntu) 
Initial setup:   
Please review [Road Warrior](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Road-Warrior-(RW%E2%80%9001)#defining-ip-address)'s guide on Ubuntu IP addresses using netplan to set up a static IP.  

`sudo apt install nginx`   
`sudo systemctl start nginx`   
`sudo systemctl enable nginx`  
`sudo firewall-cmd --permanent --add-service=http` or `sudo ufw allow "Nginx HTTP"`  
<img width="924" height="197" alt="image" src="https://github.com/user-attachments/assets/1e0f4914-cf40-46c3-bb66-ed7f4d283bb1" />

Then review the files located at `/var/ww/html` / `/usr/share/nginx/html`  

## dhcp-ken
### Setup
The following guide was referred to: https://medium.com/@sydasif78/setting-up-a-dhcp-server-on-ubuntu-a-guide-for-network-engineer-d620c5d7afb2  
Please review [Road Warrior](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Road-Warrior-(RW%E2%80%9001)#defining-ip-address)'s guide on Ubuntu IP addresses using netplan to set up a static IP.  
1. Install `isc-dhcp-server` using the command `sudo apt install isc-dhcp-server`
2. Check installation with `sudo systemctl status isc-dhcp-server`
3. `sudo nano /etc/dhcp/dhcpd.conf`
3. Create a backup with `sudo mv /etc/dhcp/dhcpd.conf /etc/dhcp/dhcpd.conf.orig`
4. Create a config with `sudo nano /etc/dhcp/dhcpd.conf`
5. The following config can be used:
`
default-lease-time 43200;  
max-lease-time 86400;  
option subnet-mask 255.255.255.0;  
option broadcast-address 172.16.150.255;  
option domain-name "local.lan";  
authoritative;  
subnet 172.16.150.0 netmask 255.255.255.0 {  
  range 172.16.150.100 172.16.150.150;  
  option routers 172.16.150.2;  
  option domain-name-servers 172.16.150.3;  
}  
`
## Passwordless Login:
On the MGMT device, the steps listed here should be conducted:  
https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Jump-Box-(jump%E2%80%90ken)  
Ensure that the public key is SSHed to web, the private SSHed to traveler.  
On the Windows device, use the commands (in powershell):
`Add-WindowsCapability -Online -Name OpenSSH.Client`  
`Add-WindowsCapability -Online -Name OpenSSH.Server`  
Restart the computer afterwards.  

Create the key with the following:   
ssh-keygen -t ed25519 -C "your-label-here"   
<img width="448" height="117" alt="image" src="https://github.com/user-attachments/assets/a75af15c-cf96-4280-9124-a9067de5f339" />

Using the following to copy the key over:    
scp location_of_key user@remotehost:location_to_save  
<img width="848" height="69" alt="image" src="https://github.com/user-attachments/assets/6394b0a1-5833-49bf-9829-4e6bdaf51e42" />

On the server, append the key to the authorized keys list:   exit
<img width="374" height="76" alt="image" src="https://github.com/user-attachments/assets/936eb049-9367-465b-8634-1a9d0178b0d5" />

I was now able to ssh without trouble
<img width="438" height="53" alt="image" src="https://github.com/user-attachments/assets/e90e237a-0d9a-4a31-9c68-fb98a69e0b3e" />