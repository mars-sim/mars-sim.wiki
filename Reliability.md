# Reliability

`Revised : 25 Oct 2019`

Beginning r4133, we have implemented new reliability modeling to supplement with how the maintenance and malfunctions are being handled in the simulation. 

3 Basic Components of Reliability : 

| Metrics | Unit |
| --- | --- |
| Mean Time Between Failure (MTBF) | (Earth) hours |
| Failure Rate | % | 
| Reliability | % |

By definition, *MTBF*, an industry standard that gives the average time between failures for a component or a *Part*. 

Incidentally, *MTBF* for a given part/component is also the inverse of the `Failure Rate`. 

At the beginning, each part is given a *Reliability* of 99.999% and a standard *Failure Rate* of 3%. 

For simplicity sake, in each [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions), we also derive a **composite** metric called the `Probability of Failure` from the 3 metrics above. 

https://github.com/mars-sim/mars-sim/blob/46a8e7ebd9a0a64d4c07665829ffe9ab1351960e/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionManager.java#L482-L575

When an incident/malfunction occurs over a *Part*, these 3 metrics will be recomputed and updated dynamically.  

The probability of failure of that malfunction as a result will be updated as well. 

The [MalfunctionManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionManager.java) class is responsible for doing the update whenever a malfunction occurs. 

> Note: regardless, new reliability data is re-computed daily.

https://github.com/mars-sim/mars-sim/blob/46a8e7ebd9a0a64d4c07665829ffe9ab1351960e/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionFactory.java#L34-L71

The [MalfunctionFactory](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionFactory.java) class is responsible for storing the reliability, failure rate and MTBF of each Part.
