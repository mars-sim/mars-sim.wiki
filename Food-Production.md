`Revised : 30 Jul 2018`

Prior to v3.07, there is only one edible `Amount Resource` that conveniently called `food`. 

Since then, we have added a variety of edible resources include all crop produce and their derived products, totaling 50+ food specific resources as defined in [resources.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/conf/resources.xml).

And we introduced `Food Production Processes` for handling a variety of food resources. 

No doubt, a [Food Production Processes](https://github.com/mars-sim/mars-sim/tree/master/mars-sim-ui/src/main/resources/docs/help/food) is very similar to a `Manufacturing Process` in the concept of operation.

If a settlement has a surplus of a food resource such as `Quinoa Sprout`, another settlement that has a demand on it but does NOT have enough will trade with this settlement. 

We could further expand how food resources could be utilized in manufacturing and construction. 

Some might become the bases for plastics production, shredded plant material for strengthening bricks, bamboo or wood for construction, etc.

We might want to include different types of fertilizer suitable for different food crops.

Algae farming could be added to produce fuel or perform other chemical processes.

In future, we may model small animals such as fish, shrimp, insects (mealworms, etc) to be grown as food resources.

In terms of the user interface, to start or end a food production processes, open the `Food` tab of a settlement's window and choose an available food production process.

To keep track of how much a food resource in available, open the `Food` tab in Monitor Tool and it will show the amount in kg for each settlement.

One the other hand, if you want to see the supply and demand of a particular food resource (which is considered an `Amount Resource`), open the `Goods` tab in Monitor Tool and it will show the Value Points (VP) of all resources.

Feel free to add more ideas to this page here.

## References :

1. NASA Advanced Life Support Baseline Values and Assumptions CR-2004-208941 http://ston.jsc.nasa.gov/collections/trs/_techrep/CR-2004-208941.pdf

2. Space Settlements: A Design Study 1975. http://settlement.arc.nasa.gov/75SummerStudy/5appendC.html
