# Set Up Debugger
#### Authors: Armaan, Aditi
#### Date: 7/7/23

**In launch.json:**
- “type” : “java”
- “request” : “attach”
- “hostName”: “10.6.70.2”
- “port” : 9500
- “projectName” : <project name>

**In robot:**
- ssh admin@10.6.70.2
- touch /tmp/frcdebug
- /home/lvuser run vi remotdebugcommand
- In address, need =*: <port number>
