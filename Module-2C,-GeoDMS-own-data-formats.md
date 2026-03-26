[[images/academy.png]] [[images/save.png]]

*learning objective: understanding the GeoDMS native storage formats (MMD and FSS) and when to use them as intermediate storage in a GeoDMS project*

## introduction

In Modules 2A and 2B you learned how to read and write data using standard formats like shapefiles and GeoTiff. This module covers a different kind of storage: the **GeoDMS native formats**, designed specifically for fast intermediate storage between models and model steps.

The GeoDMS currently supports two native formats:

* **MMD** (Memory Mapped Data): the modern format, available from GeoDMS v18 onwards. Recommended for all new projects.
* **FSS** (Fast Storage Structure): the older format, still widely used in existing projects.

Both formats are GeoDMS-only. They are, currently, not intended for delivering data to external users. For that, use shapefiles, GeoTiff, CSV or GeoPackage.

**When would you use a native format?** A typical use case is a preprocessing pipeline: a preparation script reads raw input files (large shapefiles, XML, CSV), performs complex transformations, and writes the results to MMD or FSS. The main model script then reads from the native format, which is significantly faster than re-reading and re-processing the original files on every model run.

There is also a second use case for storing data in the configuration itself. Small amounts of structured data (such as colour palettes, class labels, or lookup tables) can be stored directly in `.dms` configuration files using the inline array syntax you saw in Module 1d. This is practical for small, stable reference data that belongs together with the model logic.

## MMD

MMD uses **memory-mapped files**, a technique where the operating system maps file contents directly into the process's memory address space. This makes reading and writing significantly faster than any other storage format currently available in the GeoDMS.

Advantages of MMD over FSS:

* Much faster reading, especially for large datasets.
* Stores value type metadata inside the file itself.
* Can **auto-declare attributes** when reading: if you leave the unit body empty, the GeoDMS reads the attribute structure from the file automatically.
* Consolidates data into one or two files per attribute, instead of one file per tile. This avoids the creation of thousands of small files for large tiled datasets, which improves both file system efficiency and loading performance.

MMD is available from GeoDMS v18 onwards. For projects that need to run on older versions, use FSS instead.

### writing MMD

Writing MMD follows the same pattern as writing a shapefile (see Module 2B): configure a domain unit with a `StorageName` ending in `.mmd`, and list the attributes to export as subitems with expressions:

```
unit<uint32> store_mmd := Result
,   StorageName = "%LocalDataProjDir%/result.mmd"
{
   attribute<string>  OrgName     := Result/OrgName;
   attribute<string>  DestName    := Result/DestName;
   attribute<s>       Traveltime  := Result/Traveltime;
   attribute<ct>      Price       := Result/Price;
   attribute<string>  ModeUsed    := Result/ModeUsed;
}
```

Trigger the write by double-clicking the unit in the GeoDMS GUI, or via Tools > Update All.

### reading MMD

Reading MMD has a unique feature: **you can leave the unit body empty**, and the GeoDMS will auto-declare all attributes stored in the file based on the metadata inside the `.mmd` file. Including its value types! 

```
unit<uint32> read_mmd
:   StorageName     = "%LocalDataProjDir%/result.mmd"
,   StorageReadOnly = "True"
{

}
```

All attributes written to the file become available as subitems of `read_mmd` automatically. This is especially useful for large files with many attributes, where writing out all declarations by hand would be tedious and fragile.

You can also declare attributes explicitly if you only need a subset, but then use the `SyncMode` property:

```
unit<uint32> read_mmd
:   StorageName     = "%LocalDataProjDir%/result.mmd"
,   StorageReadOnly = "True"
,   SyncMode        = "None"
{
   attribute<string> OrgName;
   attribute<s>      Traveltime;
}
```

## FSS

FSS (Fast Storage Structure) is the older GeoDMS native format, still widely used in existing projects. It stores each attribute as a separate binary file inside a folder named after the unit. Sub-containers map to subfolders within that folder.

FSS does not need an explicit `StorageType`: the `.fss` extension is enough for the GeoDMS to select the right StorageManager automatically.

### reading FSS

```
unit<uint32> FSS_stations
:   StorageName     = "%ProjDir%/Data/IC_Stations_2019.fss"
,   StorageReadOnly = "True"
{
   attribute<rdc>    geometry;
   attribute<string> label;
}
```

The configuration looks similar to reading a shapefile, but without `StorageType`. The value types declared here must match exactly with what was written to the FSS file. A type mismatch causes an error at read time. Use the write configuration as your reference.

You do not need to declare every attribute stored in the FSS file, only the ones you actually use.

### writing FSS

```
unit<uint32> write_stations
:   StorageName = "%LocalDataProjDir%/stations.fss"
{
   attribute<rdc>    geometry := SourceData/stations/geometry;
   attribute<string> label    := SourceData/stations/label;
}
```

FSS storage must always be configured on a **unit**, not a container. Configuring a StorageName on a container item will cause an error.

Sub-containers create subfolders inside the FSS folder:

```
unit<uint32> write_municipalities
:   StorageName = "%LocalDataProjDir%/municipalities.fss"
{
   attribute<rdc>     geometry     := SourceData/municipalities/geometry;
   attribute<string>  name         := SourceData/municipalities/name;

   container indicators
   {
      attribute<float32> pop_density (..) := Results/municipalities/pop_density;
      attribute<float32> mean_income  (..) := Results/municipalities/mean_income;
   }
}
```

The `(..)` notation refers to the grandparent (`write_municipalities`) as the domain unit for the attributes inside the subcontainer.

### FSS and for_each

If an FSS file contains a container with many similarly structured attributes, you can use `for_each_ndv` to read them dynamically rather than declaring each one by hand:

```
unit<uint32> municipalities
:   StorageName     = "%LocalDataProjDir%/municipalities.fss"
,   StorageReadOnly = "True"
{
   attribute<string>  name;

   container indicators :=
      for_each_ndv(
          indicator_types/name
         , municipalities
         , float32
      );
}
```

Meta scripting with `for_each` is covered in [Module 3](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-3,-Meta-scripting-templates-and-for_each).

## which format to use?

| | MMD | FSS |
|---|---|---|
| Available from | GeoDMS v18 | All versions |
| Read speed | Very fast (memory-mapped) | Fast |
| Auto-declare on read | Yes | No |
| Files per attribute | 1 or 2 | 1 per tile |
| Recommended for | New projects | Legacy / older GeoDMS versions |

If you are starting a new project on GeoDMS v18 or later, use MMD. If you are working with an existing FSS-based project or need compatibility with older GeoDMS versions, stick with FSS.

## try it yourself!

* Download the project [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip) if you have not done so already, and unzip it to `C:/prj/GeoDMSAcademy`.
* Open `exercise.dms` (in the `GeoDMS_Academy/data_sources/cfg` subfolder) in your text editor.

The exercise file already contains the source data configurations from Module 2A. Now do the following:

1. Add a `Preprocessing` container that writes key attributes from the municipality CSV and the COROP shapefile to MMD (or FSS if you are on GeoDMS v17 or earlier). Include at least the geometry and one numeric attribute for each dataset.
2. Trigger the export in the GeoDMS GUI. Verify the output files appear in your LocalData folder.
3. Add a `Model` container that reads back the same data from the MMD/FSS files instead of from the original source files. Verify the data is identical.

The reference solution is in `result.dms` in the same `cfg` subfolder.

---


Go to **previous** module: [[Module 2B, Storing different data sources]]

Go to **next** module: [[Module 3, Basic analyses with vector data]]