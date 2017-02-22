## Greenhouse Operation

In mars-sim, we implement a simplistic crop growth model. 

In general, all food crop
a. require inputs (crop seed, nutrients, water, co2).
b. produce outputs (more crop seeds, o2, food, other materials).
c. need favorable environmental factor (temperature, amount of light, fertilizers and soil condition).
d. need work time (maybe modified by stress, skill, etc.) 
e. need a specialized building to offer protection and control.

The following six characteristics are defined in crops.xml for each crop
(1) growing-time: # of sols
(2) crop-category : crop type
(3) edible-biomass : in tonnes per hectare or gram per square meter per day
(4) edible-water-content : in proportion of 1 (1 is 100%)
(5) inedible-biomass : in tonnes per hectare
(6) daily-PAR : in mole per square meter per day

One could research in details of how the crops are grown in real greenhouses on Earth and pick out more interesting parameters for growing crops.

There are 14 crop categories :
1. bulbs
1. corms
1. flowers
1. fruits
1. fungi
1. grains
1. grasses
1. leaves
1. legumes
1. roots
1. seeds
1. spices
1. stems
1. tubers

The 'standard' phases of growth are (1) incubation, (2) planting, (3) germination, (4) growing, (5)harvesting, (6) finished. 

Beginning v3.1.0, we also implemented numerous alternative growth phases based on the crop category. This mimics the full life-cycle of a food crop.

IN case of Tuber, instead of the 6 standard phases, we have the following :
1. INCUBATION
1. PLANTING
1. SPROUTING
1. LEAF_DEVELOPMENT
1. TUBER_INITIATION
1. TUBER_FILLING
1. MATURING
1. HARVESTING
1. FINISHED

Feel free to discuss with us new ideas in greenhouse farming.

## Reference :
1. Crop Production for Advanced Life Support Systems, P.18 Table 6, 8-11-2006

2. NASA Advanced Life Support Baseline Values and Assumptions CR-2004-208941 http://ston.jsc.nasa.gov/collections/trs/_techrep/CR-2004-208941.pdf

3. Space Settlements: A Design Study 1975. http://settlement.arc.nasa.gov/75SummerStudy/5appendC.html

4. For Roots and tubers, see http://www.fao.org/es/faodef/fdef02e.htm

5. http://healthyeating.sfgate.com/list-fruits-vegetable-high-water-content-8958.html
 a. Vegetables that contain 92 percent water include
	cauliflower, eggplant, red cabbage, peppers and spinach.
 b. Broccoli is 91 percent water by weight.
 c. Additional healthy hydrating foods include carrots with 87 percent water and
	green peas and white potatoes with 79 percent water.
 d. water content:
	http://www2.ca.uky.edu/enri/pubs/enri129.pdf

6. Typical expected yield for food crop:
http://www.kzndae.gov.za/Portals/0/Horticulture/Veg%20prod/expected_yields.pdf

7. 01ICES-307 Design Parameters for Mars Deployable Greenhouses
http://www.marshome.org/files2/Bucklin1.pdf