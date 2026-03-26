[[images/academy.png]] [[images/save.png]]

*learning objective: How to configure writing data to the GeoDMS own fss format in a [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki) project*

## introduction

It is also possible to store data in and read data from GeoDMS-specific formats:

-   Small amounts of data can be stored in [configuration files](https://github.com/ObjectVision/GeoDMS/wiki/Configuration-File "wikilink"). In module 1c, we already saw how brush colours and labels were stored in configuration files. More information on this topic can be found on the configuration file page.
-   Large amounts of data can be stored in an [MMD](https://github.com/ObjectVision/GeoDMS/wiki/MMD) storage (from GeoDMS v18 onwards), or in the older format [FSS](https://github.com/ObjectVision/GeoDMS/wiki/FSS).

## MMD
The MMD format is a new storage type developed as the successor to the [fss](https://github.com/ObjectVision/GeoDMS/wiki/FSS) storage. It uses memory-mapped files, which makes it significantly faster than any other storage currently available. An MMD file includes metadata about the value type of each attribute and can optionally auto-declare these attributes in your configuration when reading the file.

Compared to fss, the MMD format consolidates data into one or two files per attribute, instead of producing a separate file for each tile. This avoids the creation of thousands of small files for large datasets and improves both file-system efficiency and loading performance.

Writing an MMD file can work the same way as writing a shapefile: you export a unit to disk. Reading an MMD file follows the same pattern and integrates seamlessly into existing workflows.

```
unit<uint64> store_mmd := Result
,	StorageName = "somestoragename.mmd"
{
	attribute<string>                                   OrgName                     := Result/OrgName;
	attribute<string>                                   DestName                    := Result/DestName;
	attribute<s>                                        Traveltime                  := Result/Traveltime;
	attribute<ct>                                       Price                       := Result/Price;
	attribute<ct>                                       Price_augm                  := Result/Price_augm;
	attribute<string>                                   ModeUsed                    := Result/ModeUsed;
}
```

```
unit<uint64> read_mmd
: StorageName = "somestoragename.mmd"
, StorageReadOnly = "true"
{

}
```

## FSS
A configuration example of reading train stations in FSS format would look like this:

``` 
unit<uint32> FSS_PointData 
: StorageName     = "%ProjDir%/Data/IC_Stations_2019.fss"
, StorageReadOnly = "True"
{
  attribute<rdc>    geometry;  
  attribute<string> label;  
}
```

The configuration looks similar to reading [ESRI shapefiles](https://github.com/ObjectVision/GeoDMS/wiki/ESRI-Shapefile "wikilink"), only the [StorageType](https://github.com/ObjectVision/GeoDMS/wiki/StorageType "wikilink") property does not have to be configured. The extension .fss of the filename makes the GeoDMS aware that the FSS [StorageManager](https://github.com/ObjectVision/GeoDMS/wiki/StorageManager "wikilink") needs to be used.

------------------------------------------------------------------------

Go to **previous** module: [[Module 2B, Storing different data sources]]

Go to **next** module: [[Module 3, Basic analyses with vector data]]