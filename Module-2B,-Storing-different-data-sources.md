![](images/academy.png) ![](images/save.png)

*learning objective: configuring data export in a GeoDMS project*

## introduction

Storing results from a GeoDMS model follows the same pattern as reading data: you configure `StorageName` and `StorageType` on a tree item. The key differences from loading are:

* `StorageType` uses a write variant, such as `gdalwrite.vect` instead of `gdal.vect`.
* The item must have an expression (`:=`) that defines what to write.
* The `StorageReadOnly` property is not set (it defaults to false for write configurations).
* The data is only written when you **trigger the result item** in the GeoDMS GUI, for example by double-clicking it or by using Update Subtree (Ctrl+T). Simply having the configuration present does not write anything.

Results are typically written to the `%LocalDataProjDir%` folder so they do not end up alongside your source data.

## exporting a shapefile

Take the COROP polygon data from Module 2A as the source:

```
// Reading (from Module 2A):
unit<uint32> Corop
:   StorageName     = "%ProjDir%/Data/CBS_COROP_2012.shp"
,   StorageType     = "gdal.vect"
,   StorageReadOnly = "True"
{
   attribute<rdc>    geometry  (poly);
   attribute<string> statnaam;
}
```

To export a new shapefile with the geometry and region name:

```
// Writing:
unit<uint32> CoropExport := Corop
,   StorageName = "%LocalDataProjDir%/CBS_COROP_export.shp"
,   StorageType = "gdalwrite.vect"
{
   attribute<rdc>    geometry  (poly) := Corop/geometry;
   attribute<string> label            := Corop/statnaam;
}
```

What is happening here:

* `unit<uint32> CoropExport := Corop` creates a new domain unit with the same number of rows as `Corop`. The `:= Corop` expression is what ties this unit to the source data and what triggers the export when the item is activated in the GUI.
* Each attribute listed as a subitem is written to the output file. The `geometry` attribute with composition `(poly)` is written to the `.shp` and `.shx` files. All non-geometry attributes are written to the `.dbf` file.
* `StorageType = "gdalwrite.vect"` tells the GeoDMS to write rather than read. Using `gdal.vect` here would cause an error because the `StorageReadOnly` property would need to be `True` for a read, which conflicts with having an expression.

**Triggering the export**: double-click `CoropExport` in the GeoDMS GUI tree view, or right-click and choose "Update Subtree". The GeoDMS will compute all expressions, then write the result to the configured file.

If the source data (`Corop`) is in a different container, for example `SourceData/Corop`, adjust the references accordingly:

```
unit<uint32> CoropExport := SourceData/Corop
,   StorageName = "%LocalDataProjDir%/CBS_COROP_export.shp"
,   StorageType = "gdalwrite.vect"
{
   attribute<rdc>    geometry  (poly) := SourceData/Corop/geometry;
   attribute<string> label            := SourceData/Corop/statnaam;
}
```

## other export formats

The same pattern applies to other GDAL write formats. Change the `StorageType` and file extension accordingly:

| Format | StorageType | Extension |
|---|---|---|
| ESRI Shapefile | `gdalwrite.vect` | `.shp` |
| GeoPackage | `gdalwrite.vect` | `.gpkg` |
| CSV | `gdalwrite.vect` | `.csv` |
| GeoTiff | `gdalwrite.grid` | `.tif` |

For GeoTiff output, the domain unit must be a two-dimensional grid unit (same as when reading). The grid projection information is written automatically based on the domain unit's coordinate configuration.

New formats are added with new GeoDMS releases. For example, the Apache Arrow format (`.arrow`, `.feather`) was added as an efficient alternative to CSV for large tabular datasets.

## try it yourself!

Use the project from Module 2A (`GeoDMS_Academy/data_sources/cfg/exercise.dms`).

1. Configure reading the `NS_stations_2019_RD` point shapefile (already done in Module 2A if you completed that exercise).
2. Add an `Export` container to the configuration.
3. Inside `Export`, configure writing the station data to a new shapefile in `%LocalDataProjDir%`. Include at least the geometry and the station name attribute.
4. Trigger the export in the GeoDMS GUI by double-clicking the export unit. Verify the output file appears in your LocalData folder.

The reference solution is in `result.dms` in the same `cfg` subfolder. See the `Export` container.

---

Go to **previous** module: [[Module 2A, Loading different data sources]]

Go to **next** module: [[Module 2C, GeoDMS own data formats]]