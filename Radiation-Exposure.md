# Radiation Exposure
`Revised : 3 Sep 2019`

In mars-sim, there are three types of radiation events:

| Type of Radiation |
| --- |
| Baseline Radiation |
| Galactic Cosmic Rays (GCR) | 
| Solar Energetic Particles (SEP) |

The Baseline Radiation is the standard dose of background radiation received during an EVA operation on the surface of Mars.

In a GCR event, EVA operations will be kept minimal but are not necessarily stopped.

In a SEP event, EVA operations will cease (unless the repairs are critical for the survival of the settlement) in order to reduce the exposure of the high dose of radiation exposure. 

We calculate the probability of exposure based on NASA recent studies on Curiosity's Radiation Assessment Detector (RAD).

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

## REFERENCES

1. http://www.boulder.swri.edu/~hassler/rad/

2. http://www.swri.org/3pubs/ttoday/Winter13/pdfs/MarsRadiation.pdf

3. http://www.mars-one.com/faq/health-and-ethics/how-much-radiation-will-the-settlers-be-exposed-to