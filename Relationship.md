# Relationship
`Revised : 21 Aug 2019`

In real world, relationship impacts how we interaction among a group of people. It affects the work performance of an individual. 

No doubt, interpersonal relationship can be subjective and difficult to quantify. 

In mars-sim, the relationship is modeled as a permutation score (i.e. `one-way`) of a person toward someone else. 

Relationship impacts the way *Tasks* and *Missions* are carried out in a subtle manner.

Thus the *opinion* of A on B is NOT the same as the opinion of B on A. `{A, B}` is NOT equal to `{B, A}`. They are NOT reciprocal.

This *opinion* score is computed upon the first contact between any two individuals and is modified subsequently on each interaction when performing certain tasks within a certain proximity.  

| Level | Description |
| --- | --- |
| 0 | Hating |
| 1 | Antagonistic |
| 2 | Unfriendly |
| 3 | Indifference |
| 4 | Amicable |
| 5 | Friendly |
| 6 | Cordial |
| 7 | Trusting |
| 8 | Devoted |

At the beginning of a relationship, the score is set to 50 which is in the middle of the scale.

When this score falls below 5, it becomes level 0; When this score rises above 95, it's at level 8.

And this opinion get updated through direct or indirect interaction.

For instance, person A is collaborating on a task together with person B, if things go smoothly and no accident is encountered, the person A's opinion of person B (and vice versa) improves.

However, if an malfunction happened in a Lander Hab while person A is performing routine maintenance, this would lower the opinion of person B (in the same building) toward person A.  

The neurotic personality of an individual can indirectly affects other's opinion on him as he/she tends to be clumsy and is more prone to accidents.  

If A has a very low opinion of B, then A will tend to stay away from B as much as possible when performing certain tasks.

Thus the opinion affects interaction between two individuals. It increases/decreases the probability of joining a scientific study, teaching a skill to someone, or recruiting someone to join a mission trip, or even selecting which dining facility or a gym to visit, etc.. 

However, as we all know, human relationship, after all, is **multi-dimensional**. It should NOT be measured linearly whit just a score between 0 and 100.

In future, the *emotional state* of a person will be modeled and will impact relationship. This will add new complexity as to how the settlers relate to one another. 

Participate in this [thread](https://github.com/mars-sim/mars-sim/issues/126) for further discussion.
