# Lab 4.1 - Network Firewalls 1

### Firewall commands (temp, remove and place later)
```
"set zone-policy zone WAN interface eth0"
"set firewall name Wan-to-DMZ default-action drop"
"set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ"
"set firewall name rule x ... "
```
- Monitor firewall logs at: ```/var/log/messages```

========================================================================

### Prerequisites Before You Begin
- Make sure you can do the following before progressing in the lab (this step is extremely important for the success of your lab).
```
rw01 can ping web01 via its static route, rw01 can browse to web01
wks01 can browse web01
wks01 can browse wazuh 
web01 can ping wazuh
```

### Configuring fw01 Zones
- Type the following commands to set zones and their names: 
```
configure
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit save
```

## Creating default drop and log rules across fw01 (WAN AND DMZ)

### Firewalls for WAN and DMZ
- Set up the firewalls for default actions and logging:
```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```
- Assign those firewalls to Zones (WAN AND DMZ)
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```
### Adding Rules to the Firewalls (WAN AND DMZ)
- To add rules to the different firewalls we have setup, follow these commands:
```
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
commit
save
```
- And now to allow the established connections back out, we do the following commands:
```
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable
commit
save
```

### DMZ and LAN Traffic
- Create the firewall zones using these commands:
```
set firewall name LAN-to-DMZ default-action drop
set firewall name DMZ-to-LAN default-action drop
set firewall name LAN-to-DMZ enable-default-log 
set firewall name DMZ-to-LAN enable-default-log
```
- Assign those firewalls to Zones (WAN AND DMZ)
```
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN 
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ 
commit
save
```
- To test to make sure these rules were applied correctly, go onto the web01 server and type the command:
```
curl https://172.16.200.10:1514
```
- If it worked correctly, should see an image like this
![image](https://user-images.githubusercontent.com/71234063/217879957-a2178ca3-9824-4eb7-9f9c-d5207593ef5f.png)

- To allow the connection, type this series of commands on FW01 (main firewall):
```
set firewall name DMZ-to-LAN rule 10 action accept
set firewall name DMZ-to-LAN rule 10 description "Wazuh agent communications with Wazuh server"
set firewall name DMZ-to-LAN rule 10 destination address 172.16.200.10
set firewall name DMZ-to-LAN rule 10 destination port 1514,1515
set firewall name DMZ-to-LAN rule 10 protocol tcp
commit
```
- Check the rules to make sure everything was entered properly with: 
```
show firewall name DMZ-to-LAN rule 10
```
- If everything is good, exit that and type ```save``` to save it to boot.

### Allow the Wazuh traffic back
- To allow the connection back, type the following commands:
```
set firewall name LAN-to-DMZ rule 1 action accept
set firewall name LAN-to-DMZ rule 1 state established enable
commit
```
- Check the firewall "LAN-to-DMZ" to make sure everything is correctly set, then save like before. 

### LAN-TO-WAN Firewall Setup
- This firewall rule is a lot more lenient, so therefore, we only have to set the following rules: 
```
set firewall name LAN-to-WAN default-action drop
set firewall name LAN-to-WAN enable-default-log
set zone-policy zone WAN from LAN firewall name LAN-to-WAN
set firewall name LAN-to-WAN rule 1 action accept
commit
```
- Check to make sure this is right, this is the most different ruleset so this is important:
```
show firewall name LAN-to-WAN rule 1
show zone-policy
```
- If all seems right, go ahead and save.
- Now because I forgot to set the WAN-to-LAN setup, we'll do that now.
```
set firewall name WAN-to-LAN default-action drop
set firewall name WAN-to-LAN enable-default-log
set zone-policy zone LAN from WAN firewall name WAN-to-LAN
set firewall name WAN-to-LAN rule 1 action accept
set firewall name WAN-to-LAN rule 1 state established enable
commit
```
- Check to make sure the traffic works (which it should), if so, save.

### LAN to DMZ changes and setup
- We need to add some allowed ports on the LAN-to-DMZ firewall so that we have access to port 80/tcp and 22/tcp
- Port 80/tcp from LAN to web01
- Port 22/tcp from mgmt01 to DMZ
- To set these rules, follow these commands:
```
set firewall name LAN-to-DMZ rule 10 action accept
set firewall name LAN-to-DMZ rule 10 description "Allow HTTP from LAN to web01"
set firewall name LAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name LAN-to-DMZ rule 10 destination port 80
set firewall name LAN-to-DMZ rule 10 protocol tcp
set firewall name DMZ-to-LAN rule 1 action accept
set firewall name DMZ-to-LAN rule 1 state established enable
set firewall name LAN-to-DMZ rule 11 action accept
set firewall name LAN-to-DMZ rule 11 description "Allow SSH from MGMT01 to DMZ"
set firewall name LAN-to-DMZ rule 11 destination address 172.16.50.0/29
set firewall name LAN-to-DMZ rule 11 source address 172.16.150.10
set firewall name LAN-to-DMZ rule 11 destination port 22
set firewall name LAN-to-DMZ rule 11 protocol tcp
commit
```
### FW-MGMT Setup
- Run these series of commands to setup the LAN-to-MGMT Firewall and MGMT-to-LAN Firewall

```
set zone-policy zone LAN interface eth0
set zone-policy zone MGMT interface eth1
set firewall name LAN-to-MGMT default-action drop
set firewall name MGMT-to-LAN default-action drop
set firewall name LAN-to-MGMT enable-default-log
set firewall name MGMT-to-LAN enable-default-log
set zone-policy zone LAN from MGMT firewall name MGMT-to-LAN
set zone-policy zone MGMT from LAN firewall name LAN-to-MGMT
set firewall name LAN-to-MGMT rule 10 action accept
set firewall name LAN-to-MGMT rule 10 description "Allow 1514,1515 from LAN to Wazuh"
set firewall name LAN-to-MGMT rule 10 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 10 destination port 1514
set firewall name LAN-to-MGMT rule 10 destination port 1515
set firewall name LAN-to-MGMT rule 10 protocol tcp
set firewall name MGMT-to-LAN rule 1 action accept
set firewall name MGMT-to-LAN rule 1 state established enable
set firewall name LAN-to-MGMT rule 11 action accept
set firewall name LAN-to-MGMT rule 11 description "Allow 443/tcp from LAN to Wazuh"
set firewall name LAN-to-MGMT rule 11 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 11 destination port 443
set firewall name LAN-to-MGMT rule 11 protocol tcp
set firewall name LAN-to-MGMT rule 12 action accept
set firewall name LAN-to-MGMT rule 12 description "Allow 22/tcp from LAN to Wazuh"
set firewall name LAN-to-MGMT rule 12 destination address 172.16.200.10
set firewall name LAN-to-MGMT rule 12 destination port 22
set firewall name LAN-to-MGMT rule 12 protocol tcp
set firewall name MGMT-to-LAN rule 10 action accept
set firewall name MGMT-to-LAN rule 10 description "Allow MGMT initiate LAN connections"
set firewall name MGMT-to-LAN rule 10 destination address 172.16.150.0/24
set firewall name MGMT-to-LAN rule 10 source address 172.16.200.0/28
set firewall name MGMT-to-LAN rule 10 protocol tcp
set firewall name LAN-to-MGMT rule 1 action accept
set firewall name LAN-to-MGMT rule 1 state established enable
set firewall name MGMT-to-LAN rule 11 action accept
set firewall name MGMT-to-LAN rule 11 description "Allow MGMT initiate DMZ connections"
set firewall name MGMT-to-LAN rule 11 destination address 172.16.50.0/29
set firewall name MGMT-to-LAN rule 11 source address 172.16.200.0/28
set firewall name MGMT-to-LAN rule 11 protocol tcp
















