## Jobs
`Revised : 9 Oct 2025`

### Intro

The job specialty of a settler (plus his role) determines the type of tasks he would and would NOT perform.

With the exception of the settlers in the `Alpha Crew` roster, each settler is initially assigned with a particular job at the beginning of a new simulation. 

Players may also submit change to one's job during the simulation.

### Types

There is a total of 19 types of Jobs as follows : 

| Type of Jobs |
| --- |
| Architect |
| Areologist |
| Astronomer |
| Astrobiologist |
| Botanist |
| Chef |
| Chemist |
| Computer Scientist |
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
1. The capability of a settler
2. The *job demand* or the need of a settlement

Below is an example of the console display of the job demand, job deficit and position filled in a settlement :

```
[01-Adir-02:922 Sol 2] New Cairo >  ​/jd
 Job Demand
 --------------------------------------------
               Job | Demand | Filled | Deficit
   --------------------------------------------
         Architect |    0.9 |      4 |     0.0
        Areologist |    2.1 |      4 |     0.0
        Astronomer |    5.2 |      4 |     0.0
    Astrobiologist |    1.7 |      4 |     0.0
          Botanist |    8.4 |      4 |     1.2
              Chef |    2.4 |      4 |     0.0
           Chemist |    4.1 |      4 |     0.0
Computer Scientist |    2.4 |      1 |     0.0
            Doctor |    3.5 |      3 |     0.0
          Engineer |   13.0 |      4 |     6.3
     Mathematician |    4.0 |      2 |     0.0
     Meteorologist |    5.4 |      3 |     0.0
         Physicist |    2.1 |      1 |     0.0
             Pilot |    5.3 |      4 |     0.2
        Politician |    0.8 |      0 |     0.8
      Psychologist |    3.8 |      2 |     0.0
          Reporter |    1.2 |      1 |     0.0
       Sociologist |    2.3 |      1 |     0.0
        Technician |   10.0 |      4 |     0.0
            Trader |    2.4 |      2 |     0.0
```

The *capability score*(not shown) is based on the natural attributes as well as the skill subject and level of a person. 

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

