# Overview 
Miscellaneous VMWare Functions.

# Functions 
[Get-VMWareVMReconfiguration](#Get-VMWareVMReconfiguration)    
   

<br/><br/>
<a name="Get-VMWareVMReconfiguration"/>
### Get-VMWareVMReconfiguration  
***
&nbsp;&nbsp;&nbsp;&nbsp;**.Synopsis**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List VM Reconfigurations

&nbsp;&nbsp;&nbsp;&nbsp;**.Description**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;audit changes made to a virtual machine

&nbsp;&nbsp;&nbsp;&nbsp;**.Parameter** _VM_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VM object or name.  can accept all events but will only process the VMReconfiguredEvents.

&nbsp;&nbsp;&nbsp;&nbsp;**.Example**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List changes in the month of November for the following vm: Server01

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`(Get-VIEvent -Entity Server01) | Get-VMWareVMReconfiguration`

&nbsp;&nbsp;&nbsp;&nbsp;.Link  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Modified script from this link

 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2009/12/18/events-part-3-auditing-vm-device-changes/

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Misc-VMWare-Functions)