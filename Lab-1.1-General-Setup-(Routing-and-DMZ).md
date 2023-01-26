# Welcome to Lab 1.1 Routing and DMZ

### Configuring RW01

- Make sure the system is on the correct network (in this case thats SEC350-WAN)
- Change the password using ```passwd {username}```
- Add a sudo user by typing the following command chain:
```
sudo adduser {username}
sudo adduser {username} sudo
```
- Set the hostname with ```sudo hostname {hostname}```
- Set the network settings using ```nmtui``` in terminal

### Configuring FW01

- Make sure the VM is connected to the DMZ network
- Add a new network to the VM and make sure its connected to the LAN network
- Set the hostname using these commands: 
```
configure
set system host-name fw01-{name}
commit
save
exit
```
(there will be lots of that ^ "commit, save, exit")

- Log back in
- Check to make sure the interface isn't using DHCP by typing: ```show interfaces```
- Set a description for each interface by typing:
```
configure
set interface ethernet eth(0,1,2) description SEC350-(WAN/DMZ/LAN)
commit
save
```
(Make sure to commit and save after every description (0,1,2)

- Set the IPs for each of the ethernet interfaces by typing:
```
configure (if you exited)
set interface ethernet eth0 address 10.0.17.119/24
set interface ethernet eth1 address 172.16.50.2/29 
set interface ethernet eth2 address 172.16.150.2/24
commit
save
```
(Commit and save after each)

- Set the default gateway and DNS so the firewall has access to the internet by typing:
```
configure
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save
```
(Commit and save after each command like normal, im just gonna put a == there for reference next time)

- Test with a ping to google

### Configure WEB01

- Make sure the VM is on the correct network (in this case its the DMZ network)
- Login as root using the passwords from the password sheet
- Add a sudo user using the commands:
```
adduser {username}
passwd {username}
passwd root (resets the root account password as well while we're doing this)
usermod -aG wheel {username}
```

- Type: ```nmtui``` set the ip to ```172.16.50.3/29``` (include the subnet) and set gateway+dns to ```172.16.50.2```
- Turn the interface off and on again to make it apply
- Set hostname with ```sudo hostname {hostname}
- Logout and login as the new user
- Run ifconfig to make sure the IP saved
- Ping 172.16.50.2

### Make FW01 do NAT and DNS forwarding

- Configure the NAT:
```
configure
set nat source rule 10 description "NAT from DMZ to WAN"
set nat source rule 10 outbound-interface eth0 
set nat source rule 10 source address 172.16.50.0/29
set nat source rule 10 translation address masquerade
commit
save
```
(== see above)

- Show the NAT rule with: show ```nat source rule 10```
- Restart web01 and ping 8.8.8.8
- Configure DNS:
```
set service dns forwarding listen-address 172.16.50.2
set service dns forwarding allow-from 172.16.50.0/29
set service dns fowarding system
commit
save
```
(==)

- Restart web01 and ping google

### Configure LOG01

- Make sure LOG01 VM is on the DMZ network
- Add new user with:
```
adduser {username}
passwd {username}
passwd root (resets the root account password as well while we're doing this)
usermod -aG wheel {username}
```

- Use nmtui to set IP to ```172.16.50.5/29``` and Gateway+DNS to ```172.16.50.2```
- Set hostname to log01-{hostname} with the ```hostname {hostname}``` command
- Restart the VM, ```ifconfig``` to check ip, and ping google

### Configure HTTPD on WEB01

- Install httpd with ```sudo yum install httpd -y```
- Enable and start the HTTPD service with:
```
sudo systemctl enable httpd
sudo systemctl start httpd
```

- Allow the httpd service and ports through firewalld:
```
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-port=80/tcp --permanent
sudo firewall-cmd --add-port=443/tcp --permanent
sudo firewall-cmd --reload
(And if needed)
systemctl restart firewalld
systemctl enable firewalld
```

### Test httpd on WEB01 from RW01

- On the RW01 box, go to the network connection settings
- Double click the "Wireless Connection 1" selection
- Edit the addresses if necessary (if so, do below)
```
Address: 10.0.17.19 (This address is mine, add your own)
Netmask: 24
Gateway: 10.0.17.2
```

- Then add a static route with the values:
```
Address: 172.16.50.0
Netmask: 255.255.255.248
Gateway: 10.0.17.119
```

- Add that, make sure its all saved
- Reset the network through the ```nmtui``` command by turning the network on and off again (we've done this before)
- Browse to ```http://172.16.50.3``` in RW01's web browser of your choice

### Configure rsyslog service on LOG01

- Lets add port 514 on the udp and tcp protocols permanently to the firewall using these commands:
```
sudo firewall-cmd --add-port=514/tcp --permanent
sudo firewall-cmd --add-port=514/udp --permanent
sudo firewall-cmd --reload
```

- List all the firewall ports with this command to make sure it was added correctly:]
```
sudo firewall-cmd --list-all
```

- Navigate to the rsyslog conf file located at ```/etc/rsyslog.conf```
- Open it with the ```vi``` command or ```nano``` (if installed) and make sure the cfg with the UDP and TCP looks like this:
![image](https://user-images.githubusercontent.com/71234063/214754525-72147efc-0e82-4153-9963-ef3dc900367c.png)
- Restart rsyslog with the command ```sudo systemctl restart rsyslog``` and login with your password when prompted
- Make sure the ports are working with the command ```netstat -tupan | grep 514```

### Configuring the rsyslog client on WEB01

- Install rsyslog (we're on the WEB01 vm by the way) with ```sudo yum install rsyslog -y``` (the -y automatically says yes to the install)
- Make sure to enable rsyslog by typing ```systemctl enable rsyslog``` and login when prompted with an authenticated user
- Create a config file in by typing the command ```vi (or nano) /etc/rsyslog.d/sec350.conf```
- Add a line with this text ```user.notice@172.16.50.5```
- Restart the rsyslog process with ```sudo restart rsyslog``` and login when prompted
- Go back to LOG01, and on that, type this command ```tail -f /var/log/messages```
- Go back again to WEB01 and using these commands send a message:
```
sudo systemctl restart rsyslog (login when prompted)
logger -t test TESTFROMWEB01TOLOG01
```
- You should see on LOG01 a message come through.

### Creating a tunneled SSH session
- On RW01, ssh into WEB01 with ```ssh {username}@172.16.50.3``` and login. (Say yes to any certificates)
- Now that you're in that ssh session, ssh into LOG01 with the following command ```ssh {username}@172.16.50.5```

### All Good!





