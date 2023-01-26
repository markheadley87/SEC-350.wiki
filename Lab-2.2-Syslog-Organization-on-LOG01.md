# Lab 2.2 Syslog Organization on LOG01

### Configure MGMT onto the ```172.16.150.0/24``` network by doing the following steps:

- Place the MGMT01 vm onto the SEC350-LAN network
- Once in the VM, change the password of the champuser account with ```passwd```
- Give it the ip address: ```172.16.150.10``` through ```nmtui```
- Set the default gateway and dns to: ```172.16.150.2```
- Turn the network on and off again inside of ```nmtui```
- Set the hostname with: ```sudo hostname mgmt01-{hostname}```

### Set NAT rules on the FW01 (cause you cant ping anything)

- Log onto the FW01 server
- Type these commands to add a new rule for NAT:

```
configure
set nat source rule 9 description "NAT from LAN to WAN"
set nat source rule 9 outbound-interface eth0 
set nat source rule 9 source address 172.16.150.0/29
set nat source rule 9 translation address masquerade
commit
save
```

- Create new DNS service rules as well using these chain of commands:

```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns fowarding system (This may go through, probably because we already did it in Lab 1.1 but it worked fine in my case)
commit
save
```

### Log Organization

- Log into LOG01 and re-comment the UDP and TCP lines in ```/etc/rsyslog.conf``` that we un-commented in Lab 1.1 (they start with "module(load= and then the line below that too)
- Install wget with: ```sudo yum install wget -y```
- Drop in the file [File](https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf) into the /etc/rsyslog.d/ directory using this command

```
cd /etc/rsyslog.d/
wget https://raw.githubusercontent.com/gmcyber/sec350-share/main/03-sec350.conf
```


