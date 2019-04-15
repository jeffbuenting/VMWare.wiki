# Overview 
Functions that deal with VMWare Logs.

# Functions 
[Get-VMWareHostLogList](#Get-VMWareHostLogList)  
[Copy-VMWareAlarm](#Copy-VMWareAlarm)  
   

<br/><br/>
<a name="Get-VMWareHostLogList"/>
### Get-VMWareHostLogList  
***
  
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves a list of existing log files on an ESX host.

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This function is used to obtain a list of log files located in the default location of a VMWare 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ESX server (/var/log/)

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _SSHSession_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SSHSession object created with POSH SSH New-SSHSession

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List all logs on server $Server.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`$SSH = New-SSHSession -ComputerName $Server -Credential $RootCred -AcceptKey`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`-KeepAliveInterval 5 `  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`$LogNames = Get-VMWareHostLogList -SSHSession $SSH`

&nbsp;&nbsp;&nbsp;&nbsp;**.Notes**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Requires POSH SSH


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)