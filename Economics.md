# Economics
`Revised : 10 Jun 2024`

Martian settlements are blessed with productive resources--labor and managerial talent, tools and machinery, land and mineral deposits--which are used to produce goods and services. 

Settlers strive to make good use of all resources as efficiently as possible. How and what they choose to produce and offer is the very core of economics.

First, the exchange of goods and services in mars-sim is based on the `Value Point (VP)` system developed in-house. 

To know what VP does, let's first take a look at what a Good is in mars-sim. 

### A. Goods
As of build 5124, there is a total of 379 Goods and are classified into 5 categories as follows : 

| Categories of Goods | Quantity |
| --- | --- |
| Amount Resource | 232 |
| Item Resource (Part) | 143 |
| Equipment | 1 |
| Container | 5 |
| Vehicle | 4 |
| **TOTAL** | 385 |

Among them, there is a total of 121 food resources (edible resources).

A Good is an item that is available for trading between settlements and each Good has a VP associated with it and VP changes over time, depending on the supply and demand of this Good.

VP is an index for measuring what the inhabitants of a settlement wants and values - what their demand is vs. their supply. It incorporates forecasts for future needs.  

It's an important part of the AI to help determine what they manufacture, construct, salvage, trade, what missions and tasks they will perform. 

### B. Supply and Demand
VP helps determine a settlement inhabitant's priorities, representing the value of something collectively to a settlement's inhabitants.  

Mathematically speaking, we define VP as 

`VP = Demand * modifier / Math.log(1 + supply) `

over a certain period of time.  

Demand for food, for example, might be the estimated amount (kg) of food needed by the settlement population for one Sol. 

The supply is how much (kg) food they have currently.  

The Good value of food helps determine how much pressure there is on inhabitants to focus on growing food and how much value they put on food when they trade with other settlements.

If food has a lot of value, there might be more demand to construct new greenhouses to produce food, and therefore more value on the construction materials to build those greenhouses.

Several times each sol, the [GoodsManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/com/mars_sim/core/goods/GoodsManager.java) in each settlement calculates and updates the VP of each Good.

### C. Trading
Since there is no standard currency established yet on Mars, what if a settlement has a high demand over an item that another settlement has a high supply on that item ? Here is where the idea of credit/debit in the form of VPs coming in. 

The [CreditManager](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/com/mars_sim/core/goods/CreditManager.java) keeps track of how traders negotiate trades with neighboring settlements and represent surplus/deficit based on the VPs of the resources in exchange that are computed for each trading session.

The Credit tab in the settlement info windows represents how much positive or negative trade credit (VPs) the settlement has with other surrounding settlements.  

Because a trade who barters negotiation rarely produces a perfect buy/sell trade balance, one settlement usually
offers a *IOU* credit while the other is indebted to a trade. 

The Credit tab shows the overall credit balance between two settlements. Positive points means credits. Negative points means debts. 

### D. Price 

Beginning r5092, we implemented a rudimentary form of *price* for each Good in mars-sim. 

Our approach to derive the price of a Good consists of

| # | Price of a Good |
| --- | --- | 
| 1 | Value Point (VP) of a Good|
| 2 | The Input Base Cost (IBC) of a Good |
| 3 | The Output Base Cost (OBC) of a Good |

The GoodsManager computes the price mathematically as the 

`P = modifier * (IBC + OBC )/ (fractional quantity or amount) `

We will further develop the concept of the price of Good and how it may be utilized for transactions between settlements.
