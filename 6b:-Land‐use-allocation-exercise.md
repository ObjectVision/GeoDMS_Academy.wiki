[[images/academy.png]]

*learning objective: land-use exercise*


ideas:
- eerst spelen met suitability
- claims aanpassen
- peat toevoegen
- overstromingsrisico's verschillen
- In tweetallen: vrije keuze extra geschiktheidsfactor toeveogen. Bijv, buffer om wegen.


## Modelling the future of the Netherlands

Now that you are familiar with the model, it is time to bring this knowledge into practice. You are provided with a fully functional copy of the Land Use Scanner that already contains a basic reference to four socio-economic scenarios (see Appendix 2 for a description). Scenario-specific land-use claims have been added to the model, and all available spatial datasets are included in the suitability maps. No weights have been added to these maps, however. The land-use claims and suitability maps are combined in the allocation module, and results are available from the Simulations container.

------------------------------------------------------------------------

It is your task to simulate the future of the Netherlands according to a specific scenario or policy alternative. For this assignment, you are asked to either: 

1. simulate land-use patterns according to one of the four scenarios by selecting and weighing the various components of the
suitability maps in order to match the storylines of the scenarios or 
2. optimise land-use patterns according to specific policy objectives by adjusting the suitability maps and possibly the demand for land.

The two different assignments are described below.

------------------------------------------------------------------------

## Assignment 1. Exploring suitability factors

To generate maps related to Dutch land use in 2040 in a specific scenario, we request you do the following:

1. All group members should take a look at the list with available spatial data as included in Table 2 on page 13. A more detailed description of each data layer is included in Appendix 3. In this table, indicate which themes are relevant for your specific scenario *, in general,* (for all land-use types) based on the scenario descriptions in Appendix 2. Then, select what spatial data sets can represent a theme and specify the relevance of each dataset *for each land-use type* on a scale from 1 (minor importance) to 5 (extremely important). Non-relevant datasets should keep the value 0.
2. Discuss the possibly conflicting views on the relevance of the spatial datasets in your group and decide upon a joint valuation of the components that make up your suitability maps.
3. The next step is adjusting the suitability maps for all land-use types in your scenario. You can do this by changing the appropriate values in the scenario script (e.g. A1.dms) in the text editor. As a start, you can use the values you agreed upon in the previous step. Keep in mind that the total suitability value of a land-use type reflects the net benefits of a certain location for that specific land-use type. This should provide a rationale (as well as limits) for your range of suitability values. Keep the range between -20 and +40. Finally, save the script and re-start *Land Use Scanner*.
4. Look at the resulting suitability maps per land-use function and discuss whether these are coherent with your initial thoughts on the scenario. Results can be analysed by comparing saved bitmaps and statistics of the situation before and after you change the script.
5. Simulate future land use by running the appropriate simulation (e.g. Simulations \> A1_GE). Check the resulting maps on consistency with the storylines of the scenario, e.g. by making maps that depict dominant land use and the changes from current land use. Discuss which adjustments are needed.
6.  Adjust the suitability maps and rerun the model until the results correspond with your views on the scenario.
7.  Summarize the results by making characteristic maps of future land use. Make use of the possibilities for creating evaluation maps that describe dominant land use, the changes compared to the current situation and impacts on natural areas and landscape values. You can export maps by right-clicking a layer to, for example, ArcGIS to create more elaborate impact assessments and/or more refined maps.
8.  Prepare a PowerPoint presentation of 10 minutes with your group in which you offer your selection of relevant maps. Discuss the results in terms of the rationale for the weights you applied to the suitability data layers, their coherence with storylines, the validity of your results, possible shortcomings in the simulation process, and their general usefulness for policy purposes.



------------------------------------------------------------------------

Go to **previous** module: [[Module 6b, Getting to know the Land Use Scanner]]

Go to **next** page: [[Appendix 6I, Land Use Scanner Background]]


