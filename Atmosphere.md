## Atmosphere
`Revised 7 Jun 2022`

Human beings require not only oxygen and water to stay alive but also an optimal atmospheric environment to thrive. 

The design parameters for a pressurized environment cannot be overlooked. 

In order to drive to an interesting location for exploration, a pressurized rover is needed to protect the prospectors from the harsh outside Mars environment while providing the cabin comfort to travel from point A to point B. 

Similar, when performing Extravehicular Activities (EVAs) outside on the surface of Mars, settlers need to don EVA suits which have Portable Life Support System (PLSS) with miniaturized tanks of O2 attached. 

In Robert Zubrin's *How to Live On Mars*, he suggested the 2 tiers of atmosphere for human beings and 1 tier for greenhouse farming as follows : 

| Tiers | Type | mb | kPa | psi |
| ---:| --- | ---:| ---:| ---:|
| 0. | Earth Sea Level | 1013 | 101.3 | 14.7 |
| 1. | Expensive - Human | 340 | 34    | 4.93 |
| 2. | Less Expensive - Human | 170  | 17 | 2.47 |
| 3. | Least Expensive - Plants only | 68  | 6.8 | 1 |

In a foreseeable future, settlers would be confined to living inside a pressure dome unless advances in the area of genetics provide ways to augment our body to adapt to the ambient environment of Mars.

One research question is, what types of tasks may be carried out most comfortably or effectively under what regime of operating pressure ?

At the Earth's sea level, the atmospheric pressure is **101.3 kPa** or 14.7 psi and has 20.9% oxygen.

In mars-sim, a low (Tier 1) pressure atmosphere of **34 kPa** or 4.93 psi is chosen for the settlement living with the high composition of oxygen at 58.8%. 

Currently, mars-sim's greenhouses assume the Tier 1 operating pressure of 34 kPa. 

However, inside a rover or an [EVA suit](https://github.com/mars-sim/mars-sim/wiki/EVA-Suit), an even 
lower (Tier 2) pressurized environment of 17 kPa (2.47 psi) is adopted for more optimal use of resources and design specifications.

However, in future, automated farming can make use of Tier 3 pressure of 6.8 kPa for growing food crop. Human beings need to don a pressure suit to be able to enter this super low pressure environment. 
