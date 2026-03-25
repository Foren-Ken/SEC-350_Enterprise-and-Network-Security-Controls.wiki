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

## Port Forwarding for Nginx:
<img width="688" height="193" alt="image" src="https://github.com/user-attachments/assets/7b2cccee-92d7-4e58-abd6-0d9504926477" />  

<img width="408" height="207" alt="image" src="https://github.com/user-attachments/assets/873e0f78-299a-41a4-b1f3-dc88b3734e3a" />  

## Port Forwarding for Jump-Box  
The following allows for the creation of destination nat rule 20:  
`edit nat destination rule 20`  
`set description SSH->JUMP-KEN`  
`set destination port 22`  
`set inbound-interface name eth0`  
`set protocol tcp`  
`set translation address 172.16.50.4`  
`set translation port 22`  


### Configuring Zones With Firewalls  
Setting up the initial zones:  
<img width="556" height="226" alt="image" src="https://github.com/user-attachments/assets/915be902-2f61-48db-abf6-2a1352148892" />  
Setting up firewall zone connections:  
<img width="716" height="228" alt="image" src="https://github.com/user-attachments/assets/2cbad8e0-d214-4447-b580-d7fe1a2c1154" />  

<img width="672" height="156" alt="image" src="https://github.com/user-attachments/assets/054a5995-14fb-499c-828f-4cb90763b4c3" />  

<img width="654" height="229" alt="image" src="https://github.com/user-attachments/assets/19dc43b4-3a30-432d-ad42-b35ad5e20852" />  

<img width="666" height="183" alt="image" src="https://github.com/user-attachments/assets/aebd1ca7-f912-423d-ab71-29459dd4edab" />  

<img width="652" height="267" alt="image" src="https://github.com/user-attachments/assets/3dd7ae03-7f21-4158-baa9-c838017f47a5" />  

<img width="657" height="182" alt="image" src="https://github.com/user-attachments/assets/9eec296f-4b3b-45cb-b230-fd6e9e994b91" />  
### WAN-to-DMZ Requirements:  
1. Established Allowed Back  
2. WAN can get to nginx on TCP/80  
3. WAN can get to jump on TCP/22  
<img width="465" height="243" alt="image" src="https://github.com/user-attachments/assets/02013745-d1d4-48c7-afe0-f29e94827b3c" />  

<img width="547" height="352" alt="image" src="https://github.com/user-attachments/assets/bac70956-187d-4a46-910a-db6d53dc24be" />  

<img width="472" height="182" alt="image" src="https://github.com/user-attachments/assets/fc73e0bc-aa90-4d6f-a245-855494ba9076" />  

### DMZ-to-WAN Requirements:
1. Established Allowed Back  
2. Nginx can ping any host on the WAN (Before Firewall Set Up Fully)  
<img width="470" height="210" alt="image" src="https://github.com/user-attachments/assets/2951a226-055e-4e68-bef8-a9161158541f" />

### WAN-to-LAN Requirements:
1. Established Allowed Back    
<img width="462" height="134" alt="image" src="https://github.com/user-attachments/assets/f82d2cc3-d2dd-4f34-8bf8-6fba93775f86" />

### LAN-to-WAN Requirements:
1. Accept All  
<img width="461" height="177" alt="image" src="https://github.com/user-attachments/assets/bd5d69aa-748f-4f36-a669-15e16213084b" />  

### DMZ-to-LAN Requirements:
1. Established Allowed Back      
2. Can TCP/1514,1515 to Wazuh     
<img width="215" height="111" alt="image" src="https://github.com/user-attachments/assets/5d0231f2-ac02-4325-8490-c0c07f585986" />  
  
<img width="495" height="245" alt="image" src="https://github.com/user-attachments/assets/8f5811e4-4a06-43ac-b46c-0951c8c57967" />  
  

  
### LAN-to-DMZ Requirements:
1. Established Allowed Back   
2. tcp/80 allowed to nginx  
3. tcp/22 allowed to all  
4. DMZ from mgmt01  
<img width="467" height="132" alt="image" src="https://github.com/user-attachments/assets/918634a9-524d-44ea-bcd0-42509ad28e15" />  

<img width="557" height="257" alt="image" src="https://github.com/user-attachments/assets/59ea2821-8a76-4d3a-962d-1826f8e22662" />  

<img width="406" height="98" alt="image" src="https://github.com/user-attachments/assets/0c699eb8-a7d4-4451-be50-ee345fd4d2c7" />  

### SSH
SSH is configured with the following commands:  
`set service ssh port 22`  
`set service ssh listen-address 172.16.150.2`  