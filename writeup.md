# Wazuh Home-Lab SOC
- With this lab I want to simulate SOC operations
- I will create it in Virtual Box

## Overview
- I have set up a windows 10 and ubuntu server virtual machine which I will be monitoring
- I am also using a [Wazuh image file](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)

---

### Machines Specifications
**Windows 10 Machine**
- OS: Windows 10 Pro
- 8 GB Ram 
- 50 GB Storage
- 2 CPU Cores
- IP Address: 192.168.56.105


**Wazuh Server**
- 8 GB Ram
- 50 GB Storage
- 2 CPU Cores
- IP Address: 192.168.0.125


**Ubuntu Server**    
- 4 GB Ram 
- 25 GB Storage
- 2 CPU Cores
- IP Address: 192.168.56.106


---

# Wazuh Set Up 
- Everything set up automatically from the set up 
- I just needed to grab the admin password from the config file using 
`sudo grep '^WAZUH_INDEXER_ADMIN_PASSWORD=' /etc/wazuh-indexer/export/credentials.env | cut -d= -f2-` 
- It is running on `192.168.0.125/app/login?`

## Log In
- Log In Page: 192.168.0.125/app/login?
- username: admin
- password: W_DZI65yvWK3Gz=X_idJaAd_xkQBC~mI

# Ubuntu Set Up 
## Enable SSH
- This is to enable me to copy and paste commands 
```json
sudo apt update  
sudo apt install openssh-server -y 
sudo systemctl enable --now ssh 
```

- Test the connection with 
`sudo systemctl status ssh`

## Install Wazuih Agent
- Token `eyJ2ZXIiOjEsImFkciI6IjE5Mi4xNjguMC4xMjUiLCJwaW4iOiJ3THZ5X3RrMll5REh5SlBJX2hCMXFER0dKU0s2dHlIaEFyQkR0UW5IRmg0Iiwia2V5IjoieUJtTERCNHhldXZGd0ctSE9yMGpqZXpmYlp5VmdQTTdBallSUUsyOEpacyJ9`

- Followed and pasted the commands from the azuh installation guide


# Windows Set Up 
- Generated a token `eyJ2ZXIiOjEsImFkciI6IjE5Mi4xNjguMC4xMjUiLCJwaW4iOiJ3THZ5X3RrMll5REh5SlBJX2hCMXFER0dKU0s2dHlIaEFyQkR0UW5IRmg0Iiwia2V5IjoibWxRcU1SNG5VMVduZk01eklfcmlpQ2NHTnZ0cGpiRGFqQWlrQ3VPTGJMMCJ9`
- Followed and pasted the commands from the azuh installation guide
- Making the Wazuh Agent run on boot
```
Set-Service -Name WazuhSvc -StartupType Automatic
Start-Service -Name WazuhSvc
```
- To test 
`Get-Service -Name WazuhSvc | Select-Object Name, Status, StartType`

## Install Sysmon 
- Download and extract sysmon 
```
New-Item -ItemType Directory -Path "C:\Tools\Sysmon" -Force | Out-Null
Invoke-WebRequest -Uri "https://download.sysinternals.com/files/Sysmon.zip" -OutFile "C:\Tools\Sysmon\Sysmon.zip"
Expand-Archive -Path "C:\Tools\Sysmon\Sysmon.zip" -DestinationPath "C:\Tools\Sysmon" -Force
```
- Verify the download and extraction using `Get-ChildItem C:\Tools\Sysmon`
- Download a configuration file 
`Invoke-WebRequest -Uri "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml" -OutFile "C:\Tools\Sysmon\sysmonconfig.xml"`
- Install and Start Sysmon 
`C:\Tools\Sysmon\Sysmon64.exe -accepteula -i C:\Tools\Sysmon\sysmonconfig.xml`
- Verify the Sysmon is running and collecting logs
```
Get-Service Sysmon64
Get-WinEvent -FilterHashtable @{LogName='Microsoft-Windows-Sysmon/Operational'} -MaxEvents 3
```
### Forwarding logs to Wazuh 
- In the windows machine open `C:\Program Files (x86)\ossec-agent\ossec.conf` file
- Add the following block of text 
```
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
- Restart the agent using `Restart-Service WazuhSvc`


---
# Overview 
![An image of both the Windows and Ubuntu Agents deployed]([Images\Onboarded-Sytems.png](https://github.com/CurtisOkello/Home-Lab-SOC/blob/main/Images/Onboarded-Sytems.png))
- I have succesfully created a SOC Lab 







# Troubleshooting 
## Windows
### Not being pingable on different network adapters 
- I changed from host-only to bridged and I wasn't able to ping it 
- I then pasted the following command to allow ICMP packets through the firewall `Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In`

## Ubuntu

## Wazuh 
