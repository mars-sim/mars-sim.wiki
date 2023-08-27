# Simulation and Modeling

`Revised : 25 Aug 2023`

### Modeling Methodology

When designing a software system, it is paramount that system concept and dynamic be understood. Doing so would lead to conceptualizing distinct system components and parts, creating better workflows, and thereby integrating their uses into useful product deliverables. Therefore, how we conceptualize what to model initially is just as important as writing the code itself.

In terms of modeling technologies and applications, *Discrete Event Simulation* (DES) is a widely used computational of methodology. In short, it divides a continuous process into discrete parts to simplify the modeling. See [this](http://www.anylogic.com/discrete-event-simulation) for more info.

On the other hand, *Agent-Based Modeling and Simulation (ABMS)* is a relatively newer paradigm that we attempt to implement in a limited sense. See [this](http://www.scholarpedia.org/article/Agent_based_modeling) for more info. 

mars-sim is an educational effort in finding a mixed approach of DES and ABMS with heuristic techniques to address the level of simulation in establishing a prospective Martian settlement in near future. 

mars-sim has features many aspects of what operation modeling would look like for a small size colony that are feasible to be implemented in a typical PC desktop computer.

We welcome your contributions as we are exploring our approach to ABMS in identifying how we should model a wide range of interactions between agents. 

### Object-Oriented Java

Under the object-oriented approach, each settler is an object that has internal states. 

These internal states are represented by discrete variables.

These state variable(s) can affect the agent's behaviors (such as what tasks or missions to perform).

For the simplicity of our discussion, say if the speed of the simulation is set to 10 frames per second (or 10 Hz which equals 100 ms per frame) in your machine, in each frame, a clock pulse is sent and this is called one `tick`. 


### Task and Mission Probability

So, `10 ticks/s` means that there are 10 updates in each second. On each frame, each settler will compute a probability score for each possible task (and mission) that he/she is capable of performing. 

While these scores are affected by a person's internal state, the environmental factors, and the needs of the settlement collective, they represent the relative likelihood that this person will perform a particular task or mission. 

With some exceptions, the task or the mission with the highest score would mean having the highest probability of being chosen by via the [MersenneTwister](https://en.wikipedia.org/wiki/Mersenne_Twister) algorithm **pseudo-random number generator (PRNG)** implemented in Java.


### Relationship Dynamic

For one, we have implemented a relationship model using *graph theory*. For now, we account for the relationship only between two agents, namely `A` and `B`. Therefore, we would have a score for each *permutation pair*. e.g. `A`'s opinion toward `B` and `B`'s opinion toward `A`. In short, `{AB}` and `{BA}`.

If a settler has a good relationship with another settler, they are more likely to be work together as a team in a building, engage in a scientific research/experiment, or heading out on a Regolith or Mining mission together. 

On the other hand, a bad relationship score will keep them from happily seeing or working with each other in the same building. 