# Work Shift
`Revised 26 Dec 2018`

Work Shift affects *when* a task can be done by a person. 

Work Shift is tightly coupled with the concept of [Meta Tasks](https://github.com/mars-sim/mars-sim/wiki/Tasks#meta-tasks) as a Meta Task is simply a class that set up preconditions and filters when judging the likelihood of selecting its corresponding Task.

| Categories of Tasks |
| --- |
| Work Hour Tasks |
| Non-work Hour Tasks |
| Any Hour Tasks |

During the duty hours, a person may perform either **Work Hour Tasks** or **Any Hour Tasks**

During his off-work hours, A person may perform either **Non-Work Hour Tasks** or **Any Hour Tasks**

| Population  | Type of Work Shifts |
| --- | --- |
| <= 4 | A , B , On-Call |
| > 4  | X , Y , Z , On-Call |

For a small settlement with population or 4 or less, each sol is divided into Work Shift `A` and `B`. Each shift lasts for 500 millisols.

For more settlement with population more than 4, the time for each shift is reduced. Each sol is divided into Work Shift `X`, `Y` and `Z`. Each shift lasts for 500 millisols.

If a person signs up for a mission, he will be put into the `On-Call` work Shift.

