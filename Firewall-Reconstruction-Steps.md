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

### Configuring Gateway, DNS, IP Addresses, RIP, and NAT   
First step is the initial description of each interface:    
This is done with the following command syntax `set interfaces ethernet ethX description "Description"`  
<img width="637" height="119" alt="image" src="https://github.com/user-attachments/assets/b32bc1e5-7f93-4332-ae02-a8c89cb9a102" />   
Now the addresses and subnet can be set. The following is how:   
<img width="623" height="83" alt="image" src="https://github.com/user-attachments/assets/4de15d79-fac5-4868-9678-72b9450e588b" />   
The result being the following:   
<img width="720" height="222" alt="image" src="https://github.com/user-attachments/assets/147bc9dd-d070-498f-8d8c-ab4fd368b0a1" />   
Now, setting the static routes is necessary. This is to direct traffic by default. Both the DNS source and next-hop is displayed:   
<img width="655" height="68" alt="image" src="https://github.com/user-attachments/assets/d57e26f8-8277-42ab-ba09-30a30d5965e7" />  
If all steps were followed, the following should work:  
<img width="719" height="166" alt="image" src="https://github.com/user-attachments/assets/5f7d94c5-ecef-4d92-bd1d-a1108d07fc19" />  
NAT Rules are necessary to allow the different networks communicate with the outside WAN:  
<img width="660" height="133" alt="image" src="https://github.com/user-attachments/assets/d5ebcc74-cbda-4cd1-9c05-6111bb93ac78" />   
<img width="660" height="134" alt="image" src="https://github.com/user-attachments/assets/ab9a05d8-ec41-4f08-8e8c-e8151fefb1e1" />   
The following shows the same as before:
<img width="351" height="193" alt="image" src="https://github.com/user-attachments/assets/df2a48b0-dd88-459f-aa1a-fccc2822515b" />    
DNS Forwarding was configured with the following:     
`set service dns forwarding listen-address 172.16.50.2`  
`set service dns forwarding allow-from 172.16.50.0/29`  
`set service dns forwarding system`  
<img width="637" height="99" alt="image" src="https://github.com/user-attachments/assets/9daf06af-ee4a-4f2c-aaca-07f9d793e234" />  
<img width="646" height="67" alt="image" src="https://github.com/user-attachments/assets/5f3269f4-8fe7-4aab-962c-706ecaf4f665" />  
RIP is simple to set up. The only network mgmt must know is DMZ. To do so, the following was done:   
<img width="539" height="79" alt="image" src="https://github.com/user-attachments/assets/6c1ba424-6e01-4cd1-a0ed-4f41ef312083" />   
### Port Forwarding for Nginx:
<img width="688" height="193" alt="image" src="https://github.com/user-attachments/assets/7b2cccee-92d7-4e58-abd6-0d9504926477" />
<img width="408" height="207" alt="image" src="https://github.com/user-attachments/assets/873e0f78-299a-41a4-b1f3-dc88b3734e3a" />

### Configuring Zones With Firewalls
