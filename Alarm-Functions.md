Functions that deal with VMWare Alarms.

### Get-VMWareAlarm 

    **.SYNOPSIS**
        Retrieves alarms assigned to VMWare objects.

    **.DESCRIPTION**
        VMWare objects like datastores, clusters, VMs can all have alarms associated with them.  Get-VMWareAlarm will retrieve the alarm with the specified object.

    **.PARAMETER** _VMWareObject_
        Vmware object that can have alarms assign.  Specify this to return the alarms assigned. 

        valid are objects of type Datastore, Folder,Datacenter

    **.PARAMETER** _Name_
        Name of the alarm to retrieve.

    **.PARAMETER** _ID_
        Alarm ID

    **.EXAMPLE**
        Retrieve the datacenter alarm with ID alarm-301

        `Get-VMWareAlarm -Level Datacenters -ID 'alarm-301'`

    **.EXAMPLE**
        Retrieve all from the Datacenters Parent (root)

        `Get-vmwarealarm -vmwareobject (get-folder datacenters)`