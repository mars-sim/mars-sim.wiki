## 1. What is the goal of the Mars Simulation Project (mars-sim)?

The goal of mars-sim is to simulate the future human settlement on the planet Mars. 

It is a micro-simulation of the day-to-day lives of the settlers living and working on Mars. It is NOT designed to be a computer game, but we welcome proposals to add more game-like elements and user-interactivity in mars-sim.


## 2. How do settlers make decisions on what to do?

We developed a heuristic approach using both discrete event modeling and Agent-based Modeling and Simulation (ABMS) in modeling the everyday decision of a settler in mars-sim. 

Discrete event simulation is widely used throughout mars-sim for dividing a continuous process into discrete parts to simplify the modeling. For example, we divide the task of tending the greenhouse into 4 individual phases: tending the crop, inspecting the crop, cleaning, and checking on the equipment. See http://www.anylogic.com/discrete-event-simulation for more info.

On the other hand, Agent Modeling and Simulation is a fairly new paradigm of computational modeling that we attempt to implement in a limited sense. See http://www.scholarpedia.org/article/Agent_based_modeling for more info. 

Under the object-oriented approach, each settler is an object that has internal states. 

These internal states are represented by discrete variables.

These state variable(s) can affect the agent's behaviors (such as what tasks or missions to perform).

In mars=sim, we initialize the speed of the simulation to 25 frames per second (fps).

e.g. on each frame, a probability score is computed for each settler for each possible task (and mission) that a person is capable of performing. 

While these scores are affected by a person's internal state, the environmental factors, and the needs of the settlement collective, they represent the relative likelihood that this person will perform a particular task or mission. 

With some exceptions, the task or the mission with the highest score will be chosen for that individual to engage.

Currently, there are limited interactions between these agents. e.g. If a settler does not have a good relationship with another settler, they are less likely choosing to work together (as a team) when forming a new mission or even seeing each other in the same building.

For now, our implementation of ABMS does NOT include a wide range of interactions between agents.
