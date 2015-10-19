# Project Development Idea

## Greenhouse Improvements

This development area is discussing the direction of adding more detail and capabilities to the settlement greenhouse farming.

Farming processes are just like manufacturing processes: they need inputs (crop seed, nutrients, water, co2) and produce outputs (more crop seeds, o2, food, other materials) and need fixed time (maybe dependent on temperature, light, other conditions) and need fixed work time (maybe modified by stress, skill, etc.) and need a specialized building where they can take place. 

A big step has been taken in 3.07 to improve the model of crop growth and eating on Mars. 

Currently, we have 50+ food-specific resources that are tracked by the Monitor Tool for each settlement. Since one settlement can have a surplus of, say Quinoa Sprout, They can be traded between settlements.

In crops.xml, we define each greenhouse crop with the following six characteristics: 
(1) growing-time: # of sols
(2) crop-category : crop type
(3) edible-biomass : in tonnes per hectare or gram per square meter per day
(4) edible-water-content : in proportion of 1 (1 is 100%)
(5) inedible-biomass : in tonnes per hectare
(6) daily-PAR : in mole per square meter per day

One could research in details of how the crops are grown in real greenhouses on Earth and pick out more interesting parameters for growing crops.

Currently, each crop will go through four standard phases: planting, germination, growing, and harvesting. One idea is implementing the full life-cycle for each crop type.

We could also expand how food resources could be used in manufacturing and construction. These might be bases for plastics production, shredded plant material for strengthening bricks, bamboo or wood for construction, etc.

We might want to include new types of fertilizer needed by crops in addition to waste water, such as nitrogen or potassium. These might be processed from mined natural salts.

Algae farming could be added to produce fuel or perform other chemical processes.

Small animals could be grown for food, such as small fish, shrimp, insects (mealworms, etc).

Feel free to add more ideas to this page here.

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