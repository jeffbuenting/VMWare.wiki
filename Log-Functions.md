# Overview 
Functions that deal with VMWare Logs.

# Functions 
[Get-VMWareHostLogList](#Get-VMWareHostLogList)  
[Get-VMWareHostLog](#Get-VMWareHostLog)   
[Get-VMWareVMLog](#Get-VMWareVMLog)  
[Test-VMWareHostConnection](#Test-VMWareHostConnection)  
   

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


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Log-Functions)

<br/><br/>
<a name="Get-VMWareHostLog"/>
### Get-VMWareHostLog  
***
  
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the log file data from an ESX server.

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This function is used to obtain the data entries in a VMWare ESX host server log file. 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _SSHSession_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SSHSession object created with POSH SSH New-SSHSession

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _LogName_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of the log to retrieve.

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieve the FDM.Log data from $Server.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`$SSH = New-SSHSession -ComputerName $Server -Credential $RootCred -AcceptKey`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`-KeepAliveInterval 5`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`$Log = Get-VMWareHostLog -SSHSession $SSH -LogName FDM.Log`

&nbsp;&nbsp;&nbsp;&nbsp;**.Notes**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Requires POSH SSH


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Log-Functions)

<br/><br/>
<a name="Get-VMWareVMLog"/>
### Get-VMWareVMLog
***

&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieve the virtual machine logs
    
&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The function retrieves the logs from one or more virtual machines and stores them in a 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;local folder

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _VM_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The virtual machine(s) for which you want to retrieve the logs.

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Path_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The folderpath where the virtual machines logs will be stored. The function creates a folder with 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the name of the virtual machine in the specified path.

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-VMLog -VM $vm -Path "C:\VMLogs"`
    
&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-VM | Get-VMLog -Path "C:\VMLogs"`
    
&nbsp;&nbsp;&nbsp;&nbsp;**.LINKS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2011/02/27/virtual-machine-logging/


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Log-Functions)

<br/><br/>
<a name="Test-VMWareHostConnection"/>
### Test-VMWareHostConnection
***

&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VMKping or ping via ESXCLI
    
&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I got tired of doing this manually so I created this function to  build and do it for me. It will ping 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;using either ESXCLI or VMKPing via SSH.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _VMHost_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IP of the host to ping from.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _IPAddress_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;IP of the destination that is being pinged.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _SSH_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;SSH Session object for the VMHost.  Obtained with using New-SSHSession from Posh-SSH.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _VMKernelPort_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VMKernel Interface the ping will be sent out.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Count_
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Number of pings.
    
&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ping by SSH into Host.  
        
        $RootCred = get-credential
        $SSH = New-SSHSession -ComputerName $Server -Credential $RootCred -AcceptKey -KeepAliveInterval 5
        $Result = Test-vmwarehostconnection -SSH $SSH -IPAddress 192.168.1.85 -VMKernelPort vmk3 -Verbose
        $Result.output
        Remove-SSHSession $SSH
    
&nbsp;&nbsp;&nbsp;&nbsp;**.NOTES**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Requires the POSH SSH Module

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Log-Functions)