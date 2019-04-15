# Overview 
Functions that deal with VMWare Alarms.

# Functions 
[Get-VMWareEvent](#Get-VMWareEvent)  
[Copy-VMWareAlarm](#Copy-VMWareAlarm)  
   

<br/><br/>
<a name="Get-VMWareEvent"/>
### Get-VMWareEvent  
***
&nbsp;&nbsp;&nbsp;&nbsp;**.SYNOPSIS**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns vSphere events    

&nbsp;&nbsp;&nbsp;&nbsp;**.DESCRIPTION**   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The function will return vSphere events. With  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the available parameters, the execution time can be  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;improved, compered to the original Get-VIEvent cmdlet. 

&nbsp;&nbsp;&nbsp;&nbsp;**.NOTES**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I changed the made some changes to the script to add errro handling, default parameters and 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;streamline some of the event filters.  I also changed the name to match my module.
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;But most if not all credit to Luc Dekens.
        

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER**_ Entity_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;When specified the function returns events for the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;specific vSphere entity. By default events for all  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;vSphere entities are returned. 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _EventType_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This parameter limits the returned events to those  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;specified on this parameter. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Start_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The start date of the events to retrieve   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Defaults to one day ago. ( -1 )

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Finish_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The end date of the events to retrieve.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Defaults to current date/time. 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _Recurse_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A switch indicating if the events for the children of  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the Entity will also be returned 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _User_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The list of usernames for which events will be returned 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _System_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A switch that allows the selection of all system events. 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _ScheduledTask_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The name of a scheduled task for which the events  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;will be returned 

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _FullMessage_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A switch indicating if the full message shall be compiled.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This switch can improve the execution speed if the full   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;message is not needed.   

&nbsp;&nbsp;&nbsp;&nbsp;**.PARAMETER** _EventMax_  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Max number of events to recieve.

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-VMWareEventPlus -Entity $vm`

&nbsp;&nbsp;&nbsp;&nbsp;**.EXAMPLE**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`PS> Get-VMWareEventPlus -Entity $cluster -Recurse:$true`

&nbsp;&nbsp;&nbsp;&nbsp;**.LINK**  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://www.lucd.info/2013/03/31/get-the-vmotionsvmotion-history/

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)