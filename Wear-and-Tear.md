# Wear and Tear

This software development idea involves adding the concept of wear and tear on equipment, vehicles, and buildings. Wear from use over time makes these items more likely to malfunction and reduces their value to a settlement.

The simulation currently tracks the amount of active use time for equipment, vehicles, and settlements between maintenance 
Wear could be tracked similarly but should not be reset to become completely zero each time maintenance is done on the item. There should be a  cumulative fatigue factor that slowly goes up overtime.

Wear would also increase the likelihood of the item malfunctioning. (Question : how do we implement the likelihood of a malfunction ?) This malfunction factor would be less important than the time between maintenance for short term but more important for long term.

Implementing the idea of Wear and Tear would make every part unique and it could be a nightmare for the system to keep track the fatigue of every single item in mars-sim. Currently, only each equipment is uniquely identified.

There might be a point where it makes sense for settlers to salvage an equipment for parts simply because it is too worn out to be of much value.

We should probably launch new algorithm for salvaging parts at the same thing when Wear and Tear is introduced or else the settlers will end up getting stuck with a lot of worn-out equipment, vehicles, or buildings when they could have recovered their materials.