# Scientific Study
`Revised : 10 Jul 2021`

The surface of Mars is an ultimate science laboratory. In mars-sim, settlers may engage in scientific studies of various subjects and levels.

### Science Types

There are 11 subjects of scientific study available in mars-sim : 

| Science Type |
| --- |
| Areology |
| Astronomy |
| Biology |
| Botany |
| Chemistry |
| Engineering |
| Mathematics |
| Medicine |
| Meteorology |
| Physics |
| Psychology |


### Phase

When a subject is being picked, it begins with the *Study Proposal* phase.

| Phase of Study |
| --- |
| Study Proposal |
| Primary Research Work |
| Collaboration Research Work |
| Primary Writing Paper|
| Collaboration Writing Paper|
| Peer Review |

Each phase may span a dozen of days. 

There is a *level* to each study. 

Also, the study need not happen in the same settlement. Thus, a three-person team may be collaborating on a **Biology Level 1 Study** remotely and they are hundreds or thousands of km away.

### Status

The **Status** or the **Outcome** of a study can be : 
- *Cancelled*
- *Failed* 
- *Succeeded*

### Research Role

A settler can take on one of the following 3 roles when it comes to scientific studies : 
 - *Primary researcher* -- one who initiates a study
 - *Collaborator* -- one who accepts the invitation to join in a study
 - *Assistant* -- one who assists in a study
 - *Reviewer* -- one who does the peer review in a study

> Note: the primary research is responsible for invite collaborators and research assistants.

### Scoring

As of 3.1.0-p2, we have added an science achievement score (compared with the social score) when ranking the overall development of settlements. 

We are at the stage of implementing some rudimentary science metric so that players may compare how well each settlement has done in its scientific endeavor on Mars.

One way in measuring the achievement is computing a composite science score on all scientific studies undertaken by each settlement. 

The score of a Scientific Study is based upon its *current status* : 

| Status | Score |
| --- | --- |
| Successful | 3 |
| Failed | 1 |
| Canceled | 0.5 |
| Ongoing Primary Research | vary |
| Ongoing Collaborative Research  | vary |

Also, for an ongoing Research, we score each phase as follows :  

| Phase | Score |
| --- | --- |
| PROPOSAL_PHASE | 0.5 |
| INVITATION_PHASE | 1.0 |
| RESEARCH_PHASE | 1.5 |
| PAPER_PHASE | 2.0 |
| PEER_REVIEW_PHASE | 2.5 |

Below is an example of the scientific endeavor scores of a settlement : 

```
 Connected with Schiaparelli Point > ​science

 You : How are the scientific endeavors in this settlement ?

  Rank   Score      Science    Succ     Fail     Canx     Prim    Collab   Achiev

   1     9.0      Areology        0        0        0        2        4      0.0
   2     1.5        Botany        0        0        0        1        0      0.0
   3     1.0      Medicine        0        0        0        1        0      0.0
   4     0.0     Astronomy        0        0        0        0        0      0.0
   5     0.0       Biology        0        0        0        0        0      0.0
   6     0.0     Chemistry        0        0        0        0        0      0.0
   7     0.0   Mathematics        0        0        0        0        0      0.0
   8     0.0   Meteorology        0        0        0        0        0      0.0
   9     0.0       Physics        0        0        0        0        0      0.0
 
  Overall : 11.5

 Notes:
 1. Succ   : # of Successfully Completed Research
 2. Fail   : # of Failed Research
 3. Canx   : # of Cancelled Research
 4. Prim   : # of Ongoing Primary Research
 5. Collab : # of Ongoing Collaborative Research
 6. Achiev : the settlement's achievement score on completed studies
```

### Future Plan
In future, we may improve the modeling of scientific development on Mars such as connecting the outcome of scientific studies to the infrastructure improvement of a settlement, etc.

A settlement with high science score will improve the settlement's prestige in terms of attracting talent pool.

See this [thread](https://github.com/mars-sim/mars-sim/issues/144) for on-going discussions on future refinement and new features to come.