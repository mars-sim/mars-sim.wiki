# Jobs
`Revised : 29 Jan 2019`

With the exception of the `Alpha Crew`, the job of a settler is assigned in at the run-time at the beginning of a new simulation.

A job is like a profession or a specialty. It determines the type of tasks that a settler would and would NOT perform. 

Even though each settler is initially assigned a job, it can be changed manually by users.


There is a total of 17 types of Jobs as follows : 

| Type of Jobs |
| --- |
| Architect |
| Areologist |
| Astronomer |
| Biologist |
| Botanist |
| Chef |
| Chemist |
| Doctor |
| Driver |
| Engineer |
| Mathematician |
| Meteorologist |
| Physicist |
| Politician* |
| Reporter |
| Technician |
| Trader|

> Note : The `Politician` Job is for only the Mayor/President of a large settlement only.

The settlement prioritizes what jobs are needed from time to time.

Therefore, it's based on the following 2 criteria :  
(1). The capability of a settler
(2). The need of the settlement

The capability score is based on the natural attributes as well as the skill and its level of a person. 

e.g. In case of the `Areologist` job, a person's capability score is the weighted sum of his `Areology Skill` level, `Academic Aptitude` and `Experience Aptitude` points.

> Note that the `JobManager` class is responsible for computing the `Job Prospect` score on each settler. 

mars-sim will calculate which candidate has the `Best Job Prospect` of a job, thus looking for the best person in the settlement who has the highest capability score for this job.

The settlement need score of a job can fluctuate over time. There are times When the settlement has a urgent need for a particular task to be performed. The need score will go up, prompting those who have the skills to perform that task.

e.g. In case of the `Areologist` job, the need score is based on the # of lab and its tech level, as well as any active `Areology Research` in the labs (including the rover's makeshift labs) and the number of on-going `Areology Missions`.


