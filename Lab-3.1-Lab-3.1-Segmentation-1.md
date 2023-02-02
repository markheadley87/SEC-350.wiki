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
- 
