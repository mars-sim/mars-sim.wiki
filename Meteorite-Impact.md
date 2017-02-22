## How does mars-sim account for the likelihood of the meteorite impact? 

In mars-sim, we create a rudimentary model of meteorite impact by making a few liberal assumptions on the size of impacts. 

For instance, a typical meteorite landing on the surface of Mars has an average impact velocity of 1km/s, critical diameter of .0016 cm and average density of 1 g/cm^3, etc., per NASA's studies.

First, we calculate the probability of impact per square meter per sol on the settlement is calculated for each settlement. 

Second, we calculate how far the incoming meteorite would penetrate the wall of a typical building vs. a greenhouse that has a transparent rooftop.

Next, we want to implement equations of the probability distribution of different sizes of the meteorites. This will no longer assume that the size and impact speed of the meteorites are homogeneous.

Any observable impact could potentially increase the stress level of the settlers on that building. mars-sim will check if his/her natural attribute of courage and emotional stability are high enough to handle these events and will adjust the stress accordingly.

## REFERENCES

1. Inflatable Transparent Structures for Mars Greenhouse Applications 2005-01-2846. SAE International.
http://data.spaceappschallenge.org/ICES.pdf

2. 1963 NASA Technical Note D-1463 Meteoroid Hazard
http://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/19630002110.pdf
		