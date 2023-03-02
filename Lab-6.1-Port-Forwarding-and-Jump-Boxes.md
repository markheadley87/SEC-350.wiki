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
- Go onto MGMT01 and run the command above on the desktop (to easily scp it over)
- Once the Wazuh client is on your desktop, scp the file over to jumpbox using the following command: 
```
scp wazuh-agent-4.3.10.deb champuser@172.16.50.4:/home/champuser
```
- Then ssh into the jumpbox
- Once in the jumpbox, find where the wazuh install is (Mine was in the ~ directory on champuser) and run this command: 
```
dpkg -i wazuh-agent-4.3.10.deb && WAZUH_MANAGER='172.16.200.10'
```
- Once this command has run, and it has successfully installed wazuh onto the box, you need to make additional changes
- Head over to the directory: ```nano /var/ossec/etc/ossec.conf``` and edit the ```MANAGER_IP``` under the ```<server>``` tab
- Save and write out that.
- Run the wazuh client on jumpbox through systemctl with these commands:
```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
- Once you've run those, make sure the client is running with ```systemctl status wazuh-agent```
- If it's running successfully. Head back to MGMT01 and login to the wazuh website.
- Once logged in, change the group of jumpbox from ```default``` to ```linux``` 