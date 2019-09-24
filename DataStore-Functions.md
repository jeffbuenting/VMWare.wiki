# Overview 
Functions that deal with VMWare Datastores.

# Functions 
[Get-VMWareOrphanedFile](#Get-VMWareOrphanedFile)   
[Get-VMWareDataStoreSIOC](#Get-VMWareDataStoreSIOC)   
[Get-VMWareDataStoreSIOC](#Get-VMWareDataStoreSIOC)   

<br/><br/>
<a name="Get-VMWareOrphanedFile"/>
### Get-Get-VMWareOrphanedFile   
***
  
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;Find orphaned files on a datastore

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This function will scan the complete content of a datastore.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;It will then verify all registered VMs and Templates on that  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;datastore, and compare those files with the datastore list.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Files that are not present in a VM or Template are considered  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;orphaned

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Datastore_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The datastore that needs to be scanned

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-VMWareOrphanedFiles -Datastore DS1`

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-Datastore -Name DS* | Get-VMWareOrphanedFiles`

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Count files by datastore and used space.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`Get-DataStore | Get-VMWareOrphanedFiles | group-object -Property datastore | foreach-object { New-object PSObject -Property @{ datastore=$_.name;Count=$_.count;Total=($_.group | measure-object -Property size -sum).sum/1TB} }`

&nbsp;&nbsp;&nbsp;&nbsp;**.Link**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2016/09/13/orphaned-files-revisited/

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)

<br/><br/>
<a name="Get-VMWareDataStoreSIOC"/>
### Get-VMWareDataStoreSIOC   
***
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;Returns on object with SIOC information from a VMWare Datastore.   

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)   

<br/><br/>
<a name="Set-VMWareDataStoreSIOC"/>
### Set-VMWareDataStoreSIOC   
***
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;Makes changes to a datastores SIOC configuration  

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)