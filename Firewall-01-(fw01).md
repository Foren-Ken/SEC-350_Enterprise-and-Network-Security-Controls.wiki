# Firewall 01 10.0.17.122, 172.16.50.2, 172.16.150.2
The Firewall 01 device provides both the ability to route and control what types of data is transferred. This router sits at the border of the WAN, LAN, and DMZ network, allowing interconnection between all three.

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
<img width="392" height="179" alt="image" src="https://github.com/user-attachments/assets/5bcf3c32-d5c1-4761-baee-e1d1cc1dc7a6" />
