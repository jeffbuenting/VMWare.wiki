# Overview 
Functions that deal with VMWare Alarms.

# Functions 
[Get-VMWareEvent](#Get-VMWareEvent)  
[Copy-VMWareAlarm](#Copy-VMWareAlarm)  
   

<br/><br/>
<a name="Get-VMWareEvent"/>
### Get-VMWareEvent  
***
**.SYNOPSIS**  
        Returns vSphere events    

    **.DESCRIPTION**   
        The function will return vSphere events. With
        the available parameters, the execution time can be
       improved, compered to the original Get-VIEvent cmdlet. 

    **.NOTES**  
        Author:  Luc Dekens   
        Update : Jeff Buenting

        I changed the made some changes to the script to add errro handling, default parameters and streamline some of the event filters.  I also changed the name to match my module.
        But most if not all credit to Luc Dekens.
        

    **.PARAMETER**_ Entity_  
       When specified the function returns events for the
       specific vSphere entity. By default events for all
       vSphere entities are returned. 

    **.PARAMETER** _EventType_
       This parameter limits the returned events to those
       specified on this parameter. 

    **.PARAMETER** _Start_
       The start date of the events to retrieve 
       Defaults to one day ago. ( -1 )

    **.PARAMETER** _Finish_
       The end date of the events to retrieve.
       Defaults to current date/time. 

    **.PARAMETER** _Recurse_
       A switch indicating if the events for the children of
       the Entity will also be returned 

    **.PARAMETER** _User_
       The list of usernames for which events will be returned 

    **.PARAMETER** _System_
       A switch that allows the selection of all system events. 

    **.PARAMETER** _ScheduledTask_
       The name of a scheduled task for which the events
       will be returned 

    **.PARAMETER** _FullMessage_  
       A switch indicating if the full message shall be compiled.
       This switch can improve the execution speed if the full
       message is not needed.   

    **.PARAMETER** _EventMax_  
        Max number of events to recieve.

    **.EXAMPLE**  
       `PS> Get-VMWareEventPlus -Entity $vm`

    **.EXAMPLE**  
       `PS> Get-VMWareEventPlus -Entity $cluster -Recurse:$true`

    **.LINK**  
        http://www.lucd.info/2013/03/31/get-the-vmotionsvmotion-history/

[Back to Top](https://github.com/jeffbuenting/VMWare/wiki/Alarm-Functions)