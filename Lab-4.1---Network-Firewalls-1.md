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

## Creating default drop and log rules across fw01

### Firewalls for WAN and DMZ
- Set up the firewalls for default actions and logging:
```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```
- Assign those firewalls to Zones
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```
### Adding Rules to the firewalls.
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




