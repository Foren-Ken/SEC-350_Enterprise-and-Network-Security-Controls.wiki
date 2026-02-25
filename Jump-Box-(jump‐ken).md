# Jump Box (jump-ken)
This box serves to allow unsafe traffic from the WAN to the internal network by having extra controls and rules which mitigate the abilities of attackers.

## Initial Setup:
The classic `adduser kenuser` and `usermod -aG sudo kenuser` to create a name sudoers account. `sudo hostnamectl set-hostname jump-ken` was utilized as well.  
<img width="248" height="63" alt="image" src="https://github.com/user-attachments/assets/aa1885ba-cdfe-4e6a-ad52-a854cea5e832" />

Modifying netplan, located at `/etc/netplan/50-cloud-init.yaml` allowed me to set the necessary network configuration to work on the DMZ network:
<img width="787" height="338" alt="image" src="https://github.com/user-attachments/assets/962322ae-5693-451e-ad4a-5297cc323623" />

Passwordless Login:
Since there is no direct connection from web01 and the jumpbox, I had used the mgmt device to generate and distribute the keys between jump-ken and the rw-ken device. The following command was used to create the keypair `ssh-keygen -t ed25519`.

The following command was used to move the public key from the mgmt to jump-ken:  
`ssh-copy-id -i /home/kenuser/keys/jump-ken.pub kenuser@172.16.50.4`  
<img width="1370" height="425" alt="image" src="https://github.com/user-attachments/assets/296c1872-c2d8-42b1-bef6-26a680d4d060" />

To copy the info to the roadwarrior box, the following was simply done:  
`scp /home/kenuser/keys/jump-ken kenuser@10.0.17.22:/home/kenuser/keys/`  
<img width="1322" height="109" alt="image" src="https://github.com/user-attachments/assets/c7863e5a-ab33-4137-b337-f1c8c674c86e" />

Now, the rw01 device is able to successfully SSH into the jumpbox without the need of a password:  
<img width="566" height="221" alt="image" src="https://github.com/user-attachments/assets/5095d050-1ad3-4641-af92-5e4f7b1ceb4c" />


## Installing Wazuh:
After having the file sent over by mgmt01, I was able to normally install it.  
<img width="1522" height="400" alt="image" src="https://github.com/user-attachments/assets/6758fe82-c712-43b8-9f21-7c2288f4e185" />
