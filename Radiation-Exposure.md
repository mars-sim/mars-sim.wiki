## Radiation Exposure
`Revised : 19 Jun 2022`

### A. Introduction
There are three types of radiation events tracked by mars-sim : 

| Type of Radiation |
| --- |
| Baseline Radiation |
| Galactic Cosmic Rays (GCR) | 
| Solar Energetic Particles (SEP) |

Baseline radiation is a combination of the solar wind and the secondary radiation as a result of primary radiation interacting with the surface of a planetary body.

The solar wind is a stream of particles, mainly protons and electrons, flowing from the sun's atmosphere at a speed of about one million miles per hour. 

NASA's [MAVEN](https://en.wikipedia.org/wiki/MAVEN) spacecraft measured that the solar wind and the ultraviolet light strip away gas at a rate of about 100 grams (~ 1/4 lbs) each second from the top of the planet's atmosphere.

The magnetic field carried by the solar wind as it flows past Mars can generate an electric field.

Without the huge magnetic bubble, called the magnetosphere, which deflects the vast majority of these particles, most of Mars is still subjected to the full force of the solar wind, except in the southern hemisphere at latitude from -5 to -75 and longitude from 150 to 210, where vertical (radial) component of magnetic fields poking out of the Martian crust. 

Red and blue areas are zones where stronger-than-average magnetic fields protect the planet from solar wind erosion.
	
### B. EVA Operation 
The Baseline Radiation is being the standard dose of background radiation received during an EVA operation on the surface of Mars.

In a GCR event, EVA operations will be kept minimal but are not necessarily stopped.

In a SEP event, EVA operations will cease (unless the repairs are critical for the survival of the settlement) in order to reduce the exposure of the high dose of radiation exposure. 

We calculate the probability of exposure based on NASA recent studies on Curiosity's Radiation Assessment Detector (RAD).

### C. Body Exposure

There are 3 regions of exposures on a human body that we are interested in examining : 

| Region of Exposures | 
| --- |
| Blood Forming Organ (BFO) | 
| Ocular Lens | 
| Skin | 

For assessment, we keep track of the exposure over the following 3 time interval :

| Exposure Interval |
| --- |
| 30-Day |
| Annual |
| Career |

The exposure level is in the unit of milli-Sieverts [milli-Sv].

### D. Radiation Shielding

In future, we may model material in development that have the potential to shield settlers
from radiations. 

Hydrogenated boron nitride nanotubes, known as hydrogenated BNNTs, are tiny, nanotubes 
made of carbon, boron, and nitrogen, with hydrogen interspersed throughout the empty 
spaces left in between the tubes.

Boron is also an excellent absorber secondary neutrons, making hydrogenated BNNTs an ideal shielding material.

### E. References
1. http://www.boulder.swri.edu/~hassler/rad/
2. http://www.swri.org/3pubs/ttoday/Winter13/pdfs/MarsRadiation.pdf
3. http://www.mars-one.com/faq/health-and-ethics/how-much-radiation-will-the-settlers-be-exposed-to
4. https://www.nasa.gov/feature/goddard/real-martians-how-to-protect-astronauts-from-space-radiation-on-mars
5. https://mars.nasa.gov/news/nasa-mission-reveals-speed-of-solar-wind-stripping-martian-atmosphere
6. https://science.nasa.gov/science-news/science-at-nasa/2001/ast31jan_1/
