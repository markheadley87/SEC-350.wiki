# Lab 2.1 - Standardizing on Timezone

### Standardizing time on RW01

- Navigate to ```/etc/rsyslog.conf```
- Comment out the line ```$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat```
- Restart the ryslog service with ```systemctl restart rsyslog``` (may have to login)
- Create a logger event with the command ```logger -t test whattimeisit```
- Find the logger event with ```sudo cat /var/log/syslog | grep whattimeisit```
(You can do steps 4 and 5 before commenting it out to see the initial format, with it commented out it should show more information)

### Apply the changes to WEB01 and LOG01

- Apply the same changes to WEB01 and LOG01 by commenting out this line: 

```module(load="builtin:omfile" Template="RSYSLOG_TraditionalFileFormat```

- Apply steps 3 - 5 (The directory on these servers for the log is at ```/var/log/messages```` instead)
 
