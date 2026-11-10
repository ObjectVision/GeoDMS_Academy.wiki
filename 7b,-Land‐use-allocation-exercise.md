![](images/academy.png)

*learning objective: land-use exercise*

## Modelling the future of the Netherlands

Now that you are familiar with the model, it is time to bring this knowledge into practice. You are provided with a fully functional copy of the Land Use Scanner that already contains a basic reference to four socio-economic scenarios (see [[Appendix 7II|Appendix 7II, Description of the four scenarios]] for a description). Scenario-specific land-use claims have been added to the model, and all available spatial datasets are included in the suitability maps. No weights have been added to these maps, however. The land-use claims and suitability maps are combined in the allocation module, and results are available from the Simulations container. A fifth simulation, A1_GE_Policy, is a copy of A1_GE with the same claims (the columns A1_Policy_&lt;year&gt; in the claims file) and the same suitability script (A1_Policy.dms). You can use it for a policy variant of A1, for example in Assignment 3, and compare the two with Results > Continuous > Evaluation > Local > DifferenceMaps_between_scenarios.

------------------------------------------------------------------------

## Assignment 1. Exploring suitability factors

To generate maps related to Dutch land use in 2050 in a specific scenario, we request you do the following:

1. Discuss within your group what suitability factors are important to you. How should the country look in the future? What factors could play a role? Does it have a positive or negative effect on the suitability?
2. The next step is adjusting the suitability maps for all land-use types in your scenario. You can do this by changing the appropriate values in the scenario script (e.g. A1.dms) in the text editor. As a start, you can use the values you agreed upon in the previous step. Keep in mind that the total suitability value of a land-use type reflects the net benefits of a certain location for that specific land-use type. This should provide a rationale (as well as limits) for your range of suitability values. Keep the range between -20 and +40. Finally, save the script and re-start *Land Use Scanner*.
3. Look at the resulting suitability maps per land-use function and discuss whether these are coherent with your initial thoughts on the scenario. Results can be analysed by comparing saved bitmaps and statistics of the situation before and after you change the script.
4. Simulate future land use by running the appropriate simulation (e.g. Simulations > A1_GE). Check the resulting maps on consistency with the storylines of the scenario, e.g. by making maps that depict dominant land use and the changes from current land use. Discuss which adjustments are needed.
5. Adjust the suitability maps and rerun the model until the results correspond with your views on the scenario.
6. Summarize the results by making characteristic maps of future land use. Make use of the possibilities for creating evaluation maps that describe dominant land use, the changes compared to the current situation and impacts on natural areas and landscape values. You can export maps by right-clicking a layer and use them in, for example, ArcGIS to create more elaborate impact assessments and/or more refined maps.

## Assignment 2. Adjusting claims

Now that you understand the impact of suitability factors, it is time to look into the effect of regional demand (or claims) on the outcome. The claims are in the Excel file ...\lus_demo\data\Scenarioclaims\LUS_demo_additionalclaims.xlsx, with a sheet per land-use type. The sheet Years gives the base year of the claims (2022, the year of the land-use map) and the claim years (2030, 2040 and 2050). Each land-use sheet gives per province the additional hectares since the base year for each scenario and claim year, cumulative, in columns named &lt;scenario&gt;_&lt;year&gt;. The model takes the claim in the simulation year (2050) minus the claim in the start year (2022) and adds up the provinces to the three claim regions (Randstad, intermediate zone and peripheral zone) in which it allocates. The sheet Residential starts like this (hectares, rounded; not all columns shown):

|prvnr|Province|A1_2030|A1_2040|A1_2050|A2_2050|B1_2050|B2_2050|
|-|-|-|-|-|-|-|-|
|1|Groningen|569|1280|1686|510|938|384|
|2|Friesland|665|1497|2281|995|1269|751|
|3|Drenthe|597|1343|1957|686|1089|518|
|4|Overijssel|1134|2552|4130|1136|2298|856|
|5|Gelderland|2136|4806|9098|1272|5062|959|
|6|Utrecht|1483|3336|6898|839|3838|632|
|7|Noord-Holland|2172|4887|7880|1393|4384|1050|
|8|Zuid-Holland|3102|6979|13443|2283|7479|1722|
|9|Zeeland|260|586|866|393|482|297|
|10|Noord-Brabant|3210|7222|11541|1673|6421|1262|
|11|Limburg|597|1343|1713|429|953|324|
|12|Flevoland|1435|3228|5257|1007|2925|760|

The sheet Agriculture is not filled in by hand: it takes the rest, so that the claims of each province add up to 0. If you change a claim in another sheet, agriculture adjusts itself. The sheet Explanation describes how the claims were derived.

1. Save the predominant land-use map to, for example, a Word document. Then change a claim for a province in a scenario, save the Excel file, reopen the configuration (ALT+R) and run again. What are the impacts?
2. Optional: set ModelYear in demo.dms (ModelParameters/Advanced) to 2030 or 2040, or set RegioUnit_str to 'Provincie' to allocate per province, and compare the results.

## Assignment 3. Using restriction layers as suitability factors

Now that you understand the interplay of suitability and regional demand, we can think more in terms of policy analysis. An increasingly important factor in residential development in the Netherlands is climate adaptation. So, we want to investigate the impact of a policy measure, such as not building on too wet, too weak, or too subsidence-prone soils, or in flood-prone areas.

The model already contains the grid layers we need for this:

- The soil layers (read from TooWetSoil.tif, TooWeakSoil.tif and TooSubsidenceProneSoil.tif in ...\lus_demo\data\Current_situation\Thematic_maps\NatureLandscape) are configured as the attributes *IsWetSoil*, *IsWeakSoil* and *IsSubsidenceProne* in /Current_Situation/Thematic_maps/NatureLandscape. They come from the maps of the Deltares essay Op Waterbasis (2021). *IsWetSoil* shows where the mean highest groundwater level is less than 30 cm below the surface in the climate of 2085 (Deltascenario Stoom), so it is a projection rather than the current situation. *IsWeakSoil* shows peaty, weak soils and *IsSubsidenceProne* soils prone to subsidence of 10 cm or more in the coming decades.
- The flood danger layers (read from WaterDepth_cm.tif and FloodHazardZones_100m.tif in ...\lus_demo\data\Current_situation\Thematic_maps\Safety) are configured as *floodWaterdepth*, *FloodHazardZones* and *HasFloodHazard* in /Current_Situation/Thematic_maps/Safety.

1. First, inspect these layers in the TreeView and view them on the map. What value type do these layers have? How can you discern that? Hint: look at the detail pages in the GeoDMS GUI, or find the attribute declarations in ...\lus_demo\cfg\demo\Current_situation\thematic_maps.dms.
2. Now how to use these data sets? They are already present as suitability factors in the scenario scripts (e.g. /Scenario_Components/Local_Suitability/A1_GE/residential in A1.dms), but with a weight of 0.0 [Eur_M2], so they currently have no effect at all. For example:
   ```
   -  0.0 [Eur_M2] * NatureLandscape/IsWetSoil[Float32]
   ```
   Implement the policy measure by giving these factors a clearly negative weight for the urban land-use types. What value should you give them? And should a yes/no layer such as *IsWetSoil* get the same weight as a rescaled continuous one such as *floodWaterdepth*?
3. Now, determine the impact of this policy measure by rerunning the simulation and comparing the results before and after the change. Hint: look here /Simulations/A1_GE/Results/Continuous/Evaluation/Floodrisk/Result/LU_Damage.

## Assignment 4. Add your own additional suitability factor

Maybe you can think of other suitability factors that might be relevant. Find a dataset, maybe manipulate it, and add it. 
For example, maybe add a distance map to a buffered road network.

------------------------------------------------------------------------

Go to **previous** module: [[7a, Getting started]]

Go to **next** page: [[Appendix 7I, Land Use Scanner Background]]


