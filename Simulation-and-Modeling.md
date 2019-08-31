# Simulation and Modeling

`Revised : 31 Aug 2019`

### Modeling Methodology

When designing a software system, it is no secret that understanding the dynamic of a system in paramount. It leads to better conceptualization of system parts and subsequently better implementation of its software. How we conceptualize what to model is just as important as writing the code itself.

In terms of modeling technologies and applications, *Discrete Event Simulation* (DES) is a widely used computational of methodology. In short, it divides a continuous process into discrete parts to simplify the modeling. See [this](http://www.anylogic.com/discrete-event-simulation) for more info.

On the other hand, *Agent-Based Modeling and Simulation (ABMS)* is a relatively newer paradigm that we attempt to implement in a limited sense. See [this](http://www.scholarpedia.org/article/Agent_based_modeling) for more info. 

mars-sim is an educational effort in finding a mixed approach of DES and ABMS with heuristic techniques to address the level of simulation in establishing a prospective Martian settlement in near future that are feasible to be implemented in a typical PC desktop computer found in today's home. 

For now, our implementation of ABMS is somewhat limited and does NOT include a wide range of interactions between agents. 


### Object-Oriented

Under the object-oriented approach, each settler is an object that has internal states. 

These internal states are represented by discrete variables.

These state variable(s) can affect the agent's behaviors (such as what tasks or missions to perform).

For the simplicity of our discussion, say if the speed of the simulation is set to 10 frames per second (or 10 Hz which equals 100 ms per frame) in your machine. 

On each frame, a clock pulse is sent and this is called one `tick`. 


### Task and Mission Probability

So, `10 ticks/s` means that there are 10 updates in each second. On each frame, each settler will compute a probability score for each possible task (and mission) that he/she is capable of performing. 

While these scores are affected by a person's internal state, the environmental factors, and the needs of the settlement collective, they represent the relative likelihood that this person will perform a particular task or mission. 

With some exceptions, the task or the mission with the highest score would mean having the highest probability of being chosen by via a **pseudo-random number generator (PRNG)** implemented in Java.

For example, we divide the task of tending the greenhouse into 4 distinct phases: tending the crop, inspecting the crop, cleaning, and checking on the equipment. 


### Relationship Dynamic

For one, we have implemented a relationship model using *graph theory*. For now, we account for the relationship only between two agents, namely `A` and `B`. Therefore, we would have a score for each *permutation pair*. e.g. `A`'s opinion toward `B` and `B`'s opinion toward `A`. In short, `{AB}` and `{BA}`.

If a settler has a good relationship with another settler, they are more likely to be work together as a team in a building, engage in a scientific research/experiment, or heading out on a Regolith or Mining mission together. 

On the other hand, a bad relationship score will keep them from happily seeing or working with each other in the same building. 