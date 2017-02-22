# Simulation and Modeling

## Question : how does a settler decide what to do?

We have developed a heuristic approach using both discrete event modeling and Agent-based Modeling and Simulation (ABMS) in modeling the everyday decision of a settler in mars-sim. 

Discrete event simulation is widely used throughout mars-sim for dividing a continuous process into discrete parts to simplify the modeling. 

For example, we divide the task of tending the greenhouse into 4 distinct phases: tending the crop, inspecting the crop, cleaning, and checking on the equipment. See http://www.anylogic.com/discrete-event-simulation for more info.

On the other hand, Agent Modeling and Simulation is a fairly new paradigm of computational modeling that we attempt to implement in a limited sense. See http://www.scholarpedia.org/article/Agent_based_modeling for more info. 

Under the object-oriented approach, each settler is an object that has internal states. 

These internal states are represented by discrete variables.

These state variable(s) can affect the agent's behaviors (such as what tasks or missions to perform).

In mars-sim, the speed of the simulation is set to the default of 25 frames per second (or 25 Hz which equals 40 ms per frame) on an eight-cpu-thread-machine. This is also called ticks per second. 

e.g. on each frame, a probability score is computed for each settler for each possible task (and mission) that a person is capable of performing. 

While these scores are affected by a person's internal state, the environmental factors, and the needs of the settlement collective, they represent the relative likelihood that this person will perform a particular task or mission. 

With some exceptions, the task or the mission with the highest score would mean having the highest probability of being chosen by via a pseudo-random number generator (PRNG) method in Java.

For now, our implementation of ABMS is somewhat limited and does NOT include a wide range of interactions between agents. So far, if a settler has a bad relationship with another settler, they are less likely to be work together as a team in a scientific research/experiment or heading out on a regolith/mining mission together. Nor will they want to seeing each other much within the same building.