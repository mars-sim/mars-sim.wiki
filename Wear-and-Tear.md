# Wear and Tear

`Revised : 25 Jul 2018`

This development idea involves refining the concept of Wear and Tear on equipment, vehicles, and buildings, etc. 

Wear from use over time is a metric of how likely an equipment may malfunction, which should also increases its field probability of failure.

The simulation currently tracks the amount of active use time for equipment, vehicles, and settlements between maintenance.
 
Wear could be tracked similarly but should not be reset to become completely zero each time maintenance is done on the item. There should be a cumulative fatigue factor that slowly goes up overtime.

Wear would also increase the likelihood of the item malfunctioning.

Question : how do we implement the likelihood of a malfunction ?

This malfunction factor would be less important than the time between maintenance for short term but more important for long term.

Implementing the idea of Wear and Tear would make every part unique and it could be a nightmare for the system to keep track the fatigue of every single item in mars-sim. 

Currently, each equipment is uniquely identified as a separate object instance, not the item resource. 

For instance, if there is 10 EVA suits in a settlement, then there is 10 object instances of the `EVASuit` class. 

On the contrary, there's a total of 10 small hammers from all settlements, there is still one object instance called smallHammer from the `ItemResource` class but smallHammer has a field member called `quantity` and its value is 10.

There might be a point where it makes sense for settlers to salvage an equipment for parts simply because it is too worn out to be of much value.

We will probably need to model a new algorithm for salvaging parts at the same thing when Wear and Tear is introduced. Or else the settlers will end up getting stuck with a lot of worn-out equipment, vehicles, or buildings when they could have recovered their materials.

