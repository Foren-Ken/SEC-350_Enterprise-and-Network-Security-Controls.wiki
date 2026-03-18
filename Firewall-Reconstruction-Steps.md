### Network Device Setup
Setting up the necessary connections.
Net0 = WAN
Net1 = LAN
Net2 = DMZ
<img width="647" height="330" alt="image" src="https://github.com/user-attachments/assets/61cd8731-d5bd-4678-8597-d853ef5515cc" />
### Setting up Hostname
To setup the hostname, the following can simply be done:  
1. `configure`
2. `set system host-name edge01-ken`
3. `commit`
4. `save`  
<img width="383" height="146" alt="image" src="https://github.com/user-attachments/assets/f5c7790f-0009-4c83-a750-e0de2233591a" />  
Upon exiting and logging back in, the following hostname is shown:  
<img width="283" height="62" alt="image" src="https://github.com/user-attachments/assets/6cae8639-c8fd-4ad4-ad52-b6d4e4bacc9c" />

### Configuring Gateway, DNS, IP Addresses
First step is the initial assignment of IP addresses for each network the router provides for:  
