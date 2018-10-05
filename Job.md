# Jobs
`Revised : 4 Oct 2018`

With the exception of the `Alpha Crew`, the job of a settler is assigned in at the run-time at the beginning of a new simulation.

A job is like a specialty. It determines the type of tasks that a settler would and would NOT perform. 

Even though each settler is initially assigned a job, it can be changed manually by users.

Also, the settlement prioritizes what jobs are needed.

Therefore, it's based on the following 2 criteria :  
(1). The Capability of a settler
(2). The need of the settlement

When the settlement has a need for a task to be performed. The job that encompasses this task will be highlighted.

When mars-sim calculates the `Best Job Prospect` of a job. It means looking for the best person in the settlement who has the highest capability score for this job.

> Note that the `JobManager` class is responsible for computing the `Job Prospect` score on each settler. 

There is a total of 17 types of Jobs as follows : 

| Type of Jobs |
| --- |
| Aerologist |
| Architect |
| Astronomer |
| Biologist |
| Botanist |
| Chef |
| Chemist |
| Doctor |
| Driver |
| Engineer |
| Manager* |
| Mathematician |
| Meteorologist |
| Physicist |
| Reporter |
| Technician |
| Trader|

> Note : The Manager Job can be taken by the Mayor of the settlement only.
