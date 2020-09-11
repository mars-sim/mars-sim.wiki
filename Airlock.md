## Airlock
`Revised : 11 Sep 2020`

### A. Introduction

This page discuss how we model the initial stage and the end stage of an Extra Vehicular Activity (EVA) operation within an airlock.

Operationally speaking, there is essentially two major parts that we have to tackle with, namely, the **ingress** and the **egress**.

### B. EVA Egress

Owning to the difference in the atmosphere between the inside of the settlement and the outside world on Mars, a person must be thoroughly prepared in order to step out onto Mars surface.

When decided to carry out an EVA, the person must go through the following 12 well-defined steps inside an available airlock before he/she may walk on Mars : 

| # | Task Phase | 
| --- | ---| 
| 1 | Request egress for an EVA| 
| 2 | Lock the Outer Door | 
| 3 | Pressurize the Chamber | 
| 4 | Unlock the Inner Door | 
| 5 | Enter the airlock | 
| 6 | Walk to the Chamber | 
| 7 | Don the EVA Suit | 
| 8 | Pre-breathe the Suit's Air | 
| 9 | Lock the Inner Door | 
| 10 | Depressurize the Chamber | 
| 11 | Unlock the Outer Door | 
| 12 | Leave the airlock | 

These steps were undertaken by a settler when performing the [ExitAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/ExitAirlock.java) sub task. 

> Note that [r5356](https://github.com/mars-sim/mars-sim/commit/13244965a3237e798ccb78e8021ad677415172c0) replaced the old 5 task phases with the above new 12 task phases. 

### C. EVA Ingress

Similarly, when done for an EVA, the person must go through the following 12 well-defined steps inside an available airlock in order to be released back into the settlement environment :  

| # | Task Phase | 
| --- | ---| 
| 1 | Request Ingress from EVA | 
| 2 | Lock the Inner Door | 
| 3 | Depressurize the Chamber | 
| 4 | Unlock the Outer Door | 
| 5 | Enter the airlock | 
| 6 | Lock the Outer Door | 
| 7 | Walk to a Chamber | 
| 8 | Pressurize the Chamber | 
| 9 | Unlock the Inner Door | 
| 10 | Doff the EVA suit | 
| 11 | Clean up | 
| 12 | Leave the Airlock | 

These steps were undertaken by a settler when performing the [EnterAirlock](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/person/ai/task/EnterAirlock.java) sub task. 

> Note that [r5352](https://github.com/mars-sim/mars-sim/commit/2fb626c649b319865f1f8f757d4abb736126dd00) replaced the old 5 task phases with the above new 12 task phases. 
