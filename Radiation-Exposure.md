## Radiation Exposure
`Revised : 16 Nov 2023`

### A. Introduction

Scientists have been investigating the radiation environment on Mars via rovers sent to Mars. For examples, NASA's Mars Science Laboratory (MSL) has a Radiation Assessment Detector (RAD), a compact, highly capable radiation analyzer that characterize the full spectrum of space radiation (both charged & neutral particle). We have since understood a bit more about the changing radiation environment on Mars over solar cycles.

NASA's [Maven](https://en.wikipedia.org/wiki/MAVEN) spacecraft gave us measurement of how the solar wind and the ultraviolet light strip away gas at a rate of about 100 grams (~ 1/4 lbs) each second from the top of the planet's atmosphere.

### B. Magnetic Environment

The assumptions that the surface of Mars is much more exposed to space radiation than that of Earth due to the following two reasons :
1. Mars lacks a global planetary magnetic field or bubble called magnetosphere. It has only weak, local, remnant magnetic fields.
2. Mars atmosphere is much thinner. It's only ~1% of thickness of Earth’s atmosphere.

This weak magnetic field is impacted by the solar wind that flows past Mars, generating an electric field.

Without the magnetosphere, which deflects the vast majority of these particles, most of Mars is still subjected to the full force of the solar wind.

However, there are exceptions. For instance, in the southern hemisphere at latitude from -5 to -75 and longitude from 150 to 210, where vertical (radial) component of magnetic fields poking out of the Martian crust,  

Scientists called these Red and Blue areas, zones where stronger-than-average magnetic fields seemingly protect the planet from solar wind erosion.

### C. Radiation Events

There are three types of radiation events tracked by mars-sim : 

| Type of Radiation |
| --- |
| Solar Energetic Particles (SEP) |
| Galactic Cosmic Rays (GCR) | 
| Baseline Radiation |

The solar wind is a stream of particles, mainly protons and electrons, flowing from the sun's atmosphere at a speed of about one million miles per hour. 
	
Meanwhile, Solar Energetic Particles (SEP) are tangible energetic outbursts at the Sun. They include Solar Particle Events as well as Coronal Mass Ejections.

Galactic Cosmic Rays (or GCRs) are high-energy particles that originate outside of our Solar System. These particles include protons, anti-protons, electrons, positrons and positively charged atomic nuclei whose ultimate origin is unknown to us. 

Baseline radiation is defined as the effect of the solar wind interacting with the surface of a planetary body. Thus it is a *secondary* radiation. 


### D. EVA Operation 
The Baseline Radiation is being the standard dose of background radiation received during an EVA operation on the surface of Mars.

In a GCR event, EVA operations will be kept minimal but are not necessarily stopped.

In a SEP event, EVA operations will cease (unless the repairs are critical for the survival of the settlement) in order to reduce the exposure of the high dose of radiation exposure. 

We calculate the probability of exposure based on NASA recent studies on Curiosity's Radiation Assessment Detector (RAD).

### E. Body Region Exposure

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

### F. Radiation Shielding

In future, we may model material in development that have the potential to shield settlers from radiations. 

Hydrogenated boron nitride nanotubes, known as hydrogenated BNNTs, are tiny, nanotubes 
made of carbon, boron, and nitrogen, with hydrogen interspersed throughout the empty 
spaces left in between the tubes.

Boron is also an excellent absorber secondary neutrons, making hydrogenated BNNTs an ideal shielding material.

### G. References
1. http://www.boulder.swri.edu/~hassler/rad/
2. http://www.swri.org/3pubs/ttoday/Winter13/pdfs/MarsRadiation.pdf
3. http://www.mars-one.com/faq/health-and-ethics/how-much-radiation-will-the-settlers-be-exposed-to
4. https://www.nasa.gov/feature/goddard/real-martians-how-to-protect-astronauts-from-space-radiation-on-mars
5. https://mars.nasa.gov/news/nasa-mission-reveals-speed-of-solar-wind-stripping-martian-atmosphere
6. https://science.nasa.gov/science-news/science-at-nasa/2001/ast31jan_1/
