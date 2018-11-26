# Reliability

`Revised : 25 Nov 2018`

Beginning r4133, we implemented new reliability modeling to coexist with the existing maintenance management as well as how malfunctions are handled in the simulation. 

There are 3 metrics introduced : 
- `Mean Time Between Failure (MTBF)`
- `Failure Rate`
- `Reliability`

For a given [malfunction](https://github.com/mars-sim/mars-sim/wiki/Malfunctions), there is one composite metric primarily :
- `Probability of Failure`

By definition, `MTBF` for a given part/component is the inverse of the `Failure Rate`. `MTBF` gives the average time between failures of that component. 

At the beginning, each part may have a `Reliability` as high as 99.999% and a standard 3% `Failure Rate`. 

Al these metrics are being tracked in real-time, meaning that these 3 new metrics for the parts involved are computed and updated dynamically whenever an incident/malfunction occurs. Also, the probability of failure of that malfunction will be updated as well. Regardless, new reliability data is re-computed daily

The `MalfunctionFactory` class is responsible for storing the reliability, failure rate and MTBF of each Part while 
the `MalfunctionManager` class is the one doing the update whenver a malfunction occurs. 

| Type of Malfunctions |
| --- |
| Part Fatigue |
| Human Factor |
| Software Quality Control |

In addition, the field reliability for a part is most closely associated with `Part Fatigue` type of malfunctions than the  `Human Factor` type or the `Software Quality Control` type.

The `Human Factor` type of malfunctions involve the nervousness factor (which is a part of one's personality) of a settler.

On the other hand, the `Software Quality Control` type of malfunctions involves with a robot when an incident happens.