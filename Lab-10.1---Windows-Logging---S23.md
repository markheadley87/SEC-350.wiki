# Lab 10.1 - Windows Logging - S23

### Joining WKS1 to the domain. 

- Setup Domain services through server manager on MGMT02
- Set WKS1's dns address to the ip address of MGMT02 through control panel
- Type these commands to allow the services to allow Domain Joins to the MGMT firewall

```
set firewall name LAN-to-MGMT rule 60 action accept
set firewall name LAN-to-MGMT rule 60 protocol tcp_udp
set firewall name LAN-to-MGMT rule 60 source address 172.16.150.100
set firewall name LAN-to-MGMT rule 60 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 60 destination port 389
set firewall name LAN-to-MGMT rule 61 action accept
set firewall name LAN-to-MGMT rule 61 protocol tcp_udp
set firewall name LAN-to-MGMT rule 61 source address 172.16.150.100
set firewall name LAN-to-MGMT rule 61 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 61 destination port 636
set firewall name LAN-to-MGMT rule 62 action accept
set firewall name LAN-to-MGMT rule 62 protocol tcp
set firewall name LAN-to-MGMT rule 62 source address 172.16.150.100
set firewall name LAN-to-MGMT rule 62 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 62 destination port 3268
set firewall name LAN-to-MGMT rule 63 action accept
set firewall name LAN-to-MGMT rule 63 protocol tcp
set firewall name LAN-to-MGMT rule 63 source address 172.16.150.100
set firewall name LAN-to-MGMT rule 63 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 63 destination port 3269
set firewall name LAN-to-MGMT rule 64 action accept
set firewall name LAN-to-MGMT rule 64 protocol udp
set firewall name LAN-to-MGMT rule 64 source address 172.16.150.100
set firewall name LAN-to-MGMT rule 64 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 64 destination port 53
```

- Now to setup the reverse

```
set firewall name MGMT-to-LAN rule 60 action accept
set firewall name MGMT-to-LAN rule 60 protocol tcp_udp
set firewall name MGMT-to-LAN rule 60 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 60 destination address 172.16.150.100
set firewall name MGMT-to-LAN rule 60 destination port 389
set firewall name MGMT-to-LAN rule 61 action accept
set firewall name MGMT-to-LAN rule 61 protocol tcp_udp
set firewall name MGMT-to-LAN rule 61 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 61 destination address 172.16.150.100
set firewall name MGMT-to-LAN rule 61 destination port 636
set firewall name MGMT-to-LAN rule 62 action accept
set firewall name MGMT-to-LAN rule 62 protocol tcp
set firewall name MGMT-to-LAN rule 62 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 62 destination address 172.16.150.100
set firewall name MGMT-to-LAN rule 62 destination port 3268
set firewall name MGMT-to-LAN rule 63 action accept
set firewall name MGMT-to-LAN rule 63 protocol tcp
set firewall name MGMT-to-LAN rule 63 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 63 destination address 172.16.150.100
set firewall name MGMT-to-LAN rule 63 destination port 3269
set firewall name MGMT-to-LAN rule 64 action accept
set firewall name MGMT-to-LAN rule 64 protocol udp
set firewall name MGMT-to-LAN rule 64 source address 172.16.200.11
set firewall name MGMT-to-LAN rule 64 destination address 172.16.150.100
set firewall name MGMT-to-LAN rule 64 destination port 53
```
