
# Mars Net Console Overview
`Revised : 15 May 2021`

## Overview
The Console mode provides a means to interact with the simulation. It provides a set of text based commands. Different simulation entities can be accessed via a connect command to drill down into specific details.
Commands have a short form and a long form. The short form is prefixed with a '/' character. For example '/d' and 'date' both execute the Date command.
The console would be used to connect to simulation units and monitor their properties.
Many commands take an optional argument.

## Hotkeys
There are some hotkeys provided to provide a better experience:

 - `<tab>` - This key completes partial commands and arguments. Repeatedly pressing this key will cycle through any matching options.
 - `<up>`- Replaces the current command with the previous one in the history. It can be pressed repeatedly.
 - `<down>` - Replaces the current command with the next one in the history. It can be pressed repeatedly but cannot go beyond the last command.

## Simulation Control Commands
To the Console prompt the following commands can be entered that control the Simulation.  Some are only available in Admin or Expert mode.
| Command	 | Short format | Description | Arguments | 
|--|--|--|--|
|connect|/c|Connects to a simulation unit. Takes the name of the Unit as an argument. Note the `<TAB>` key can be used on the argument to auto-complete available Units. This changes the context of the console provided extra Commands. These commands are described later.|Unit name|
|date|/d|Displays the date details of the Simulation|
|distance|/di|Calculates the display between 2 points on the surface. If used when connected to a Settlement then that is used as starting location. This is interactive command|
|events|/ev|Lists any historical events that have occurred|
|log|/lo|Can configure the logging levels. This is interactive and only available in Expert mode|
|mission plan|/mp|Can show the aggregated counts for Mission plan submitted over a number of days.|
|pause|/p|Pauses the simulation.|
|repeat|/rt|This allows a single command to be periodically repeated for a fixed period or until cancelled. The repeat can be cancelled by the `<ESC>` key. Note the command cannot be an interactive one that prompt for responses.|command and arguments|
|save|/sv|Save the simulation|
|speed|/sp|Change the simulation speed|
|stop|/st|Stop and terminate the simulation.|
|trace diag|/td|Toggle the trace diagnostics. This feature dumps the Task Probability cache to an external file whenever it is recalculated. It is only available in Expert mode.|

## Common Commands
To the Console prompt the following commands can be entered in all situations:
| Command	 | Short format | Description | Arguments | 
|--|--|--|--|
|expert|/xp|Changes to Expert mode that provides more advanced commands| |
|help|/?|Display help about available commands. The commands displayed are in the context of any connected Unit|command name|
|intro|/-|This redisplays the introduction displayed for the current command. For some commands this may give a dynamic context| |

## Shared Unit Commands
These commands can be used with different Unit types once a connection has been established with the `connect` command.
|Command|Short format|Description|Types|Arguments| 
|--|--|--|--|--|
|activities|/ac|Displays the recorded Tasks during a sol. Optional argument of the mission sol to display|Person & Robot|mission sol number
|airlocks|/ai|Displays the status of any Airlocks on the connected Unit|Vehicle & Settlement|
|attributes|/at|Show the personality attributes|Person & Robot|         
|bye|/#|Disconnects from a Unit|All||
|create malfunction|/mc|Create a malfunction in the Unit. This will prompt for the malfunction details. It is only available in Expert mode|Robot, Settlement & Vehicle|
|inventory|/i|Display the inventory of the Unit. This can be a long list so the partial name of any item can be specified as an argument|Person, Vehicle & Settlement|partial item name|
|location|/l|Current unit location; this may be internal or Mars Surface|All|
|malfunction|/ml|Displays the status of any active malfunctions of the Unit|Robot, Settlement & Vehicle|
|mission|/m|Displays the status of the assigned Mission|Person, Robot & Vehicle|
|skills|/sk|Display the various skills of the Unit|Person & Robot|
|task|/ta|Description of current Task and sub tasks|Person & Robot|

## Person Commands
These commands are available specifically when connected to a Person. The Common and Shared commands above are also available.

|Command|Short format|Description|Argument| 
|--|--|--|--|
|bed|/be|Designated bed for this Person|
|eva|/e|Time person has spend doing EVA by Mission Sol|
|friend|/fr|List of friends|
|health|/h|Person's physical health and medical details|
|job prospect|/jp|Propsects of the Person doing different Jobs|
|profile|/pf|Person's profile such as their physical and mental charactistics|
|role prospect|/rp|Prospect of this Person changing their role in the Settlement|
|shift|/sh|Shift pattern of the person|
|sleep|/sl|Person's sleep cycle|
|social|/so|Social standing of this Person in community|
|status|/ss|High level description of this Person. This is also the introduction message when connecting|
|study|/ss|Details of any Scientific Study this person is participating in|
|training|/t|Training records of the Person|
      
## Robot Commands
Connection to a Robot does not have any explicit Robot focused commands; it just uses the Common and Shared commands from above.

## Settlement Commands
These commands are available specifically when connected to a Settlement. The Command and Shared commands above are also available.
|Command|Short format|Description| 
|--|--|--|
|bed|/b|Bed counts in the whole Settlement|
|building|/bu|Displays the heat and power details of the Buildings|
|country|/cy|Country of origin for citizens|
|crop|/cr|All crops status at the Settlement| 
|dashboard|/d|High level status, also used as the introduction message|
|job demand|/jd|Displays the demand for the various Job in the Settlement|
|job prospect|/jp|Shows the prospect for the Citizens of the Settlement to take on a certain Job. The Job is specified as an argument; the auto-completion key can be used to search for valid Jobs|job name|
|job roster|/jr|Which Jobs are done by which citizens|
|level|/lv|Show and change the levels of EVA suit product
|meals|/me|List of cooked meals available|
|mission now|/mn|Status of any active missions of the Settlement|
|mission radius|/mr|Set and change the maximum radius distance for Missions|
|objective|/o|Change the objective target & level of the Settlement|
|people|/pe|Status of all People associated with the Settlement|
|processes|/pr|Status of all the resource processes in the Settlement|
|research|/re|Details to the benefits of current research|
|resource|/rs|Storage and consumption details of critical resources, i.e. oxygen, water & co2| 'oxygen', 'water' or 'co2' 
|robots|/rb|List of Robots associated with the Settlement|
|role|/rl|What citizens are acting which Roles|
|science|/sc|Summary of all Scientific Studies executed at the Settlement|
|social|/so|The social rating of the Settlement|
|study|/ss|Details of all Scientific Studies at the Settlement|
|task|/t|Current active  Tasks of all People & Robots|
|vehicles|/v|List of the Vehicles associated with the Settlement|
|weather|/w|Weather situation at the Settlement|

## Vehicle Commands
These commands are available specifically when connected to a Vehicle. The Common and Shared commands above are also available.
|Command|Short format|Description| 
|--|--|--|
|crew|/cr|Display the vehicle crew and their current Task|
|specs|/sp|Shows the specification of the connected Vehicle|
|status|/st|Shows the current status of the Vehicle including driver, speed, state & location|
 
## Examples
Example of use
```
MarsNet >  ​date
                Mission Sol : 16
                  Mars Date : 00-Adir-16
                  Mars Time : 433.512
                 Earth Date : 2028-09-02
                 Earth Time : 11:58:26 (UT)
                     Uptime : 02h 58m 24s

Last Pulse execution (msec) : 125
     Last sleep time (msec) : 97
                Pulse count : 18407

MarsNet >  ​/c Ray Bradbury
Connecting to Ray Bradbury .....
Hi, My name is Ray Bradbury and I am a Doctor based in Schiaparelli Point where I am the Resource Specialist
At the moment I am Teaching Assisting Researcher to Elias Andersen
Status is Peak in performance, Relaxed, Nominal, Famished, and Want a Sip.
Ray Bradbury >  ​task
 Task stack
 --------------------------------------------
Teaching Assisting Researcher to Elias Andersen (Teaching)

Ray Bradbury >  ​/c Schiaparelli Point
Connecting to Schiaparelli Point .....
Connected to Schiaparelli Point
                  Objective : Crop Farm
                   Location : (0.00° N, 0.00° W)
                 Population : 20

                  Area | Level
------------------------------
                Repair |     1
           Maintenance |     1
   EVA Suit Production |     1

Schiaparelli Point >  ​meals
 Lander Hab 1
 --------------------------------------------
No meals available
 Lander Hab 2
 --------------------------------------------
No meals available
 Lander Hab 3
 --------------------------------------------
No meals available
 Lounge 1
 --------------------------------------------
No meals available

Schiaparelli Point > 

```