# Relationship
`Revised : 13 Jul 2022`

### A. Relationship Score 

In real world, how human beings relates and interact with one another is complex. 

No doubt, interpersonal relationship is an abstract concept that is difficult to quantify. 

In mars-sim, the relationship is modeled as a permutation score (i.e. `one-way`) of a person toward someone else. 

Thus the *opinion* of A on B is NOT the same as the opinion of B on A. `{A, B}` is NOT equal to `{B, A}`. They are NOT reciprocal.

This *opinion* score is computed upon the first contact between any two individuals and is modified subsequently on each interaction when performing certain tasks within a certain proximity.  

### B. Level of Relationship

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

### C. Effects

Relationship affects work performance. Thus, relationship impacts the way *Tasks* and *Missions* are carried out in a subtle manner.

e.g. if an malfunction happened in a Lander Hab while person A is performing routine maintenance, this would lower the opinion of person B (in the same building) toward person A.  

The neurotic personality of an individual can indirectly affects other's opinion on him as he/she tends to be clumsy and is more prone to accidents.  

If A has a very low opinion of B, then A will tend to stay away from B as much as possible when performing certain tasks.

Thus the opinion affects interaction between two individuals. It increases/decreases the probability of joining a scientific study, teaching a skill to someone, or recruiting someone to join a mission trip, or even selecting which dining facility or a gym to visit, etc.. 

### D. Theory of Love

Psychologist Robert Sternberg proposed a triangular theory of love in interpersonal relationship.

According to this theory, there are three components laying the foundation in love affairs and marriages: 

1. Passion
2. Intimacy
3. Commitment

A combination of the level of intensity of the three components creates an unique flavor of love in a relationship.

| Component | Description |
| --- | --- |
| Passion | Passion refers to the physical/sexual (and/or soulish/spiritual) attraction between two individuals. Individuals must feel physically attracted to each other for the charm to stay in relationship for a much longer period of time. |
| Intimacy | The amount of closeness between two individuals in a relationship refers to intimacy. Partners must gel with each other and a strong bond between them is essential. | 
| Commitment | The decision of two individuals to stay together forever is called commitment. Commitment is nothing but two people deciding to be with each other life-long either by staying together or by entering the wedlock. |

See this paper at https://www.hofstra.edu/pdf/community/slzctr/stdcsl/stdcsl_triangular.pdf

### E. Future

As we all know, human relationship, after all, is **multi-dimensional**. It should NOT be measured in a linear fashion and represents more than just a score between 0 and 100.

Also, the *emotional state* of a person could be modeled in such a way that may impact relationship. This will add new complexity as to how the settlers relate to one another. 

Participate in this [thread](https://github.com/mars-sim/mars-sim/issues/126) for further discussion.

