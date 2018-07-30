`Revised : 30 Jul 2018`

Prior to v3.07, there was one and only one edible `Amount Resource` that conveniently called `food`. 

Since then, we have added a variety of edible resources include all crop produce (such as `soy bean`) and their derived products (such as `soymilk`, `soybean oil`, `tofu`, `soy flour`, etc.) as defined in [resources.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/conf/resources.xml).

Also we introduced `Food Production Processes` for handling a variety of food resources and no doubt, a [Food Production Processes](https://github.com/mars-sim/mars-sim/tree/master/mars-sim-ui/src/main/resources/docs/help/food) is very similar to a `Manufacturing Process` in the concept of operation.

If a settlement has a surplus of a food resource, another settlement that has a demand for it but does NOT have enough will trade with this settlement. 

Some food resources can be utilized for making other Amount Resources needed in a settlement. For instance, `cane fiber` is a fiber processed from the crop `sugarcane`. We also have `fiber cloth` which is a cloth made from `soy fiber` and `cane fiber`.

We could definitely expand how others food resources could be utilized in manufacturing and construction and some might become the bases for plastics production, shredded plant material for strengthening bricks, bamboo or wood for construction, etc.

We might want to include different types of fertilizer suitable for different food crops.

Also, the idea of `algae farming` is frequently quoted in many journals dealing with living and thriving in a space colony. One may come up with an 'algae' model that produces fuel or perform other chemical processes.

In future, we may model the contribution of small animals such as fish, shrimp, insects (mealworms, etc) as food resources.

Currently, if you want to keep track of how much a food resource in available, open the `Food` tab in Monitor Tool and it will show the amount in kg for each settlement.

If you want to start or end a food production processes, open the `Food` tab of a settlement's window and choose an available food production process.

If you want to see the supply and demand of a particular food resource (which is considered an `Amount Resource`), open the `Goods` tab in Monitor Tool and it will show the Value Points (VP) of all resources.

## References :

1. NASA Advanced Life Support Baseline Values and Assumptions CR-2004-208941 http://ston.jsc.nasa.gov/collections/trs/_techrep/CR-2004-208941.pdf

2. Space Settlements: A Design Study 1975. http://settlement.arc.nasa.gov/75SummerStudy/5appendC.html
