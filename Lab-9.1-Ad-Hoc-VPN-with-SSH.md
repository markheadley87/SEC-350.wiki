# Lab 9.1 Ad Hoc VPN with SSH

### Firewall commands to setup the connections on VYOS@EDGE: 
```
set firewall name DMZ-to-LAN rule 15 action accept
set firewall name DMZ-to-LAN rule 15 protocol tcp
set firewall name DMZ-to-LAN rule 15 destination port 3389
set firewall name DMZ-to-LAN rule 15 source address 172.16.50.4
set firewall name DMZ-to-LAN rule 15 destination address 172.16.200.11
```
### Firewall commands to setup the connections on VYOS@MGMT:
```
set firewall name LAN-to-MGMT rule 40 action accept
set firewall name LAN-to-MGMT rule 40 protocol tcp
set firewall name LAN-to-MGMT rule 40 destination port 3389
set firewall name LAN-to-MGMT rule 40 source address 172.16.50.4
set firewall name LAN-to-MGMT rule 40 172.16.200.11
```
### Windows Powershell SSH command to allow a tunnel:

```ssh -N -L 13389:172.16.200.11:3389 champuser@10.0.17.119```
- RDP Client IP and Port:
```127.0.0.1:13389```
- Login using MGMT02 Login