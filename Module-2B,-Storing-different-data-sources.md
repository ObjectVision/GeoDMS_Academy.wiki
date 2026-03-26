[[images/academy.png]] [[images/save.png]]

*learning objective: How to configure writing data to data storage in a GeoDMS project*

## introduction

With the GeoDMS, you can also store/export data using different storage types.

We are working on implementing [GDAL](https://gdal.org/) to also store/export data, enabling export to many (GIS) formats. At the moment, data can be exported to ESRI Shapefile, GeoPackage, ASCII Files (e.g. .csv and .xml) and GeoTiff. But now and again, new formats using gdal are being added, like recently, the arrow format was added as an efficient alternative to CSV. 
 
This module focuses on writing to shape files. For information on exporting/storing data in these formats, see the described formats.

## loading

In the example below, we will use the configuration for the Corop data from module 2A. To read the data from an ESRI Shapefile, the configuration looks as follows:

```
unit<uint32> Corop  
: StorageName     = "%ProjDir%/Data/CBS_COROP_2012.shp"
, StorageType     = "gdal.vect"
, StorageReadOnly = "True" 
{  
   attribute<Geography/rdc> geometry (poly); 
}
```

The configured geometry [feature attribute](https://github.com/ObjectVision/GeoDMS/wiki/feature-attribute "wikilink") loads a [polygon](https://github.com/ObjectVision/GeoDMS/wiki/polygon "wikilink") geometry for each Corop entry.

## storing

Assume we now want to export this data into new shape files. The configuration for writing the new shape file with the polygon geometry and the corop label is presented here:

``` 
unit<uint32> CoropExport := Corop
, StorageName = "%LocalDataProjDir%/CBS_COROP_2012.shp"
, StorageType = "gdalwrite.vect"
{ 
   attribute<Geography/rdc> geometry (poly) := Corop/geometry;
   attribute<string>        label           := Corop/statnaam;
}
```

A new [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/domain-unit): CoropExport is configured with as [expression](https://github.com/ObjectVision/GeoDMS/wiki/expression "wikilink") a direct reference to the domain unit used to read the data (Corop).

In the example, the data is assumed to be configured in the same context. If the Corop unit was, for example, configured in a SourceData container, the reference would be SourceData/Corop.

The ESRI Shapefile model consists of a set of physical files, of which the .shp, .shx and .dbf are essential. With the GeoDMS, the .shp (and .shx index file) is written separately from the .dbf file, as they use a different [StorageManager](https://github.com/ObjectVision/GeoDMS/wiki/StorageManager "wikilink").

In the example, you see that the resulting .dbf file is configured for the CoropExport [unit](https://github.com/ObjectVision/GeoDMS/wiki/unit "wikilink"). All configured [subitems](https://github.com/ObjectVision/GeoDMS/wiki/Subitem "wikilink"), without the geometry, are stored in the .dbf file (in the example only label).

Results written with the GeoDMS are often written to the [LocalDataDir](https://github.com/ObjectVision/GeoDMS/wiki/LocalDataDir "wikilink"), therefore the *[placeholder](https://github.com/ObjectVision/GeoDMS/wiki/Folders-and-Placeholders "wikilink"): LocalDataProjDir* is used in the [StorageName](https://github.com/ObjectVision/GeoDMS/wiki/StorageName "wikilink") for exporting the data.

An index file (.shx) is also stored if the .shp is written.

When reading a shapefile, the `StorageType` property is set to `gdal.vect` in combination with the `StorageReadOnly` property set to TRUE. To prevent accidental overwriting of a source file, the user has to set the StorageType property to `gdalwrite.vect` when storing a file (in that case, the `StorageReadOnly` property is automatically (and invisibly) set to FALSE). 


## try it yourself!
Use the same example configuration of module 2A (it can be downloaded [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip)); you will need from the data subfolder (..\GeoDMS_Academy\data_sources\data) only the ESRI shape file : *NS_Stations_2019_RD* (points).

Configure reading (already done in module 2A) and write the shape file in the configuration file: *exercise.dms* (in the cfg subfolder of your downloaded project) and use the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS-GUI "wikilink") to export the data.

*tip: use the %ProjDir% [placeholder](https://github.com/ObjectVision/GeoDMS/wiki/Folders_and_Placeholders "wikilink") in the StorageName [property](https://github.com/ObjectVision/GeoDMS/wiki/property "wikilink") to refer to the files in the data subfolder.*

First, try to figure it out yourself. The configuration with the results is also available in the downloaded project. Just open the *result.dms* file with the GeoDMS GUI in the cfg subfolder of your downloaded project. See the container Export.

------------------------------------------------------------------------

Go to **previous** module: [[Module 2A, Loading different data sources]]

Go to **next** module: [[Module 2C, GeoDMS own data formats]]