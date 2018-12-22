# Economics
`Revised : 22 Dec 2018`

mars-sim uses an economics model based on the `Value Point`(VP) developed in-house. 

To know what VP does, let's first take a look at what a `good` is in mars-sim. 

### Goods
There are 4 types of `goods` 

| Types |
| --- |
| Amount Resource |
| Item Resource |
| Equipment |
| Vehicle |

A `good` is a item that is available for trading between settlements and each `good` has a VP associated with it and VP changes over time, depending on the supply and demand of this `good`.

On the other hand, Value points is a way of measuring what the inhabitants of a settlement wants and values - what their demand is vs their supply.  

It's an important part of the AI as it helps determine what they manufacture, construct, salvage, trade, what missions and even some tasks they perform.  

### Supply and Demand
Value points basically help determine a settlement inhabitant's priorities, representing the value of something collectively to a settlement's inhabitants.  VP is represented mathematically by `(demand / supply)` within a certain period of time.  

Demand for food, for example, might be the estimated amount (kg) of food needed by the settlement population for one Sol.  
The supply is how much (kg) food they have currently.  

The good value of food helps determine how much pressure there is on inhabitants to focus on growing food and how
much value they put on food when they trade with other settlements.

If food has a lot of value, there might be more demand to construct new greenhouses to produce food, and therefore more value on the construction materials to build those greenhouses.

Several times each sol, the [GoodsManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/goods/GoodsManager.java) in each settlement calculates and updates the VP of each good.

## Trading
Since there is no standard currency established yet on Mars, what if a settlement has a high demand over an item that another settlement has high supply on that item ? Here is where the idea of trading comes in. 

The [CreditManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/structure/goods/CreditManager.java) keeps track of how traders negotiate trades with neighboring settlements and the surplus/deficit based on the VPs of the resources in exchange computed in each trading session.

The Credit tab in the settlement info windows represents how much positive or negative trade credit (VP's) the settlement has with other surrounding settlements.  

Because a trade barter negotiation rarely produces a perfect buy/sell trade balance, one settlement usually
offers "IOU" credits. The Credit tab shows the overall credit balance between two settlements.