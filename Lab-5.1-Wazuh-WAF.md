# Lab 5.1 Wazuh WAF

### Adding prerequisite firewall rules

- Head to vyos and set the following rules on the firewall

- WAN-to-DMZ
- Make sure WAN-to-DMZ has a return rule 1 setup. If not, type these commands
```
set firewall name WAN-to-DMZ rule 1 action accept
set firewall name WAN-to-DMZ rule 1 state established enable
commit
save
```
- Once we've setup the return rule, setup DMZ-to-WAN rule 999 with the following commands:
```
set firewall name DMZ-to-WAN rule 999 action accept
set firewall name DMZ-to-WAN rule 999 source address 172.16.50.3
```
### Adding mod_security

- Head onto web01 and copy this command onto the VM
```
sudo yum install mod_security mod_security_crs php php-common php-opcache php-cli php-gd php-curl php-mysqlnd -y
```