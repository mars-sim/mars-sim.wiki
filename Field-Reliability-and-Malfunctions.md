# Reliability and Malfunctions

`Revised : 31 Jul 2018`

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

Beginning r4134, we added a form of reliability analysis modeling on top of the existing malfunction management. 

As a result, the `failure rate`, the `Mean Time Between Failure` (MTBF) and the `reliability of parts` are being tracked in real-time and updated dynamically based on latest field available data from all settlement.

Thus, the probability of failure of equipment and systems will be changed according to how often it fails during the simulation. 

In addition, the field reliability for a part is more closely associated with `part fatigue` type of malfunction than the  `human factor` type.
