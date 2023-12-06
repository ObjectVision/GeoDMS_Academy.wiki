[[images/academy.png]] [[images/save.png]]

*learning objective: How to configure writing data to the GeoDMS own fss format in a [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS/home "wikilink") project*

## introduction

It is also possible to store data in and read data from GeoDMS specific formats:

-   Small amounts of data can be stored in [configuration files](https://github.com/ObjectVision/GeoDMS/wiki/Configuration_File "wikilink"). In module 1c, we already saw how brush colors and labels were stored in configuration files. More information on this topic can be found on the configuration file page.
-   Large amounts of data can be stored in [FSS](https://github.com/ObjectVision/GeoDMS/wiki/FSS "wikilink") files, see next paragraph.

## FSS

FSS is a fast binary format, that is e.g. used to store BAG snapshots (with the [BAG Tools](https://github.com/ObjectVision/GeoDMS/wiki/BAG "wikilink")). More information on the format van be found on the FSS page.

An configuration example of reading IC stations in FSS format would look like this:

<pre>
unit&lt;uint32&gt; FSS_PointData 
: StorageName     = "%ProjDir%/Data/IC_Stations_2019.fss"
, StorageReadOnly = "True"
{
  attribute&lt;rdc&gt;    geometry;  
  attribute&lt;string&gt; label;  
}
</pre>

The configuration looks similar to reading [ESRI shapefiles](https://github.com/ObjectVision/GeoDMS/wiki/ESRI-Shapefile "wikilink"), only the [StorageType](https://github.com/ObjectVision/GeoDMS/wiki/StorageType "wikilink") property does not have to be configured. The extension .fss of the filename makes the
GeoDMS aware the FSS [StorageManager](https://github.com/ObjectVision/GeoDMS/wiki/StorageManager "wikilink") need to be used.

*The GeoDMS uses a [CalcCache](https://github.com/ObjectVision/GeoDMS/wiki/CalcCache "wikilink") to store calculation results between sessions. But it cannot check for all data source if they have been changed between sessions, in particular for databases. Therefore, it reads data again for each new session.*

*A way to prevent this and therefore speed up repeated calculations, is to save such data in FSS format.*

------------------------------------------------------------------------

Go to **previous** module: [[Module 2B, Storing different data sources]]

Go to **next** module: [[Module 3, Basic analyses with vector data]]