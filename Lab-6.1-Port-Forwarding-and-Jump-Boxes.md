# Lab 6.1 Port Forwarding and Jump Boxes

### WIP

### Adding Jumpbox to Wazuh

# Download the WAZUH client onto MGMT01

- We're gonna download the wazuh client onto MGMT01 so then we can SCP it onto the jumpbox. To do this, deploy a new Wazuh agent with the parameters of: 
```
1. Deb/Ubuntu
2. x86_64
3. 172.16.200.10
4. linux
5. curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb && sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh-agent-4.3.10.deb
```