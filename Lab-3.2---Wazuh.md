# Lab 3.2 - Wazuh

### Setting up the Wazuh server

- Log onto MGMT01 and ssh into the wazuh server.
- Run this command on the Wazuh server to download and install the Wazuh software: 
```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

- Don't be an idiot like me, save your password somewhere. I'm just gonna save it here cause oh well.
```
Password for my web login: Q7CzxT?sFATCy2Idpta57fE89.Z1S?hT
```
- Check to be sure its running by opening a web browser on MGMT01 and going to the Wazuh server's ip

### Creating an agent for the Wazuh logging

- Go the "Deploy new agent" option under the agents tab
- Follow these steps to option the install: 
- 1. Redhat/CentoS
- 2. CentOS 6 or higher (Note, it will work on rocky 8)
- 3. x86_64
- 4. 172.16.200.10
- 5. linux
- 6. Run this command on your web01 server 
```
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.10-1.x86_64.rpm
```
- 7. Start the Wazuh agent on web01 with these commands:
```
systemctl daemon-reload
systemctl enable wazuh-agent
systemctl start wazuh-agent
```
- Check to make sure the agent has been added to the Wazuh
- Fail to ssh into web01 with incorrect passwords several times
- On the Wazuh webapp, go to the check the security events at: Modules > web01 > Security Events > Events Tab



