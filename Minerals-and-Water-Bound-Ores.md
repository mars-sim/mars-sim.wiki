# Minerals and Water-Bound Ores
`Revised : 23 Sep 2026`

![Hellas Basin Area - an impact that accumulated various mineral deposits as this area was being cooled](https://github.com/mars-sim/mars-sim.github.io/blob/master/static/images/Hellas_basin_topo.jpg)

> The picture above shows the `Hellas Basin Area` - an impact crater that accumulates various mineral deposits as it was being cooled in last thousands of years.

## A. Introduction

Will Mars be the next frontier for planetary mining ? 

Mars contains ores very useful for potential colonists. 

For instance, ores could supply future colonists with chromium, iron, and titanium, etc. which are essential for building and maintaining a sustainable human settlement on the planet.

In long run, the success of the colony heavily depends on how well human make use of in-situ resources. 

## B. Martian Dichotomy

The topography of Mars shows a sharp contrast[<sup>1</sup>](#1) between the Southern and Northern hemispheres. 

The Northern one is about one third of the surface and mainly consists of plains, while the Southern one is made of mountains. 

The Southern hemisphere is heavily cratered, with craters exist in the lowlands. 

The two hemispheres differ in elevation by 1 to 3 km.

![Water Ocean in North Hemisphere](https://github.com/mars-sim/mars-sim.github.io/blob/master/images/water%20on%20north%20hemi%20Mars.png)

> Ocean in lowland North Hemisphere

## C. Ore Deposits

Recently, the Mars Express orbiter has detected enough water ice buried beneath the Red Planet's equator [<sup>5</sup>](#5)  to cover the entire planet in a shallow ocean if melted.

However, the thick deposits, extended 3.7km (2.3) miles underground, are topped by a crust of hardened ash and dry dust hundreds of meters thick.

The solar wind, a stream of charged particles emitted by the sun, is believed to have played a role in removing water from Mars. 

The recent discovery of Recurring Slope Lineae (RSL), dark streaks that appear on Martian slopes during warm seasons, has provided further evidence of water's presence on the planet. 

These streaks are thought to be formed by the flow of briny liquid water, which is a significant finding in understanding the planet’s hydrological history.

No doubt, being able to dig up ice represents the best way of acquiring water. However, obtaining these granular ices could be hard to achieve.

[Water Ice](https://github.com/mars-sim/mars-sim/wiki/Water-Ice) wiki will focus on discussing the rationale of understanding where to find this shallow underground water deposit that will greatly aid initial human settlements. 

On the other hand, water can be tied up in hydrated minerals in rock of the crust.

Thus, the poly-hydrated sulfate minerals or phyllo-silicate[<sup>4</sup>](#4) are potentially more readily available water resource and  a candidate for the extraction of water. 

> Note: see this recent [commit](https://github.com/mars-sim/mars-sim/commit/489f7e4c5343a8ec0aeaf501bb254ba063c6eb90#comments) regarding the improved mineral modeling.

### Types of regolith

Q : how do you collect these 3 special types of regolith ? 

A : The player may create an `Regolith Prospecting` Mission to collect these 3 types of regolith with various ore contents within them.

In mars-sim, there are 6 types of ores[<sup>2</sup>](#2) that can be recovered from regolith :

| Ore Deposits |
| --- |
| Allophane |
| Akaganeite |
| Basaltic |
| Bassanite |
| Gypsum |
| Smectite |

### Q2 : how do you derive ores from regolith ? 

mars-sim models the ore compositions of regolith based on the reference cases from a 2015 NASA's Mars Water ISRU Study[<sup>3</sup>](#3) as follows : 

| NASA Reference Case | mars-sim name | Deposit Type |
| --- | --- | --- |
| Case A | (Not modeled)| Granular Ice - in open pit or sub-surface|
| Case B | regolith-b | Poly-hydrated Sulfate |
| Case C | regolith-c | Clay: Phyllo-silicate minerals|
| Case D | regolith-d | Typical Regolith |

![A cross-sectional view of underground showing how regolith is related to basalt](https://github.com/mars-sim/mars-sim.github.io/blob/9fd3c6555d89670995f091f0f38c809a701842ff/images/basalt%20regolith.jpg)

> A cross-sectional view of underground showing how Regolith is related to Basalt

Ores can be obtained from each regolith type (in case B, C and D) as follows : 

| Percent | Case A | 
| --- | --- |
| 90% | Ice |
| 10% | entrained minerals, dissolved salts |

| Percent | Ore Deposits in Case B | 
| --- | --- |
| 40% | Gypsum |
| 3% | Allophane |
| 3% | Akaganeite | 
| 3% | Smectite |

| Percent | Ore Deposits in Case C | 
| --- | --- |
| 40% | Smectite | 
| 3% | Allophane | 
| 3% | Akaganeite |
| 3% | Bassanite |  

| Percent | Ore Deposits in Case D | 
| --- | --- |
| 23.5% | Basaltic | 
| 3% | Allophane |  
| 3% | Akaganeite | 
| 3% | Bassanite |
| 3% | Smectite |


## D. Mineral Concentrations 

It has been proposed that these lowlands could result from a single, giant impact.

The abundance of volcanic features together with widespread cratering are strong evidence for a variety of ores that will benefit future human settlements.

### Q1 : How does mars-sim handle the activity of the Martian mineral prospecting ? 

Currently, the player may create an `Exploration` Mission (also automatically generated by the settlement) and send a team of people on a rover (usually on an `Explorer Rover`) to explore the frontier and locate the mineral concentrations.

> Note: see [Missions](https://github.com/mars-sim/mars-sim/wiki/Missions) wiki for details on various types of missions.

Once the potential sites have been explored and the concentration percentage of the minerals have been determined, the player will need to create a `Mining` Mission to excavate the following 12 minerals : 

|  Minerals | Description |
| --- | --- |
| Chalcopyrite | A copper iron sulfide (CuFeS2) mineral that crystallizes in the tetragonal system |
| Goethite | An iron bearing oxyhydroxide mineral containing ferric iron. Found in soil and other low-temperature environments | 
| Hematite | The mineral form of iron(III) oxide (Fe2O3). Seen in abundance at Terra Meridiani near the equator at 0° longitude and the Aram Chaos site near the Valles Marineris, and Aureum Chaos | 
| Kamacite | An alloy of iron and nickel and has a metallic luster, is gray and has no clear cleavage although its crystal structure is isometric-hexoctahedral | 
| Magnesite | A magnesium carbonate mineral MgCO3. Mixed crystals of iron(II) carbonate and magnesite (mixed crystals known as ankerite) possess a layered structure. These magnesites often are cryptocrystalline and contain silica in the form of opal or chert. Manganese, cobalt and nickel may also occur in small amounts | 
| Magnetite | A rock mineral and one of the main iron ores, with the chemical formula Fe3O4. It is one of the oxides of iron, and is ferrimagnetic; it is attracted to a magnet and can be magnetized to become a permanent magnet itself | 
| Malachite | A copper carbonate hydroxide mineral Cu2CO3(OH)2. This opaque, green banded mineral crystallizes in the monoclinic crystal system, and most often forms botryoidal, fibrous, or stalagmitic masses, in fractures and spaces, deep underground, where the water table and hydrothermal fluids provide the means for chemical precipitation | 
| Olivine | A magnesium iron silicate (Mg2+, Fe2+)2SiO4. A type of nesosilicate or orthosilicate. Olivine incorporates only minor amounts of elements other than oxygen, silicon, magnesium and iron. Manganese and nickel commonly are the additional elements present in highest concentrations | 
| Plagioclase feldspar | Based on orbital spectroscopy (TES), CheMin in-situ data, and Martian meteorite analyses, Martian plagioclase is typically An₅₀–₆₀ (labradorite to bytownite), with some local variation | 
| Pyroxene | Pyroxenes are one of the three dominant silicate minerals on Mars (alongside plagioclase feldspar and olivine). Their abundance varies significantly by region and measurement method | 
| Taenite | A major constituent of iron meteorites. An alloy of iron and nickel. Its name is derived from the Greek meaning band or ribbon | 
| Sylvite | potassium chloride (KCl) in natural mineral form. It forms crystals in the isometric system very similar to normal rock salt, halite (NaCl). The two are, in fact, isomorphous. Sylvite is colorless to white with shades of yellow and red due to inclusions | 

The name, locale and frequency of these minerals may be found in [minerals.xml](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/resources/xml/minerals.xml).

The [MineralMapConfig](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/mars/MineralMapConfig.java) class is responsible for parsing minerals.xml into the core engine as soon as a new simulation is created. 

There are 3 major terrain descriptors or locale types where the mineral concentrations are found as follows : 

| # | Locale Type |
| --- | --- |
| 1 | Crater |
| 2 | Volcanic |
| 3 | Sedimentary |
| 4 | *Plutonic |
| 5 | *Tectonic |
| 6 | *Aeolian |

> Note: * Will be added in future

mars-sim creates a random list of coordinates where certain mineral groups or [mineral concentrations](https://github.com/mars-sim/mars-sim/blob/4e99e1911eff5e44fd877e328a0c7d3bf8ce1544/mars-sim-core/src/main/java/org/mars_sim/msp/core/mars/MineralConcentration.java#L7-L23) based on the terrain by creating the [RandomMineralMap](https://github.com/mars-sim/mars-sim/blob/master/mars-sim-core/src/main/java/org/mars_sim/msp/core/mars/RandomMineralMap.java) class.

![This color-coded elevation map of Mars’ equatorial region shows `Arcadia Planitia` at upper left, northwest of Olympus Mons and the Tharsis shield volcanoes (USGS)](https://github.com/mars-sim/mars-sim.github.io/blob/master/images/arcadia%20planitia.jpg)
> This color-coded elevation map of Mars’ equatorial region shows `Arcadia Planitia` at upper left, northwest of Olympus Mons and the Tharsis shield volcanoes (USGS).


## E. Summary

| Type of Mission | Resources | 
| --- | --- |
| Regolith Prospecting | 3 special types of regolith (6 ores) | 
| Exploration | Rock Samples |
| Mining | 10 types of Mineral Concentrations |
| Ice Prospecting | Ice |

Feel free to comment and provide feedback on threads [1](https://github.com/mars-sim/mars-sim/issues/154), [2](https://github.com/mars-sim/mars-sim/issues/234) for on-going discussions on how various minerals and water may be extracted on Mars.

## F. References

1. <a class="anchor" id="1">[Martian dichotomy](https://en.wikipedia.org/wiki/Martian_dichotomy)</a>.

2. <a class="anchor" id="2">[Ore Resources on Mars](https://en.wikipedia.org/wiki/Ore_resources_on_Mars) on Wikipedia</a>.

3. <a class="anchor" id="3">[2015 NASA's Mars Water ISRU Study](https://www.researchgate.net/publication/301614744_Mars_Water_In-Situ_Resource_Utilization_ISRU_Planning_M-WIP_Study)</a>.

4. <a class="anchor" id="4"> [Mars' Missing Water](https://www.physicsforums.com/threads/mars-missing-water.1001693/) at PhysicsForum</a>.

5. <a class="anchor" id="5"> [Water ice buried at Mars' equator is over 2 miles thick](https://www.space.com/mars-water-ice-equator-frozen-ocean) at space.com</a>.



