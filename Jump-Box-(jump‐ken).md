# Jump Box (jump-ken)
This box serves to allow unsafe traffic from the WAN to the internal network by having extra controls and rules which mitigate the abilities of attackers.

## Initial Setup:
The classic `adduser kenuser` and `usermod -aG sudo kenuser` to create a name sudoers account. `sudo hostnamectl set-hostname jump-ken` was utilized as well.  
<img width="248" height="63" alt="image" src="https://github.com/user-attachments/assets/aa1885ba-cdfe-4e6a-ad52-a854cea5e832" />

Modifying netplan, located at `/etc/netplan/50-cloud-init.yaml` allowed me to set the necessary network configuration to work on the DMZ network:
<img width="787" height="338" alt="image" src="https://github.com/user-attachments/assets/962322ae-5693-451e-ad4a-5297cc323623" />
