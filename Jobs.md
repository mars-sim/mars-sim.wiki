## Jobs
`Revised : 6 Aug 2020`

### Intro

A job is like a profession or a specialty. It determines the type of tasks that a settler would and would NOT perform. 

While each settler is initially assigned a particular job at the beginning of a new simulation (With the exception of the settlers in the `Alpha Crew` roster), players can request changing one's job manually during the simulation.

### Types

There is a total of 18 types of Jobs as follows : 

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
| Engineer |
| Mathematician |
| Meteorologist |
| Physicist |
| Pilot |
| Politician* |
| Psychologist |
| Reporter |
| Technician |
| Trader|

> Note : The `Politician` Job is for the Mayor/President of a large settlement only.

### Job Demand

The settlement automatically prioritizes what jobs and how many slots are needed based upon the following 2 criteria :  
(1). The capability of a settler
(2). The *job demand* or the need of a settlement

Below is an example of the console display of the job demand, job deficit and position filled in a settlement :

> Connected with Schiaparelli Point > ​job demand
>
>                  Job    Demand   Deficit  Filled
>            Architect      1.1      0.6       0
>           Areologist      2.1      0.0       2
>           Astronomer      0.1      0.1       0
>            Biologist      1.3      0.6       0
>             Botanist      2.9      0.4       1
>                 Chef      2.8      0.0       2
>              Chemist      1.1      0.6       0
>               Doctor      2.8      0.2       1
>             Engineer      1.6      0.3       1
>        Mathematician      0.1      0.1       0
>        Meteorologist      0.1      0.1       0
>            Physicist      0.1      0.1       0
>                Pilot      1.1      0.6       0
>           Politician      2.6      1.3       0
>         Psychologist      1.3      0.9       0
>             Reporter      0.7      0.4       0
>           Technician      1.6      0.1       1
>               Trader      1.4      0.7       0


The *capability score* is based on the natural attributes as well as the skill subject and level of a person. 

e.g. In case of the `Areologist` job, a person's capability score is the weighted sum of his `Areology` Skill level, `Academic Aptitude` and `Experience Aptitude` points.

### Job Prospect

Note that the `JobManager` class is responsible for computing the *Job Prospect* score on each settler. 

mars-sim will calculate and select the candidate who has the BEST *Job Prospect* score in every job.

Below is an example of the physicist's job prospect in a settlement :

> Connected with Schiaparelli Point > ​job prospect physicist
>
>          Physicist    Job Prospect Scores
>       Afonso Martins   0.4
>          Aoto Harada   0.2
>         Giulia Greco   0.7
>       Karen Andersen   0.1
>        Lena LaGranda   0.2
>     Leonardo DaVinci   0.3
>         Ray Bradbury   0.2
>         Rik Declercq   0.2


No doubt, the settlement's need of a job fluctuates over time. There are times When the settlement has a urgent need for a particular task to be performed. The *settlement need score* will go up, selecting those who have the best skills to perform that task.

e.g. In case of the `Areologist` job, the need score is based on the # of lab and its tech level, as well as any active **Areology Research** in the labs (including the rover's makeshift labs) and the number of on-going **Areology Missions**.

