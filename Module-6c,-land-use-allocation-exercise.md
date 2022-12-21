[[images/academy.png]]

*learning objective: land-use exercise*

## Modelling the future of the Netherlands

Now you are familiar with the model it is time to bring this new-found knowledge into practice. You are provided with a fully functional copy of Land Use Scanner that already contains a basic reference to four 
socio-economic scenarios (see Appendix 2 for a description). Scenario-specific land-use claims have been added to the model and all available spatial datasets are included in the suitability maps. 
No weights have been added to these maps however. The land-use claims and suitability maps are combined in the allocation module and results are available from the Simulations container.

------------------------------------------------------------------------

It is your task to simulate the future of the Netherlands according to a specific scenario or policy alternative. For this assignment you are asked to either: 

1. simulate land-use patterns according to one of the four scenarios by selecting and weighing the various components of the
suitability maps in order to match the storylines of the scenarios; or 

2. optimise land-use patterns according to specific policy objectives by adjusting the suitability maps and possibly also the demand for land.

The two different assignments are described below.

------------------------------------------------------------------------

## Assignment 1. Simulate land use according to a scenario

To generate maps related to Dutch land use in 2040 in a specific scenario, we request you to do the following:

1.  All group-members should take a look at the list with available spatial data as included in Table 2 on page 13. A more detailed description of each data layer is included in Appendix 3. 
    In this table, indicate individually which themes are relevant for your specific scenario *in general* (for all land-use types) based on the  scenario descriptions included in Appendix 2. 
    Then select what spatial data sets can be used to represent a theme and specify the relevance of each dataset *for each individual land-use type* on a scale from 1 (minor importance) to 5 (extremely important).
    Non-relevant datasets should keep the value 0.
2.  Discuss the possibly conflicting views on the relevance of the spatial datasets in your group and decide upon a joint valuation of the components that make up your suitability maps.
3.  The next step is to actually adjust the suitability maps for all individual land-use types in your scenario. You can do this by changing the appropriate values in the scenario-script (e.g. A1.dms)
    in the text editor. As a start you can use the values that you agreed upon in the previous step. Keep in mind that the total suitability value of a land-use type reflects the net benefits of a certain location for that specific land-use type. 
    This should provide a rationale (as well as limits) for your range of suitability values. Keep the range between -20 and +40. Finally, save the script and re-start *Land Use Scanner*.
4.  Take a look at the resulting suitability maps per land-use function and discuss whether these are coherent with your initial thoughts on the scenario. Results can be analysed by comparing saved bitmaps and statistics of the situation before and after you change the script.
5.  Simulate future land use by running the appropriate simulation (e.g. Simulations  \> A1_GE). Check the resulting maps on consistency with the storylines of scenario, e.g. by making maps that depict dominant land use and the changes from current land use. Discuss which adjustments are needed.
6.  Adjust the suitability maps and rerun the model until the results correspond with your views on the scenario.
7.  Summarize the results by making characteristic maps of future land use. Make use of the possibilities for creating evaluation maps that describe dominant land use, the changes as compared to the current
    situation and impacts on natural areas and landscape values. You can export maps by right-clicking a layer to, for example, ArcGIS, to create more elaborate impact assessments and/or more refined maps.
8.  Prepare a Powerpoint-presentation of 10 minutes with your group in which you offer your selection of relevant maps. Discuss the results in terms of: the rationale for the weights you applied to the suitability data layers,
 their coherence with storylines, the validity of your results, possible shortcomings in the simulation process, and its general usefulness for policy-purposes.

## Assignment 2. Optimise land use according to a set of policy objectives

The *Land Use Scanner* model is also able to optimise land-use patterns according to specific, spatially explicit policy objectives (see, for example, Koomen et al., 2011). In this assignment you are asked to consider one of the following three different objectives:

1.  water management (protecting the hydrological cycle, land use follows hydrological conditions et cetera);
2.  safety and public health (limiting all kinds of risk to society); or 
3.  nature conservation (preserving biodiversity and strengthening the  nature network).

To optimise Dutch land use in 2040 according to one of these objectives you will start to work with the land demand following the A1_GE-scenario. 
This is an arbitrary choice as the policy objectives are not directly related to the scenario assumptions, but selecting the A1-scenario has the advantage that a substantial amount of land-use
change occurs making it easier to see the impact of your choices. One could argue that optimised land-use patterns according to this scenario prepare policy makers for worst case conditions: you try to meet specific objectives under conditions of substantial urban growth.

We ask you to follow the steps below:

1.  All group-members should take a look at the list with available spatial data as included in Table 2 on page 13. A more detailed description of each data layer is included in Appendix 3. Define for yourself what you consider to be important *spatially explicit*
    policy measures to improve land-use patterns according to the general objective of your choice. Then select what spatial data sets can be used to put your specific policy objective interpretation into practice. 
    In Table 2, specify the relevance of each dataset *for each individual land-use type* on a scale from 1 (minor importance) to 5 (extremely important). Note that the data-layers that are important for a policy alternative in general are not
    necessarily relevant for all individual land-use types. Some data-layers will be important for urban functions others for nature etcetera. Non-relevant datasets should keep the value 0.
2.  Discuss the possibly conflicting views on the relevance of the spatial datasets in your group and decide upon a joint valuation of the components that make up your suitability maps.
3.  The next step is to actually adjust the suitability maps for all individual land-use types in your policy alternative. You can do this by changing the appropriate values in the scenario-script (i.e.  A1.dms) in the text editor. 
    As a start you can use the values that you agreed upon in the previous step. Keep the range of your total suitability value between -20 and +40. Finally, save the script and re-start *Land Use Scanner*.
4.  Take a look at the resulting suitability maps per land-use function and discuss whether these are coherent with your initial thoughts on the policy objective. Results can be analysed by comparing saved bitmaps and statistics of the situation before and after you change the script.
5.  Simulate future land use by running the appropriate simulation (i.e. Simulations \> A1_GE). Check the resulting maps on consistency with the policy objectives, e.g. by making maps that depict dominant land use and the changes from the current land use. Discuss which adjustments are needed.
6.  Adjust the suitability maps and rerun the model until the results correspond with your views on the policy objective.
7.  In order to meet your policy objectives you can also consider the implementation of policy measures that change the demand for land (e.g. limit the amount of urban land by prescribing higher building
    densities, or expand the demand for nature by launching a more ambitious nature development programme). Discuss such options in your group and decide upon a justifiable change in demand. 
    You can implement the changed demand in the csv-files in ..\ProjDir\LUS_500m_dec2015\data\Scenarioclaims\\. For each land-use type the amount of additional land that will be added to 2010 land use per region and per scenario is specified here. Note You may
    ignore the Current-scenario. You can type the changed demand directly in the file in a text editor, or open the csv-file in Excel and make your changes there. Note Make sure you change figures in the A1 columns as this is the base-scenario you use in your optimisation.
8.  Once you have changed the demand you can rerun the simulation (after re-opening *Land Use Scanner*) and discuss whether the results match your expectations.
9.  Summarize the results by making characteristic maps of future land use. Make use of the possibilities for creating evaluation maps that describe dominant land use, the changes as compared to the current situation and impacts on natural areas and landscape values. 
    You can export maps to, for example, ArcGIS, to create more elaborate impact assessments and/or more refined maps.
10. Prepare a Powerpoint-presentation of 10 minutes with your group in which you offer your selection of relevant maps. Discuss the results in terms of: the rationale for the weights you applied to the suitability data layers, their coherence with the policy objectives,
    the validity of your results, possible shortcomings in the simulation process, and its general usefulness for policy-purposes.

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td><p><strong>Values in scenario script</strong></p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Main group / Theme</p></td>
<td><p>Data layer</p></td>
<td><p><strong>Residential</strong></p></td>
<td><p><strong>Industrial</strong></p></td>
<td><p><strong>Recreation</strong></p></td>
<td><p><strong>Nature</strong></p></td>
<td><p><strong>Agriculture</strong></p></td>
</tr>
<tr class="odd">
<td><p><strong>Policy Maps</strong></p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Spatial Plans</p></td>
<td><p>Residential</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Industrial</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Recreation</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>NatureLandscape</p></td>
<td><p>BirdHabitat</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Net EHS03</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Water</p></td>
<td><p>Intake reservoir</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Disaster retention</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Space for rivers</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Groundwater protection</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Groundwater intrusion</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Thematic maps</strong></p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Residential</p></td>
<td><p>UrbanAttractiveness</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>AttractiveSurroundings</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Accessibility</p></td>
<td><p>Dist mainports</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Dist TrainStation</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Dist HighwayEntry</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Dist 100000 inh</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Dist 100000 jobs</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Noise</p></td>
<td><p>Perc opp > 50dba</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>NatureLandscape</p></td>
<td><p>Landscape quality4K</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Landscape experience</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Altitude</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>Safety</p></td>
<td><p>Flood water depth</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Earthquakes</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td><p>Dangerous sites</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Dangerous transport</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p><strong>Distance decay</strong></p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><p>LandUse2000</p></td>
<td><p>Amount of specific</p>
<p>land-use types in range</p>
<p>of 1, 5, 25 or 50 km</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><p>PolicyMaps</p></td>
<td><p>Amount of BirdHabitat</p>
<p>area within 1km</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td><p>Amount of net EHS03</p>
<p>area within 1km</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

*Note Building lots supply ready-to-build land to urban types of use. Since it only supplies land and no new building lots are created in simulation, the total area of this land-use type will decrease to around 0 hectares in most scenarios. In scenarios with limited demand for new
developments building lots may remain vacant at their current locations. Therefore, you do not need to fill in suitability values for building lots.*

[Module 6: Appendix 1 - Land Use Scanner
Background](Module_6:_Appendix_1_-_Land_Use_Scanner_Background "wikilink")

[Module 6: Appendix 2 - Description of the four
scenarios](Module_6:_Appendix_2_-_Description_of_the_four_scenarios "wikilink")

------------------------------------------------------------------------


