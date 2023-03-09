# Lab 3.1 Segmentation 1

### Setting up WKS01

- Make sure the VM is on the LAN network in VCenter
- Once in the VM, go to:
```
Control Panel > Network and Internet > Network and Sharing Center > Ethernet > Properties > TCP/IPV4
```
- Make the following changes to the network settings:
```
IP Address:  172.16.150.50
Netmask:  255.255.255.0
Gateway:  172.16.150.2
DNS:  172.16.150.2
```
- Change the hostname and create and administrative user (rebooting as needed)
- Create a new user and make it an Admin account by doing these steps:
```
Navigate to: Control Panel > User Accounts > User Accounts > Manage Another Account > Add a new user in PC settings
Follow the steps given there
Then change the account type once the account is created either right after creation, or in the same directory as above. 
```
### Setting up FW01-MGMT

- Login to FW01-MGMT using the VYOS credentials in the passwords document
- Set the hostname by typing:
```
configure
set system host-name fw01-mgmt-{name}
commit
save
exit
```
- Set the eth interface descriptions with these commands:
```
configure
set interface ethernet eth(0,1) description SEC350-(LAN/MGMT)
commit
save
```
- Set the IP's to each interface by typing:
```
configure (if you exited)
set interface ethernet eth0 address 172.16.150.3/24
set interface ethernet eth1 address 172.16.200.2/28 
commit
save
```
- Set the DNS routing and forwarding and next hop with these commands: 
```
configure
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
commit
save
set protocols static route 0.0.0.0/0 next-hop 172.16.150.2
set system name-server 172.16.150.2
commit
save
```
- Setup RIP on the firewall
```
set protocols rip interface eth0
set protocols rip network 172.16.200.0/28
```

### Setting up FW01 

- Setup your new NAT rule for the MGMT network:
```
set nat source rule 20 description "NAT from MGMT to WAN"
set nat source rule 20 outbound-interface eth0
set nat source rule 20 source address 172.16.200.0/28
set nat source rule 20 translation address masquerade
commit
save
```
- Allow DNS Forwarding
```
set service dns forwarding listen-address 172.16.200.2
set service dns forwarding allow-from 172.16.200.0/28
```
- Configure Rip:
```
set protocols rip interface eth2
set protocols rip network 172.16.50.0/29
commit
save
```

### Setting up MGMT02

- Using the steps we used to setup WKS01, setup MGMT02 with the following information
```
IPV4 Settings for MGMT02
IP Address:  172.16.200.11
Netmask:  255.255.255.240 (yes this is a /28)
Gateway:  172.16.200.2
DNS:  172.16.200.2
```
- Change the hostname to mgmt02-{yourname}
- Add an admin user {yourname} using the steps we used in WKS01

### Setup Wazuh

- Make sure the Wazuh server is on the MGMT network in VCenter
- Configure the network settings with the following details (we're using netplan for this):
```
IP: 172.16.200.10/28
Gateway:  172.16.200.2
DNS: 172.16.200.2	
Hostname: wazuh-yourname
```
- Configure netplan like this in the directory ```sudo nano /etc/netplan/00-installer-config.yaml```: 
```
network:
 ethernets:
  ens160:
   dhcp4:no
   addresses: [172.16.200.10/28]
   routes:
     - to: default
       via: 172.16.200.2
   nameservers:
     addresses: [172.16.200.2]
 version: 2
```
- Set the hostname with: ```sudo hostname wazuh-{yourname}```
- Reboot the Wazuh server for the netplan config to take effect.
 






