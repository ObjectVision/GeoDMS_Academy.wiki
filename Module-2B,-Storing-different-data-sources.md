[[images/academy.png]] [[images/save.png]]

*learning objective: How to configure writing data to a data storage in a [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink") project*

## introduction

With the GeoDMS you can also store/export data in different storage types.

We are working on implementing [GDAL](https://gdal.org/) also to store/export data with, resulting in be able to export to many (GIS) formats. Momentarily data can be exported to [ESRI
Shapefile](https://github.com/ObjectVision/GeoDMS/wiki/ESRI_Shapefile "wikilink"), [ASCII Files](https://github.com/ObjectVision/GeoDMS/wiki/ASCII_Files "wikilink") (like .csv and .xml), [GeoTiff](https://github.com/ObjectVision/GeoDMS/wiki/GeoTiff "wikilink") and [ASCII grid](https://github.com/ObjectVision/GeoDMS/wiki/ASCII_grid "wikilink").

This module focuses on writing to shape files. See the described formats for how to export/store data in these formats.

## loading

In the example below we will use the configuration for the Corop data from module 2A. To read the data from an ESRI Shapefile, the configurations looks as follows:

<pre>
unit&lt;uint32&gt; Corop  
: StorageName     = "%ProjDir%/Data/CBS_COROP_2012.shp"
, StorageType     = "gdal.vect"
, StorageReadOnly = "True" 
{  
   attribute&lt;Geography/rdc&gt; geometry (polygon); 
}
</pre>

The configured geometry [feature attribute](https://github.com/ObjectVision/GeoDMS/wiki/feature_attribute "wikilink") loads a [polygon](https://github.com/ObjectVision/GeoDMS/wiki/polygon "wikilink") geometry for each Corop entry.

## storing

Assume we now want to export this data in new shape files. The configuration for writing the new shape file with the polygon geometry and the corop label is presented here:

<pre>
unit&lt;uint32&gt; CoropExport := Corop, StorageName = "%LocalDataProjDir%/CBS_COROP_2012.dbf"`  
{ 
   attribute&lt;Geography/rdc&gt; geometry (polygon) := Corop/geometry
   ,  StorageName = "%LocalDataProjDir%/CBS_COROP_2012.shp";
   attribute&lt;string&gt;        label              := Corop/statnaam;
}
</pre>

A new [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/domain_unit "wikilink"): CoropExport is configured with as [expression](https://github.com/ObjectVision/GeoDMS/wiki/expression "wikilink") a direct reference to the domain unit used to read the data (Corop).

In the example it is assumed the data is configured in the same context. If the Corop unit was e.g. configured in a SourceData container, the reference would be: SourceData/Corop

The ESRI Shapefile model consists of a set of physical files, of which the .shp, .shx and .dbf are essential. With the GeoDMS the .shp (and .shx index file) is written separately from the .dbf file, as they use a different
[StorageManager](https://github.com/ObjectVision/GeoDMS/wiki/StorageManager "wikilink").

In the example you see that the resulting .dbf file is configured for the CoropExport [unit](https://github.com/ObjectVision/GeoDMS/wiki/unit "wikilink"). All configured [subitems](https://github.com/ObjectVision/GeoDMS/wiki/Subitem "wikilink"), without the geometry, are stored in the .dbf file (in the example only label).

Results written with the GeoDMS are often written to the [LocalDataDir](https://github.com/ObjectVision/GeoDMS/wiki/LocalDataDir "wikilink"), therefore the *[placeholder](https://github.com/ObjectVision/GeoDMS/wiki/Folders_and_Placeholders "wikilink"): LocalDataProjDir* is used in the [StorageName](https://github.com/ObjectVision/GeoDMS/wiki/StorageName "wikilink") for exporting the data.

The geometry attribute needs to be stored in the .shp file. Therefor the StorageName property for this attribute is configured to the almost the same first part of the file name, only now with the extension: .shp.

An index file (.shx) is also stored if the .shp is written.

## try it yourself!

Use the same example configuration of module 2A (it can be downloaded [here](https://www.geodms.nl/downloads/GeoDMS_Academy/data_sources.zip)), you will need from the data subfolder only the ESRI shape file : *NS_Stations_2019_RD* (points).

Configure reading (already done in module 2A) and writing the shape file in the configuration file: *exercise.dms* (in the cfg subfolder of your downloaded project) and use the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink") to export the data.

*tip: use the %ProjDir% [placeholder](https://github.com/ObjectVision/GeoDMS/wiki/Folders_and_Placeholders "wikilink") in the StorageName [property](https://github.com/ObjectVision/GeoDMS/wiki/property "wikilink") to refer to the files in the data subfolder.*

First try to figure it out yourself. The configuration with the results is also available in the downloaded project, just open the *result.dms* file with the GeoDMS GUI in the cfg subfolder of your downloaded project and see container Export.

------------------------------------------------------------------------

Go to **previous** module: [[Module 2A, Loading different data sources]]

Go to **next** module: [[Module 2C: GeoDMS own data formats]]