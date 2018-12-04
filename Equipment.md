# Equipment
`Revised : 03 Dec 2018`

An equipment is an useful piece of item that is either a complex piece of machinery or a container that houses other small part or item resource. 

There is 5 different types of Containers in mars-sim : 

| Container Type |
| --- |
| Bag |
| Barrel |
| GasCanister |
| LargeBag |
| SpecimenContainer |

They implements the [Container](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/equipment/Container.java) class, as well as extending [Equipment](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/equipment/Equipment.java) class. 

| Equipment Type |
| --- |
| Bag |
| Barrel |
| [EVASuit](https://github.com/mars-sim/mars-sim/wiki/EVA-Suit) |
| GasCanister |
| LargeBag |
| SpecimenContainer |
| BuildingKit* |
| Robot** |

> Note*: BuildingKit is the latest addition and is NOT being used yet.

> Note**: Robot is considered an Equipment and more modeling will be added in future.


