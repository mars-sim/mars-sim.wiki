# Simulation and Modeling

`Revised : 6 Jul 2018`

It is no secret that better conceptualization of systems leads to better software. How we conceptualize what systems to model is just as important as the code we write.

We have developed a heuristic approach using both discrete event modeling and Agent-based Modeling and Simulation (ABMS) in modeling the everyday decision of a settler in mars-sim. 

Discrete event simulation is widely used throughout mars-sim for dividing a continuous process into discrete parts to simplify the modeling. 

On the other hand, Agent Modeling and Simulation is a fairly new paradigm of computational modeling that we attempt to implement in a limited sense. See http://www.scholarpedia.org/article/Agent_based_modeling for more info. 

### Question : how does a settler decide what to do?

Under the object-oriented approach, each settler is an object that has internal states. 

These internal states are represented by discrete variables.

These state variable(s) can affect the agent's behaviors (such as what tasks or missions to perform).

For the simplicity of our discussion, say if the speed of the simulation is set to 10 frames per second (or 10 Hz which equals 100 ms per frame) in your machine. 

On each frame, a clock pulse is sent and this is called one `tick`. 

## Probability Score

So, `10 ticks/s` means that there are 10 updates in each second. On each frame, each settler will compute a probability score for each possible task (and mission) that he/she is capable of performing. 

While these scores are affected by a person's internal state, the environmental factors, and the needs of the settlement collective, they represent the relative likelihood that this person will perform a particular task or mission. 

With some exceptions, the task or the mission with the highest score would mean having the highest probability of being chosen by via a pseudo-random number generator (PRNG) method in Java.

For example, we divide the task of tending the greenhouse into 4 distinct phases: tending the crop, inspecting the crop, cleaning, and checking on the equipment. See http://www.anylogic.com/discrete-event-simulation for more info.

For now, our implementation of ABMS is somewhat limited and does NOT include a wide range of interactions between agents. 

## Relationship Dynamic

For one, we have implemented a Relationship model using graph theory. If we have 4 agents, namely A, B, C and D. We would have a score for each combinatorial pair: AB, AC, AD, BC, BD, and CD.

If a settler has a good relationship with another settler, they are more likely to be work together as a team within a building in a scientific research/experiment or heading out on a regolith/mining mission together. 

On the other hand, a bad relationship score will keep them from happily seeing each other in the same building and would rather distance from each other.