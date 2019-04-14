# Overview 
Functions that deal with VMWare Alarms.

# Functions

### Get-VMWareAlarm   
   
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

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Get-vmwarealarm -vmwareobject (get-folder datacenters)`
       