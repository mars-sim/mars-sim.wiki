# Relationship
`Revised : 9 Oct 2018`

Interpersonal relationship is a subjective and difficult to quantify. 

Relationship impacts the interactions between individual affects tasks, missions and a number of things.

In mars-sim, the relationship is modeled as a permutation (i.e. `one-way`) score between any two individuals. They are NOT reciprocal.

Thus the opinion of A on B is NOT the same as the opinion of B on A. `{A, B}` is not equal to `{B, A}`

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

In each frame of the simulation, this opinion can get updated. 

For instance, a person is collaborating a task together with another individual, if things go smoothly and no accident is encountered, the opinion goes higher.

If a malfunction is triggered by an individual, then those in his proximity will become stressful and depending on the stress, the opinion score on this individual will be adjusted to go lower.

Relationship impacts the interactions between individuals during the simulation.

If A has a very low opinion of B, then A will stay away from B as much as possible. This includes joining a scientific study or going on a mission trip or even affects which dining facility a person will choose to visit to eat meal or try dessert. 

Currently, the neurotic personality of an individual can affects other's opinion on him.  

In future, the emotional state of a person will be modeled and this will impact how the settlers relation. 

This will turn relationship into a multi-dimensional state, instead of being a linear scale between 0 and 100.
