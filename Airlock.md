## Airlock
`Revised : 24 Feb 2021`

### A. Introduction

This page discuss how we model the initial stage and the end stage of an Extra Vehicular Activity (EVA) operation within an airlock.

Operationally speaking, there is essentially two major parts that we have to tackle with, namely, the **ingress** and the **egress**.

### B. Airlock Chambers

There is a total of 4 chambers in an EVA Airlock building.

Each chamber can be utilized by a person. Up to a total of 4 persons can be using the airlock simultaneously.

Currently, each of these 4 chambers may be operating at a state different from any other chamber's state :

There are 4 possible states here
| # | State | 
| --- | ---| 
|1.| De-pressurized |
|2.| De-pressurizing |
|3.| Pressurizing |
|4.| Pressurized |

### C. EVA Egress

Owning to the difference in the atmosphere between the inside of the settlement and the outside world on Mars, a person must be thoroughly prepared in order to step out onto Mars surface.

When decided to carry out an EVA, the person must go through the following well-defined phases inside an available airlock before he/she may walk on Mars : 

| # | Task Phase | 
| --- | ---| 
| 1 | Request egress for an EVA| 
| 2 | Pressurize the Chamber | 
| 3 | Enter the airlock | 
| 4 | Walk to the Chamber | 
| 5 | Don the EVA Suit | 
| 6 | Pre-breathe the Suit's Air | 
| 7 | Depressurize the Chamber | 
| 8 | Leave the airlock | 

These steps were undertaken by a settler when performing the [ExitAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/ExitAirlock.java) sub task. 

> Note that [r5356](https://github.com/mars-sim/mars-sim/commit/13244965a3237e798ccb78e8021ad677415172c0) replaced the old 5 task phases with the above new task phases. 

### D. EVA Ingress

Similarly, when done for an EVA, the person must go through the following well-defined phases inside an available airlock in order to be released back into the settlement environment :  

| # | Task Phase | 
| --- | ---| 
| 1 | Request Ingress from EVA | 
| 2 | Depressurize the Chamber | 
| 3 | Enter the airlock | 
| 4 | Walk to a Chamber | 
| 5 | Pressurize the Chamber | 
| 6 | Doff the EVA suit | 
| 7 | Clean up | 
| 8 | Leave the Airlock | 

These steps were undertaken by a settler when performing the [EnterAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/EnterAirlock.java) sub task. 

> Note that [r5352](https://github.com/mars-sim/mars-sim/commit/2fb626c649b319865f1f8f757d4abb736126dd00) replaced the old 5 task phases with the above new task phases. 

[r5375](https://github.com/mars-sim/mars-sim/commit/fd01d1b0dcad38fbda91c31c9b115bcb5ea43a5c) automated the locking / unlocking of inner / outer door and reduced the number of phases in both ingress and egress.

### E. Zones 

Whether it's ingress or egress, there's always a total of 5 zones that a person has to step through.

| # | Zone | 
| --- | ---| 
| 0 | Outside Interior Door | 
| 1 | Inside Interior Door | 
| 2 | In a Chamber | 
| 3 | Inside Exterior Door | 
| 4 | Outside Exterior Door | 

For egress, 
A person first arrives at zone 0, awaiting the interior door to open. 
At zone 1, a person waits to enter into one of the 4 chambers. 
At zone 2, a person dons an EVA suit and fills up with resources.
At zone 3, a person waits for the Exterior Door to open.
At zone 4, a person is officially on the surface of Mars. 

For Ingress, 
A person first arrives at zone 4, awaiting the exterior door to open. 
At zone 3, a person waits to enter into one of the 4 chambers. 
At zone 2, a person doff an EVA suit and empty its resources.
At zone 1, a person waits for the Interior Door to open.
At zone 0, a person leaves the airlock portion of the building and is officially inside a settlement.


Q : Operationally speaking, when should a chamber be re-pressurized ?

A : It's not needed until someone who is at phase 5 "Pressurize the Chamber" of an EVA ingress. It will cause the chamber pressure to be equalized to the settlement's air pressure so that he/she may walk out of the airlock building onto the settlement interior. 

