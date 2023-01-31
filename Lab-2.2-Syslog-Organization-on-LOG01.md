# Lab 2.2 Syslog Organization on LOG01

### Configure MGMT onto the ```172.16.150.0/24``` network by doing the following steps:

- Place the MGMT01 vm onto the SEC350-LAN network
- Once in the VM, change the password of the champuser account with ```passwd```
- Give it the ip address: ```172.16.150.10``` through ```nmtui``` making sure to set the IPv4 to Manual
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
set nat source rule 9 source address 172.16.150.0/24
set nat source rule 9 translation address masquerade
commit
save
```

- Create new DNS service rules as well using these chain of commands:

```
set service dns forwarding listen-address 172.16.150.2
set service dns forwarding allow-from 172.16.150.0/24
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

- Restart rsyslog on LOG01 using systemctl
- Log on to WEB01 and send a logger message: ```logger -t SEC350 Testing web01 -> log01 custom rsyslog configuration```
- Log back onto log01 and type these two commands:

```
ls -lR --color /var/log/remote-syslog/
cat /var/log/remote-syslog/web01-{yourname}/{Date+SEC350.log}
```

### WEB01: Logging Authorization Events

- Login to web01 and create the file add these lines into ```/etc/rsyslog.d/sec350-client.conf```

```
user.notice @172.16.50.5
authpriv.* @172.16.50.5
```

- Restart rsyslog through systemctl
- SSH into web01 from rw01 making sure to get the password wrong 2 or so times, then login correctly
- SSH into log01 through mgmt01 and type these commands to see the invalid password logs:

```
cd /var/log/remote-syslog/web01-{yourname}/
ls (To show the log files)
cat {date+sshd.log}
```

- You should see the logs for the failed password logins

### Show the Tree Structure

- cd to ```/var/log/remote-syslog```
- type the command ```tree```

### Changing a vyos Password

```
configure
set system login user {username} authentication plaintext-password {password}
commit (This stores and encrypts the password)
save
````

### How to Enable Keybased SSH Authentication

- Type the command ```ssh-keygen``` on your local machine (or VM box in our case, rw01 or mgmt are good examples)
- Save the file to its default suggested location (The key will be called ```id_rsa``` and the associated public key is ```id_rsa.pub```)
- To copy your public key to a server, use the command: ```ssh-copy-id {username}@{host address}
- Say yes if prompted
- Enter your password if prompted
- To authenticate to your server using the key you just made, type this command ```ssh {username}@{host address}```
- Type yes if prompted to save fingerprint
- If you have a passphrase, enter that to login, if not, you'll be logged in automatically


