# Radiation Exposure
`Revised : 07 Nov 2018`

In mars-sim, there are three types of radiation events:

1. Baseline Radiation
2. Galactic Cosmic Rays (GCR) 
3. Solar Energetic Particles (SEP)

The Baseline Radiation is the standard dose of background radiation received during an EVA operation.

In a GCR event, EVA operations are minimized but are not necessarily prevented.

In a SEP event, EVA operations are usually prevented (unless the repairs are critical for the survival of the settlement) in order to reduce the exposure of the high dose of radiation exposure. 

We calculate the probability of exposure based on NASA recent studies on Curiosity's Radiation Assessment Detector (RAD).

There are 3 regions of exposures on a human body :
1. Blood Forming Organ (BFO)
2. Ocular Lens
3. Skin

For assessment, we define the Exposure Interval as:
1. 30-Day
2. Annual
3. Career

The exposure level is in the unit of milli-Sieverts [milli-Sv].

## REFERENCES

1. http://www.boulder.swri.edu/~hassler/rad/

2. http://www.swri.org/3pubs/ttoday/Winter13/pdfs/MarsRadiation.pdf

3. http://www.mars-one.com/faq/health-and-ethics/how-much-radiation-will-the-settlers-be-exposed-to