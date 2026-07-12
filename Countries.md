# Countries
`Revised : 12 Jul 2026`

In mars-sim, a person may have a *country of origin* from any one of the 58 countries as it is expected that the first wave of colonization of Mars will be fueled by nation states that are able to sponsor such an undertaking.

In v3.9.0, there is a total of 19 possible authorities or sponsors that may fund a settlement on Mars: 14 space agencies, 2 corporations, 2 blocs, and 1 grassroot non-profit organization as follows : 

14 Space Agencies in v4.0,
| # | Country | Space Agency |
| - | --- | --- |
| 1 | Brazil | Agencia Espacial Brasileira (AEB) |
| 2 | Italy | Agenzia Spaziale Italiana (ASI) |
| 3 | China | China National Space Administration (CNSA) |
| 4 | Canada | Canadian Space Agency (CSA) |
| 5 | Germany | Deutsches Zentrum für Luft- und Raumfahrt (DLR) |
| 6 | Japan | Japan Aerospace Exploration Agency (JAXA) |
| 7 | India | Indian Space Research Organisation (ISRO) |
| 8 | South Korea | Korea Aerospace Administration (KASA) |
| 9 | United States | National Aeronautics and Space Administration (NASA) |
| 10 | Russia | Roscosmos (RKA) |
| 11 | Saudi Arabia | Saudi Space Agency (SSA) |
| 12 | Taiwan | Taiwan Space Agency (TASA) |
| 13 | United Arab Emirates | United Arab Emirates Space Agency (UAESA) |
| 14 | United Kingdom | United Kingdom Space Agency (UKSA) |

Not in v4.0,
| # | Country | Space Agency|
| - | --- | --- |
| 1 | Algeria | Algerian Space Agency (ASAL) |
| 2 | Angola | National Space Program Office (GGPEN) |
| 3 | Argentina | Comisión Nacional de Actividades Espaciales / National Commission on Space Activites (CONAE) |
| 4 | Australia | Australian Space Agency |
| 5 | Azerbaijan | Space Agency of the Republic of Azerbaijan (Azercosmos) |
| 6 | Bahrain | Bahrain National Space Science Agency |
| 7 | Brazil | Agencia Espacial Brasileira (AEB) |
| 8 | Egypt | Egyptian Space Agency (EgSA) |
| 9 | Indonesia | National Institute of Aeronautics and Space (LAPAN) |
| 10 | Iran | Iranian Space Agency |
| 11 | Israel | Israel Space Agency (ISA) |
| 12 | Kenya | Kenya Space Agency (KENSA) |
| 13 | Mexico | Mexican Space Agency (AEM) |
| 14 | New Zealand | New Zealand Space Agency (NZSA) |
| 15 | Pakistan | Pakistan Space and Upper Atmosphere Research Commission (SUPARCO) |
| 16 | Peru | Space Agency Of Peru (CONIDA) |
| 17 | Philippines | Philippine Space Agency (PhilSA) |
| 18 | Türkiye | Turkish Space Agency |
| 19 | Ukraine | The State Space Agency of Ukraine (SSAU) |
| 20 | Venezuela | Agencia Bolivariana para Actividades Espaciales |
| 21 | Zimbabwe | Zimbabwe National Geospatial and Space Agency (ZINGSA)


Currently in v4.0,
| # | Country | 
| - | --- |
| 1 | Brazil | 
| 2 | Canada | 
| 3 | China | 
| 4 | India | 
| 5 | Japan | 
| 6 | Russia | 
| 7 | Saudi Arabia | 
| 8 | South Korea | 
| 9 | Taiwan | 
| 10 | United Arab Emirates | 
| 11 | United Kingdom | 
| 12 | United States | 


Currently within ESA in v4.0,
| # | European Country | 
| - | --- |
| 1 | Austria | 
| 2 | Belgium | 
| 3 | Czech Republic | 
| 4 | Cyprus |
| 5 | Denmark | 
| 6 | Estonia | 
| 7 | Finland |
| 8 | France |
| 9 | Germany |
| 10 | Greece |
| 11 | Hungary |		
| 12 | Ireland |
| 13 | Italy |
| 14 | Luxembourg |
| 15 | Netherlands |
| 16 | Norway** |		
| 17 | Malta (Not yet added) |
| 18 | Poland |
| 19 | Portugal |
| 20 | Romania |
| 21 | Spain |
| 22 | Slovakia (Not yet added) |
| 23 | Slovenia (Not yet added) |
| 24 | Sweden |		
| 25 | Switzerland** |
| 26 | United Kingdom** |	
		

> [!NOTE] 
> See this [article](http://blogs.esa.int/janwoerner/2019/03/03/future-of-europe-in-space/) in discussing how the institutional links between ESA and EU countries would work in building a coherent European space policy.

> [!NOTE]  
> ESA is not a European Union agency, but a much older independent agency. The associated countries only cooperate with the ESA Education office, like, in the MSP case, science projects. 
>
> Switzerland, Norway and UK are NOT EU countries but are a members of ESA. 
> Croatia, Cyprus and Malta are EU countries, but not members of ESA.
> Latvia, Lithuania and Slovakia are EU countries, but only have a associated state with ESA.
> Canada is associated with ESA, without even being in Europe.
>
> There are also small space-related agencies with in Europe, that are not shared by all EU members, like METEOSAT.

> [!NOTE]  
> The EU also maintains its own spaceflight program independent of ESA. 


| # | Country | Bloc / Partnership|
| - | --- | --- |
| 1 | Austria, Belgium, Czech Republic, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Luxembourg, The Netherlands, Norway, Poland, Portugal, Romania, Slovenia, Spain, Sweden, Switzerland, United Kingdom| European Space Agency (ESA) |
| 2 | Austria, Belgium, Czech Republic, Cyprus, Denmark, Estonia, Finland, France, Germany, Greece, Hungary, Ireland, Italy, Luxembourg, The Netherlands, Norway, Poland, Portugal, Romania, Slovakia, Slovenia, Spain, Sweden | European Union (EU) / European Union Agency for the Space Programme (EUSPA) 
| 3 | China, Taiwan, Russia, United Arab Emirates | International Space Research Alliance (ISRA)* |
| 4 | ? | Asia Pacific Space Cooperation Organization (APSCO) |

> [!NOTE]
> International Space Research Alliance (ISRA) is a fictitious partnership that evolves from the present day [International Lunar Research Station](https://en.wikipedia.org/wiki/International_Lunar_Research_Station) (ILRS).

| # | Country | Grassroot Organization|
| - | --- | --- |
| 1 | Any* | Mars Society (MS) |

> [!NOTE]
> Mars Society accepts the application of settlers from any countries.

| # | Country | Authority / Corporation|
| - | --- | --- |
| 1 | United States | Space Exploration Technologies Corporation (SpaceX) |
| 2 | United States | Blue Origin (BO) |

There is a total of 37 settlement templates to choose from given sponsors (or authorities). Each nation has one or more settlement templates, each defining a certain phase development of the settlement. 

Moreover, each country also has predefined first and last naming convention for their settlers, as well as a list of custom or common names for settlements and vehicles.

Also, each sponsor has its own mission agendas, objectives, findings and data rights as found in [governance.xml](mars-sim-core/src/main/resources/xml/governance.xml).


