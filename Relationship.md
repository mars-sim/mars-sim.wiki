# Relationship
`Revised : 9 Oct 2018`

In real world, relationship impacts the interactions between individual and among a group of people. It affects work performance of an individual. Interpersonal relationship can be subjective and difficult to quantify. 

In mars-sim, the relationship is modeled as a permutation (i.e. `one-way`) score of a person toward another individual. 

Thus the opinion of A on B is NOT the same as the opinion of B on A. `{A, B}` is not equal to `{B, A}`. They are NOT reciprocal.

This opinion is in the form of an opinion score upon contact between any two individuals. 

When this score falls below 5, it's at level 0; When this score rises above 95, it's at level 8.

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

In each frame of the simulation, this opinion may get updated by way of interaction.

Relationship impacts the way tasks and missions are done in a subtle manner.

For instance, a person is collaborating a task together with another individual, if things go smoothly and no accident is encountered, the opinion goes higher.

If a malfunction is triggered by an individual, then those in his proximity will become stressful and depending on the stress, the opinion score on this individual will be adjusted to go lower.

The neurotic personality of an individual can indirectly affects other's opinion on him because he tends to be clumsy and is more prone to accidents.  

If A has a very low opinion of B, then A will tend to stay away from B as much as possible when performing certain tasks.

This includes joining a scientific study, teaching a skill to someone, or recruiting someone to join a mission trip, or even selecting which dining facility or a gym a person will visit. 

As we all know, human relationship, after all, is multi-dimensional. It is never meant to be linear score between 0 and 100.

In future, the emotional state of a person will be modeled and this will add new complexity as to how the settlers will relate. 

