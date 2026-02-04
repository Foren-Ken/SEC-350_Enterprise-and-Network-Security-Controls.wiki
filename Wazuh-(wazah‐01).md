Wazah 172.16.200.10
This is my log collection VM, it uses/will use Wazah.

## Initial Setup:
### Creation of KenUser Account
Just to ensure I keep my account creation skills sharp. I had used the `adduser` command to create the kenuser. In addition, the command `usermod -aG sudo kenuser` was utilized to add the new user to the accounts capable of sudo.  
<img width="598" height="400" alt="image" src="https://github.com/user-attachments/assets/ed12bb84-f6df-4efa-a1d8-ef8f25cc4887" />

### Change of Hostname:
Using the command `hostnamectl set-hostname wazuh-ken` I was successfully able to change the hostname of the device.  
<img width="565" height="95" alt="image" src="https://github.com/user-attachments/assets/0ff02bae-bdf6-48aa-9f54-6e81939fae39" />

### Setting up Netplan:
Check interface name with `ip a`  
<img width="805" height="206" alt="image" src="https://github.com/user-attachments/assets/aaffed7e-9b6f-40d7-ba82-440cee6fdedb" />
Check if netplan already exists by checking if a file exists with `ls /etc/netplan`  
<img width="415" height="47" alt="image" src="https://github.com/user-attachments/assets/721b0c60-7317-4c05-b53e-b22c59114147" />
Edit existing netplan. I added the following:  
<img width="794" height="328" alt="image" src="https://github.com/user-attachments/assets/72cf48a3-81ce-4647-a496-5c3398281a9f" />

### Hardening Netplan
Netplan should really only be accessible to root users due to the value of controlling the data flow (especially the default gateway IP due to how malicious actors can use it).
To do this, simply change the permissions on the file to 600 (only accessible to root) to protect it. This can be done using the command `sudo chmod 600 /etc/netplan/50-cloud-init.yaml`

### Testing and Verifying Netplan Config
The newly set netplan has not been imitated yet. To do this, simply use the command `sudo netplan try` to "try' the current configuration. When using the "try" argument, it will give a 120 second grace period where if no action is made, it will revert to the previous netplan. This is especially important when configuring remote systems to prevent accidentally shutting one's self out of the device and having to go on-site to fix it. There is also `sudo netplan apply` which instantly changes the netplan without the safety period.  
<img width="655" height="176" alt="image" src="https://github.com/user-attachments/assets/36cca6f8-a93d-426b-a755-4f62cd5ca7da" />
