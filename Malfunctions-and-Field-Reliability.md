# Malfunctions and Field Reliability

`Revised : 25 Nov 2018`

The perils of living on Mars are very real. 

In mars-sim, there's a total of 39 types of malfunctions that can happen : 

| Malfunctions |
| --- |
| Air Leak |
| Vehicle Fire |
| Class A Fire |
| Class B Fire |
| Class C Fire |
| Class D Fire |
| Class K Fire |
| Damaged Wheel |
| Fuel Leak |
| Generator Problems |
| Rover Battery Failure |
| EVA Battery Failure |
| Communication System Failure |
| Navigation System Failure |
| Control Panel Malfunction |
| Water Leak |
| Heating Unit Failure |
| Water Contamination |
| Food Contamination |
| Chemical Spill |
| Suit Tear |
| EVA Radio Failure |
| Electrical Short |
| Motor Failure |
| Fuel Pump Failure |
| Water Pump Failure |
| Carbon Dioxide Pump Failure |
| Kitchen Oven Failure |
| Ventilation Fan Failure |
| Kitchen Stove Failure |
| Kitchen Autoclave Failure |
| Kitchen Refrigerator Failure |
| Kitchen Microwave Failure |
| Solar Parabolic Mirror Failure |
| LED Lighting Kit Failure |
| Mushroom Containment Kit Failure |
| Laser Sintering 3D Printer Failure |
| Fuel Cell Stack Failure |
| Meteorite Impact Damage |

Beginning r4133, we implemented new reliability modeling on top of the existing malfunction management. 

There are 3 metrics introduced : 
- `Mean Time Between Failure (MTBF)`
- `Failure Rate`
- `Reliability`

For a given malfunction, there is one composite metric primarily :
- `Probability of Failure`

By definition, `MTBF` for a given part/component is the inverse of the `Failure Rate`. `MTBF` gives the average time between failures of that component. 

At the beginning, each part may have a `Reliability` as high as 99.999% and a standard 3% `Failure Rate`. 

Al these metrics are being tracked in real-time, meaning that these 3 new metrics for the parts involved are computed and updated dynamically whenever an incident/malfunction occurs. Also, the probability of failure of that malfunction will be updated as well. Regardless, new reliability data is re-computed daily

The `MalfunctionFactory` class is responsible for storing the reliability, failure rate and MTBF of each Part while 
the `MalfunctionManager` class is the one doing the update whenver a malfunction occurs. 

| Type of Malfunctions |
| --- |
| Part Fatigue |
| Human Factor |
| Software Quality Control |

In addition, the field reliability for a part is most closely associated with `Part Fatigue` type of malfunctions than the  `Human Factor` type or the `Software Quality Control` type.

The `Human Factor` type of malfunctions involve the nervousness factor (which is a part of one's personality) of a settler.

On the other hand, the `Software Quality Control` type of malfunctions involves with a robot when an incident happens.