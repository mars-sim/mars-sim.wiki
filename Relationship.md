# Relationship
`Revised : 9 Oct 2018`

Relationship is a very tricky subject. 

In mars-sim, relationship modeling is in the form of linear progression between any two individuals.

There is a opinion score (0 to 100) for each individual toward another upon contact. When this score falls below 5, it's at level 0; When this score rises above 95, it's at level 8.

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

At the beginning of a relationship, the score is set to 50 in the middle of the scale.

On each frame of the simulation, this opinion gets updated. 

For instance, a person is collaborating a task together with another individual, if no accident is encountered, the opinion goes higher.

If a malfunction is triggered by an individual, then those in his proximity will become stressful and depending on the stress, the opinion score on this individual will be adjusted to lower.

