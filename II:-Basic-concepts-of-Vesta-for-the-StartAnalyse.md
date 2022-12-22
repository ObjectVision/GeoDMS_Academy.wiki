
[[images/Aca_vesta.png]]

## introduction

The
['Startanalyse'](https://www.pbl.nl/publicaties/startanalyse-aardgasvrije-buurten-2020) calculates and presents the national costs of five strategies to heat buildings without the use of natural gas. 
It is an important instrument in the energy transition in the Netherlands.

The results are calculated with the [Vesta model](https://www.pbl.nl/modellen/vesta), implemented in the [GeoDMS.](GeoDMS "wikilink")

In this module you will learn how to install the model, understand the basic components and how to make small adjustments to the model. 
We advice to first finish the modules 0, 1 and 2 of the [GeoDMS Academy](Home "wikilink") before starting this module.

## install Vesta

Perform the following steps to make the Vesta model run on your local
machine:

1.  Install a recent version of the [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink") software from the [Software Setup](https://github.com/ObjectVision/GeoDMS/wiki/GeoDms_Setups "wikilink") page, we tested  this module with version 7.311.
2.  Download the model from: [<https://github.com/RuudvandenWijngaart/VestaDV>](https://github.com/RuudvandenWijngaart/VestaDV). If your use GIT, you can make a GIT clone of the project. If not, you can also download the project as a zip file. 
    Activate the green Code button and select the option: *Download ZIP*. Unzip the downloaded project on your local machine to a project folder, e.g. *D:\prj\Vesta*.
3.  Download the SourceData. The whole dataset can be downloaded from: <https://dataportaal.pbl.nl/downloads/VESTA/>. For this module we make a small dataset available to get you acquainted with the model, 
 the calculations are much faster than with the whole dataset. Download this dataset [here](https://www.geodms.nl/downloads/GeoDMS_Academy/VestaBasisCursusData_20210518.zip).
 *Disclaimer: outcomes based on this smaller version of the dataset may significantly differ from using the full dataset. In order to produce reliable results that include interactions at larger spatial scales use the whole dataset.*
  Unzip your SourceData zip in your [%SourceDataDir%](https://github.com/ObjectVision/GeoDMS/wiki/Folders_and_Placeholders "wikilink")/Vesta folder,  e.g. D:/SourceData/Vesta.

More information on installing Vesta van be found at the Vesta [wiki](https://github.com/RuudvandenWijngaart/VestaDV/wiki/B.1-Installeren) (NL)

## the Vesta components

After downloading and unzipping the model (step 2 of the install Vesta paragraph), your Vesta project folder looks as follows:

[[images/VestaFolder.png]]

In the root folder you can find the release notes, the license, a readme
file and some files used fo GIT. The subfolders contain:

-   *BagTools* \> a [toolset](https://github.com/ObjectVision/GeoDMS/wiki/BAG_Toolkit_1.1 "wikilink") used to process the [BAG](https://github.com/ObjectVision/GeoDMS/wiki/BAG "wikilink") download from the [Kadaster](https://www.kadaster.nl) to a snapshot which can be used in Vesta. It is a preprocessing step, not part of the core of the Vesta model.
-   *batch* \> a set of batch files used to calculate all relevant runs in batch mode
-   *combineerRuns* \> two specific GeoDMS scripts to do sensitivity analyses and make a comparison between runs
-   *data* \> project specific data, mainly energy prices, in .csv format
-   *doc* \> relevant documents describing the model
-   *html* \> meta information which can be requested in the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink") with the MetaData DetailPage.
-   *model* \> the model logic implemented in GeoDMS [configuration files](https://github.com/ObjectVision/GeoDMS/wiki/Configuration_File "wikilink")
-   *Runs* \> a folder with a configuration file for each run, that configures the run specific settings and call the model logic in the model folder.

Working with Vesta starts with activating the GeoDMS GUI and opening a run file from the Runs subfolder, for this module work with: S2a_restwarmte.dms.

## check your SourceData folder

In step 3 of the installing Vesta paragraph, your downloaded and unzipped the SourceData used for Vesta. To run the model, it is important the model can find the data on your local machine.

For this purpose, two folders are relevant;

-   The *%SourceDataDir%*, a [placeholder](https://github.com/ObjectVision/GeoDMS/wiki/Folders_and_Placeholders "wikilink") of a folder on your local machine in which SourceData can be found. 
If you unzipped your data in e.g. D:/SourceData/Vesta, The *%SourceDataDir%* placeholder should be configured to D:/SouceData. Change this if necessary in the GeoDMS GUI \> Tools \> Options \> Advanced Dialog, the SourceDataDir path. The GeoDMS GUI need to be restarted after changing this setting.
-   The *%SourceDataProjDir%*, a placeholder of a folder on your local machine in which the project data within the *%SourceDataDir%* can be found. If you unzipped your data in e.g. D:/SourceData/Vesta, The *%SourceDataProjDir%* placeholder should be
    configured to D:/SouceData/Vesta. Change this if necessary in the GeoDMS GUI \> Tools \> Options \> Configuration Dialog, the SourceDataProjDir path. The GeoDMS GUI need to be restarted after changing this setting.

It is easy to check if these settings are ok by requesting source data in a table, activate e.g. *Invoer/RuimtelijkeData/WarmteBronnen/Gas/Leiding* in a table. If the data is shown, the paths are fine, otherwise you can adjust the paths.

*Tip: The CalculationRule in the General Detail Page indicates the path that is used with the current %SourceDataProjDir% from which the data is read. This can help you to adjust the %SourceDataDir% and/or %SourceDataProjDir% settings.*

## model components

After opening a run file with the GeoDMS GUI, you see the following hierarchical structure:

[[images/VestaGUI.png]]

In this module we will look briefly in the model structure. For more infomation on specific parts we refer to the [Vesta wiki](https://github.com/RuudvandenWijngaart/VestaDV/wiki).

The main components of the model:

-   *Units*: the units used in the model, see [[Module 1b, Learning the basic concepts of GeoDMS, understanding units]],  for how to use and configure units
-   *Geography*: the configuration of the coordinate system, some grid domains and some administrative regions used in the model.
-   *Classifications*: the class and code units used in the model, see [[Module 1d, Learning the basic concepts of GeoDMS, classifying and visualising data]], for how to use and configure class and code units.
-   *Rekenstap*: the years used for this instance of the model. For the StartAnalyse ony the startyear and the year 2030 are modelled, in other Vesta projects also other years,
-   *Invoer*: the configuration of the SourceData used as input for the model. Thematically organised, the data is configured in subfolders. In this section of the model you can update the BAG, the Energy labels etc.
-   *Model*: the model logic implements in a set of [templates](https://github.com/ObjectVision/GeoDMS/wiki/Template "wikilink") (functions).
-   *BeginSituatie*: the configuration of the Starting State of the model
-   *TussenResultaten*: the configuration of interim results, useful to trace back how results are calculated, but usually not considered very relevant for end-users only interested in final results
-   *Resultaten*: the configuration of the general results of the Vesta model
-   *LeidraadResultaten*: the configuration of the specific indicators calculated for the StartAnalyse of the Leidraad. In this folder you can for instance request the set of indicators H1..H16 for the
    startyear with the item: *LeidraadResultaten/StartJaar/PlanregioResults/Hoofdindicatoren/Table*
-   *ConfigSettings, ExportSettings and Desktops*: some settings, less relevant for this module

## try it yourself!

For these exercises we assume you use the small dataset as referred to in step 3 of the install Vesta paragraph. With this small dataset only the result of the start year can be calculated, which is fine for these exercises.

### ***Exercises:***

1.  First, calculate the results of the indicators for the start year by requesting the item: *LeidraadResultaten/StartJaar/PlanregioResults/Hoofdindicatoren/Table* in a table.
2.  In the small dataset an update file is available for the energy labels (20200101_inputlabels_rvo). Configure this update (*tip look in the Vesta \> vraag \> wonen folder*). 
In the new file an attribute name is different, edit your configuration (not the file) and test if all *LeidraadResultaten/StartJaar/PlanregioResults/Hoofdindicatoren/Table* can be requested again.
3.  Configure a new indicator: H0 at a logical place, with the percentage of the current houses (*bestaande Woningen)* with label B relative to all *bestaande woningen*. *Tip: aggregate the item:
    BeginSituatie/Bebouwing/BestaandeWoning/energielabel/DataValue over  the [relation](https://github.com/ObjectVision/GeoDMS/wiki/relation "wikilink") BeginSituatie/Bebouwing/BestaandeWoning/PlanRegio_rel* with an
    [aggregation function](https://github.com/ObjectVision/GeoDMS/wiki/Aggregation_functions "wikilink"). The [iif](https://github.com/ObjectVision/GeoDMS/wiki/iif "wikilink") function may also come in handy.
4.  Export the *LeidraadResultaten/StartJaar/PlanregioResults/Hoofdindicatoren/Table* at the neighborhood level to an [ESRI Shapefile](https://github.com/ObjectVision/GeoDMS/wiki/ESRI_Shapefile "wikilink"). Tip: see module: [Module 2B:
    Storing different data sources](https://github.com/ObjectVision/GeoDMS/wiki/Module_2B:_Storing_different_data_sources "wikilink").