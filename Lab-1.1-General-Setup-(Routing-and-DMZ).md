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













