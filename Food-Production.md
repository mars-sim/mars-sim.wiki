`Revised : 28 Nov 2019`

Prior to v3.07, there was one and only one edible `Amount Resource` that conveniently called *food*. 

### Edible resources

Since then, we have added a variety of edible resources, including all crop produce (such as `soy bean`) and their derived products (such as `soymilk`, `soybean oil`, `tofu`, `soy flour`, etc.) as defined in [resources.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/conf/resources.xml).


### What is a process 

A [Food Production Process](https://github.com/mars-sim/mars-sim/tree/master/mars-sim-ui/src/main/resources/docs/help/food) takes some inputs of resources and gives some outputs of food resources.

No doubt, it is very similar to a `Manufacturing Process` in the concept of operation.

If a settlement has a surplus of a food resource, another settlement that has a demand for it but does NOT have enough will trade with this settlement. 


### Resources that make other resources

Some food resources can be utilized for creating other Amount Resource or Item Resource (or Part). For instance, `cane fiber` is a fiber processed from the crop `sugarcane`. We also have `fiber cloth` which is a cloth made from `soy fiber` and `cane fiber`.

We could definitely expand how others food resources could be utilized in manufacturing and construction as some might become the bases for plastics production, shredded plant material for strengthening bricks, bamboo or wood for construction, etc.

We might include different types of fertilizer suitable for different food crops.


### Tool for inspecting food resources

Currently, if you want to keep track of how much a food resource in available, open the `Food` tab in `Monitor Tool` and it will show the amount in kg for each settlement.

If you want to start or end a food production process, open the `Food` tab of a settlement's window and choose that food production process.

If you want to see the supply and demand of a particular food resource, open the `Goods` tab in Monitor Tool and it will show the Value Points (VP) of all resources.

### Dessert

As of build 5184, the following 8 types of food items are considered "desserts" :

| Dessert |
|--|
| sesame milk |
| soymilk|
| sugarcane juice | 
| cranberry juice | 
| strawberry | 
| granola bar | 
| blueberry muffin |

### Future : algae and animals

In future, we may model the contribution of small animals such as fish, shrimp, insects (mealworms, etc) as food resources.

Also, we notice the idea of *algae farming* has been frequently quoted in many journal papers dealing with living and thriving in a space colony. 

One day, we may code how 'algae' grows and produces fuel or performs other chemical processes that benefit the colonists.


## References :

1. NASA Advanced Life Support Baseline Values and Assumptions CR-2004-208941 http://ston.jsc.nasa.gov/collections/trs/_techrep/CR-2004-208941.pdf

2. Space Settlements: A Design Study 1975. http://settlement.arc.nasa.gov/75SummerStudy/5appendC.html
