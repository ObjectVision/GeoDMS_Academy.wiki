[[images/academy.png]][[images/unit.png]]

*learning objective: understanding units and how to use them in the
GeoDMS*

## introduction

The [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink") calculates with [data
items.](https://github.com/ObjectVision/GeoDMS/wiki/data_item "wikilink") To understand the semantics of those [data
items](https://github.com/ObjectVision/GeoDMS/wiki/data_item "wikilink"), items are structured and in order to check
the calculation logic, units are used.

A [unit](https://github.com/ObjectVision/GeoDMS/wiki/unit "wikilink") in the [GeoDMS](GeoDMS "wikilink") defines
type, meaning and the range of the data used in the model.

In previous modules, we learned that for data items we always need to configure a [values
unit](https://github.com/ObjectVision/GeoDMS/wiki/values_unit "wikilink") and, if the data item is an
[attribute](https://github.com/ObjectVision/GeoDMS/wiki/attribute "wikilink"), also a [domain
unit.](https://github.com/ObjectVision/GeoDMS/wiki/Domain_unit "wikilink")

Values units and domain units are not two separated worlds of units,
they only differ in the role they play. To make this clear, we will use
an example of an attribute with the area of each province in the
Netherlands.

## values unit

In its role as a values unit, it defines how to interpret the values of a [data
data item. The values unit, in this example, is square meters (or a similar unit like hectare or km2).

This values unit gives meaning to a value in the attribute, the area of a province is not x but x square meter.

Each unit configured in a GeoDMS configuration can be used as values unit. A values unit consist
of two components:

1.  required, the [value type](https://github.com/ObjectVision/GeoDMS/wiki/value_type "wikilink"). This type
    indicates which type of data is described by the values unit, for
    example numeric, string, boolean data. If the data is numeric it
    also describes if the data is a (un)signed integer, floating point
    or two-dimenionsal (coordinates) and the size (in bits) needed to
    store the data. See [value types](Value_Type "wikilink") for an
    overview of all available types.
2.  optional, the [metric](https://github.com/ObjectVision/GeoDMS/wiki/metric "wikilink"). To understand the concept
    of metric, think about the physics lessons at
    your high school. Like with data, you can also calculate with units.
    Starting with a [set of base
    units](wikipedia:Unit_of_measurement "wikilink"), other units can be
    derived and used as valid units for derived calculations. The square
    meter unit in our example is based on the multiplication of two
    times the base unit meter. The metric plays an important role in
    understanding data items, but also in checking modelling logic.

With the values unit you implicitly or explicitly define the set of
allowed values, the so-called range. In the [value
type](https://github.com/ObjectVision/GeoDMS/wiki/Value_Type "wikilink") table you can find the default minimum and
maximum value for each value type.

By configuring the [range](https://github.com/ObjectVision/GeoDMS/wiki/range "wikilink"), you can explicitly limit
the default range of the value type, in our
example the range of the square meters could be configured to values of
zero and higher (as values indicating square meters could not be
negative).

This could be used to check for model inconsistencies.

*Reading tip: for more information and examples see [values
unit](https://github.com/ObjectVision/GeoDMS/wiki/values_unit "wikilink") and metric*

## domain unit

Some units also serve a role as determining the number of elements ([cardinality)](https://github.com/ObjectVision/GeoDMS/wiki/Cardinality "wikilink") of the data
item. This role is called the [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/domain_unit "wikilink").

In our example, the domain unit is the Province. Each [attribute](https://github.com/ObjectVision/GeoDMS/wiki/attribute "wikilink") with this domain_unit describes an aspect of a province in the
Netherlands. And is thus a set of 12 elements in a defined order.

The domain unit configures the entity/table to which the attribute belongs. It defines the number of elements and the order or position within an attribute.

This definition results in a selection of value type that can be used for
units to serve in a role as domain unit. See in the table value type, the column: CanBeDomainUnit

The number of elements of the domain unit is
usually explicitly configured (with the [NrofRows](https://github.com/ObjectVision/GeoDMS/wiki/NrofRows "wikilink")
[property in the](Property "wikilink") [Range](https://github.com/ObjectVision/GeoDMS/wiki/Range "wikilink")
function) or derived from a [Data source](https://github.com/ObjectVision/GeoDMS/wiki/Data_source "wikilink").

*Reading tip: for more information and examples see [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/domain_unit "wikilink")*

## try it yourself!

In this exercise, you will learn how to configure units and use units.

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_understanding_units.zip)
    and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with a [text
    editor](https://github.com/ObjectVision/GeoDMS/wiki/Configuration_File_Editor "wikilink"). In this configuration
    a source file with OSM highways for Amsterdam is configured.
-   Configure the units needed to calculate the travel time along each
    highway segment. Use as travel speed 100 km/hr. Tip: use the [Arc
    length](https://github.com/ObjectVision/GeoDMS/wiki/Arc_length "wikilink") function to calculate the road
    length.
-   In the data subfolder you also find a shape file with provinces.
    Configure a province domain unit based on
    this province shape file. Hint: see [ESRI
    Shapefile](https://github.com/ObjectVision/GeoDMS/wiki/ESRI_Shapefile "wikilink").

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

The result configuration shows an example for a working implementation.

------------------------------------------------------------------------

Go to **previous** module: [[Module 1a, Learning the basic concepts of GeoDMS, naming items and namespaces]]

Go to **next** module: [[Module 1c Learning the basic concepts of GeoDMS, calculations over multiple domains]]