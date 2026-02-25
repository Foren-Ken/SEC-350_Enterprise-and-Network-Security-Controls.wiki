Welcome to the SEC-350_Enterprise-and-Network-Security-Controls wiki!

### Network Map
The following image displays the current map of the managed network.  
![SEC-350DiagramWeek6](https://github.com/user-attachments/assets/0a7d34c6-064f-4936-b97a-fccc400be9f1)


### IP Addresses
All IP addresses for all hosts, including those unincorporated yet.
|WAN/24|Purpose|
|-|-|
|[10.0.17.122](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Firewall-01-(fw01)) |Edge Router for WAN Network |
|[10.0.17.22](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Road-Warrior-(RW%E2%80%9001))|Simulated user accessing the contents of the web server|

|DMZ/29|Purpose|
|-|-|
|[172.16.50.2](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Firewall-01-(fw01))|Edge Router for DMZ Network|
|[172.16.50.3](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Website%E2%80%9001-(web01))|WAN Accessible Web Server|
|[172.16.50.5](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Website%E2%80%9001-(web01))|WAN Accessible Log Server|
|[172.16.50.4](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Jump-Box-(jump%E2%80%90ken))|WAN Accessible Jump Box|

|LAN/24|Purpose|
|-|-|
|[172.16.150.2](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Firewall-01-(fw01))|Edge Router for LAN Network|
|[172.16.150.3](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Management-Firewall)|Firewall Connecting LAN and MGMT|
|[172.16.150.50](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Workstation-1-(wks01))|Workstation in LAN Network|
|[172.16.150.10](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Management-01-(mgmt%E2%80%9001))|Management Device on LAN Network|

|MGMT/28|Purpose|
|-|-|
|[172.16.200.2](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Management-Firewall)|Firewall Connecting MGMT and LAN|
|[172.16.200.10](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Wazuh-(wazah%E2%80%9001))|wazuh Open Source Security Platform|
|[172.16.200.11](https://github.com/Foren-Ken/SEC-350_Enterprise-and-Network-Security-Controls/wiki/Workstation-2-(wks02))|Management Device on MGMT Network|
|172.16.200.12|Certificate Authority|

