# Overview 
Functions that deal with VMWare Alarms.

# Functions 
[Get-VMWareAlarm](#Get-VMWareAlarm)  
[Copy-VMWareAlarm](#Copy-VMWareAlarm)  
   

<br/><br/>
<a name="Get-VMWareAlarm"/>
### Get-VMWareAlarm   
***
  
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves alarms assigned to VMWare objects.

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;VMWare objects like datastores, clusters, VMs can all have alarms associated with them.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Get-VMWareAlarm will retrieve the alarm with the specified object.

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _VMWareObject_   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Vmware object that can have alarms assign.  Specify this to return the alarms assigned. 

&nbsp;&nbsp;&nbsp;&nbsp;Valid are objects of type Datastore, Folder,Datacenter

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Name_   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Name of the alarm to retrieve.

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _ID_   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alarm ID

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieve the datacenter alarm with ID alarm-301

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Get-VMWareAlarm -Level Datacenters -ID 'alarm-301'`

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieve all from the Datacenters Parent (root)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Get-vmwareAlarm -vmwareobject (get-folder datacenters)`  

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)
<br/><br/>
### Copy-VMWareAlarm       
***

&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Copy an Alarm to a different VMWare Object.

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION** 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To make custom changes to an alarm for a specific object, the alarm needs to 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;be created on that object.  This function will copy the alarm, meaning it doesn't have to be 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;manually created.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Once copied, the alarm can then be customized.

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Alarm_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Alarm object to be copied

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _To_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Destination where the alarm should be copied

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Copies the Alarm-301 to all Datastore objects

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Get-VMWareAlarm -Level Datacenters -ID 'alarm-301' | Copy-VMWareAlarm -To (Get-Datastore) 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-Verbose`

&nbsp;&nbsp;&nbsp;&nbsp;**.Links**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2010/02/20/alarms-moving-them-around/#more-1799

&nbsp;&nbsp;&nbsp;&nbsp;**.NOTES**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I modified LUCD's function.  Credit goes to him for the original. (See Link)  


[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)