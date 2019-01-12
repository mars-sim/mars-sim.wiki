# Reliability

`Revised : 11 Jan 2019`

Beginning r4133, we have implemented new reliability modeling to supplement with how the maintenance and malfunctions are being handled in the simulation. 

There are new 3 metrics introduced : 
- `Mean Time Between Failure (MTBF)`
- `Failure Rate`
- `Reliability`

By definition, `MTBF` for a given part/component is the inverse of the `Failure Rate`. `MTBF` gives the average time between failures of that component. 

At the beginning, each part may have a `Reliability` as high as 99.999% and a standard 3% `Failure Rate`. 

Al these metrics are being tracked in real-time, meaning that these 3 new metrics for the parts involved are computed and updated dynamically whenever an incident/malfunction occurs. Also, the probability of failure of that malfunction will be updated as well. Regardless, new reliability data is re-computed daily

For simplicity sake, in each [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions), we derive a *composite* metric, namely, the `Probability of Failure` from the 3 metrics above. 

The [MalfunctionFactory](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionFactory.java) class is responsible for storing the reliability, failure rate and MTBF of each Part.

Meanwhile the [MalfunctionManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/malfunction/MalfunctionManager.java) class is the one doing the update whenever a malfunction occurs. 