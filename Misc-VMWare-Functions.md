# Overview 
Miscellaneous VMWare Functions.

# Functions 
[Get-VMWareRAMDisk](#Get-VMWareRAMDisk)   
[Get-VMWareVMReconfiguration](#Get-VMWareVMReconfiguration)    
[Get-VMWareMotionHistory](#Get-VMWareMotionHistory)   

<br/><br/>
<a name="Get-VMWareRAMDisk"/>
### Get-VMWareRAMDisk   
***
&nbsp;&nbsp;&nbsp;&nbsp;**.Synopsis**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves information about the Ramdisk on a VMWARE ESXi host.

&nbsp;&nbsp;&nbsp;&nbsp;**.Description**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Use this function to gather information about the RAMdisks that are on a VMWare ESXi host.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This information is helpful for troubleshooting.

&nbsp;&nbsp;&nbsp;&nbsp;**.Parameter** _VMHost_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VMWare Host object.  Use Get-VMHost to obtain this information.

&nbsp;&nbsp;&nbsp;&nbsp;**.Example**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;List changes in the month of November for the following vm: Server01
Return all ramdisk info 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;for all vmware hosts.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get-VMHost | Get-VMWARERamDisk

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Misc-VMWare-Functions)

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

&nbsp;&nbsp;&nbsp;&nbsp;**.Link**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Modified script from this link

 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2009/12/18/events-part-3-auditing-vm-device-changes/

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Misc-VMWare-Functions)

<br/><br/>
<a name="Get-VMWareMotionHistory"/>
### Get-VMWareMotionHistory
***
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns the vMotion/svMotion history    
    
&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The function will return information on all  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the vMotions and svMotions that occurred over a specific  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;interval for a defined number of virtual machines 
    
&nbsp;&nbsp;&nbsp;&nbsp;**.NOTES**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I changed this script quite a bit.  Removed all of the formatting.  I felt it should return the same 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;type of object as the Get-VMWareEvent did.  I also changed the date parameters to again
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;match up with the Get-VMWareEvent.
          
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Entity_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The vSphere entity. This can be one more virtual machines,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;or it can be a vSphere container. If the parameter is a  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;container, the function will return the history for all the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;virtual machines in that container. 
 
&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Start_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The start date of the events to retrieve   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Defaults to one day ago. ( -1 )

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Finish_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The end date of the events to retrieve.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Defaults to current date/time. 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Recurse_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A switch indicating if the events for the children of  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the Entity will also be returned 
    
&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-MotionHistory -Entity $vm -Days 1`
    
&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;PS> Get-MotionHistory -Entity $cluster -Sort:$false
    
&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-Datacenter -Name $dcName | Get-MotionHistory`

&nbsp;&nbsp;&nbsp;&nbsp;**.LINK**
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2013/03/31/get-the-vmotionsvmotion-history/


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Misc-VMWare-Functions)