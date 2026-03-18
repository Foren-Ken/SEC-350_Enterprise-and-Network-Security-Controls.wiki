All Steps for:  
traveler-ken  
The above is the replacement for road-warrior from before. It has been replaced with a Windows device. This will handle simulated outside connections into the network. This will also contain a keypair to allow passwordless connection between the host and jumpbox. 
  
edge01-ken  
Replaces the old firewall/router setup from before. Very similar/same as previous config  

dhcp-ken  
New addition. Must provide the ability to provide addresses from 172.16.150.100 to .150, sets the router as 172.16.150.2 and have the DNS be the same as the router's address. 

nginx-ken  
Just have a non-default page with the name of the device on it.  