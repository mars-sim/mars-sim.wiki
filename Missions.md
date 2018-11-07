# Missions
`Revised : 6 Nov 2018`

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

Also, during the Approval stage, a senior leader such as a commander, sub-commander, or a chief will review the mission plan and provide a composite score that is made up of the following areas : 
1. Requester's cumulative job rating
2. Requester's relationship score with the reviewer
3. Requester's Mission Qualification Score
4. A small random number (between +10 and -10)

The Mission Plan must be reviewed and scored 5 times separately (hopefully by up to 5 different senior leaders). If the total score passes a certain threshold, the Mission is approved.
