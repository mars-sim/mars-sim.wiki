# Missions
`Revised : 15 Dec 2019`

Missions are outdoor expeditions undertaken by settlers. 

Normally, the settlement prioritizes what missions to conduct at a given time based on its needs. 

While Missions are generated automatically by mars-sim, user may also create any particular missions manually via the `Mission Tool`.

Also, all ongoing missions are tabulated at the Mission tab in the `Monitor Tool`.

The 12 types of Missions are as follows : 

| Type of Missions |
| --- |
| Areology Study Field Mission |
| Biology Study Field Mission |
| Building Construction Mission |
| Building Salvage Mission |
| Collect Ice |
| Collect Regolith |
| Emergency Supply Mission |
| Exploration |
| Mining |
| Rescue Salvage Vehicle |
| Trade |
| Travel To Settlement |

See the on-going project #12 in https://github.com/mars-sim/mars-sim/projects with regard to modeling the `Mission Planning` aspect of the simulation.

A typical mission comprises a few stages as follows : 

| Stages |
| --- |
| Organizing |
| Approving the Mission Plan |
| Embarking |
| Travelling to Next Nav Point |
| (Various Stages depending on the Mission) |
| Disembarking |
 
At the beginning, if the starting member cannot find mission capable personnel or adequate resources, he/she may fail to successfully organize the excursion. 

Also, during the Approval stage, a senior leader such as a commander, sub-commander, or a chief will review the mission plan and provide a composite score that is made up of the following 10 areas : 

(1)          Rating : mission lead's cumulative job rating
(2)    Relationship : mission lead's relationship score with the reviewer
(3)  Qualifications : mission lead's mission qualification
(4)       Objective : does this mission fit into the settlement's overall objective
(5)       Emergency : is this a rescue or resupply mission ?
(6)           Sites : how accessible or how good are the collection rates are the sites to be visited
(7)        Distance : how many km is the proposed distance travelled
(8)      Leadership : how good is the mission lead's ability to lead			 
(9)   Reviewer Role : the weight of the role of the reviewer. (e.g. The commander as the reviewer has the highest weight)
(10)           Luck : add a little bit of randomness

The Mission Plan must be reviewed and scored 5 times separately (hopefully by up to 5 different senior leaders). If the total score passes a certain threshold, the Mission is approved.
