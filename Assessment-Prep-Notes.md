# Assessment Prep

### Architecture

- RW01 is gone, reuse that IP address for "traveler" (Windows Box)
- fw1 is gone, reuse WAN IP address for edge01 and configure DMZ and LAN interfaces
- Web01 is gone, replace with an NGinx server
- New ubuntu server that assigns DHCP within LAN, pick any IP address for that within the LAN subnet
- WKS01 should pick up a DHCP address

### Research Tasks

- DHCP
- Nginx Web Server (On any ubuntu system)
- How do you delete an agent from wazuh
- Passwordless login from windows 10 to linux (pUTTY or powershell)

### Snapshots

- Right-Click, dont grab memory, or power off and take snapshot so you can practice.

### Grading

- -0% done in class
- -10% within 24 hours
- -25% Before next class meeting
- -100% after next class meeting (Turn it in)

### Advice from Devin

- Prepare
- Assessment enviro deployed Thursday morning, do not touch VM's
- Academic Integrity
- You do not need to work serially through the assessment
- Save zone activation for last after everything else works
- Firewall must be linked to zones, do this correctly (Week 4 configurations)
- Restart services where you've touched a cfg
- Make sure VM's at outset are on correct segment (Lan,DMZ,MGMT,WAN)
- /var/log/messages
- Fw-mgmt had a rip relationship with fw1, reboot once fw1 is back up
- Chrome remote desktop is good for checking when things are working

### Assessment prep assignment

- Backup fw01 config commands
- NGinx web server, dhcp server
- ssh practice with WKS1