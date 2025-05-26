[[images/academy.png]][[images/join.png]]

*learning objective: Learning how to make calculations with multiple domains*

## introduction

In modelling, data often needs to be related and or (dis)aggregated between multiple [domain units](https://github.com/ObjectVision/GeoDMS/wiki/Domain-unit). In a relational database model, this is done by joining and grouping statements.

Multiple domain units usually occur in [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki) configurations. Explicitly configured [relations](https://github.com/ObjectVision/GeoDMS/wiki/Relation) calculate these different domain units.

## relation

A relation is an [attribute](https://github.com/ObjectVision/GeoDMS/wiki/attribute) that relates two domain units and is used if data is calculated between those domains.

The relation attribute indicates, for each element in domain unit A, what the related position [index number](https://github.com/ObjectVision/GeoDMS/wiki/Index-numbers "wikilink") in domain unit B is. So, for example, the first row in the municipality table relates to the third row in a province table.

The [values unit](https://github.com/ObjectVision/GeoDMS/wiki/Values-unit "wikilink") of the relation are the positions in the related domain unit.

In module 1b, we learned that the domain unit defines the positions in a domain. Combining these results in the definition of a relation:

*A relation is an attribute with domain unit: unit A and as values unit the domain unit: unit B. This attribute is
needed to relate attributes between domain units A and B.*

*It is a [naming convention](https://github.com/ObjectVision/GeoDMS/wiki/Naming-conventions "wikilink") to use the
name of the domain unit with the suffix \_rel as the name of the relation. So, a relation towards a country should be named country_rel.*

By using relation index numbers, calculating attributes between domains becomes very fast.

## how to make a relation

The GeoDMS has multiple functions, resulting in a relation. In this module, we will look at three possible ways to make such a relation:

-   based on attributes with code/keys that can be used to calculate a relation. Assume we have a CBS neighbourhood table with a CBS municipality code as an attribute. We can use the [rlookup](https://github.com/ObjectVision/GeoDMS/wiki/rlookup "wikilink") function to create a relation based on this attribute.
- Use a geographic relation. For instance, with the [point in polygon](https://github.com/ObjectVision/GeoDMS/wiki/point_in_polygon "wikilink") function, you can make a relation between a domain unit with a set of [points](https://github.com/ObjectVision/GeoDMS/wiki/Point "wikilink") and a domain unit with a set of [polygons].(https://github.com/ObjectVision/GeoDMS/wiki/Polygon "wikilink")
-   based on a classification. With a [classify functions](https://github.com/ObjectVision/GeoDMS/wiki/classify-functions "wikilink"), numeric [data items](https://github.com/ObjectVision/GeoDMS/wiki/data-item "wikilink") can be classified into class units.

More [functions](https://github.com/ObjectVision/GeoDMS/wiki/Operators-and-functions "wikilink") in the GeoDMS result in relations; see the function's specific signature.

## how to use a relation

Relations are used in calculations with attributes from different domain units. In this module, we will look at two examples:

-   selections: Selections are made with a [selection](https://github.com/ObjectVision/GeoDMS/wiki/Selection-functions "wikilink") function. These functions result in a new domain unit, some with as a derived attribute a relation (*org_rel*) from the new selection domain unit towards the original domain unit. We often see the construction:

```
attribute<ValuesUnit> selection_att (selected_domain) := org_domain/att[org_rel];
```

The [lookup](https://github.com/ObjectVision/GeoDMS/wiki/lookup "wikilink") function relates attributes from the original to the new selection domain.

-   aggregations: With relations, aggregations can be configured, e.g. to calculate the number of inhabitants per municipality, based on the number of inhabitants per neighbourhood and the relation from neighbourhood to a municipality, with construction like:  

```
attribute<nr_inh> nr_inhabitants (municipality) := sum(district/nr_inhabitants, district/municipality_rel);
```

![ezgif com-animated-gif-maker](https://github.com/user-attachments/assets/ecb6573e-2e6c-404e-88ae-a941e54e1bda)

## try it yourself!

In this exercise, you will make a relation from the 4-digit postcode point (PC4_point) to the 2-digit postcode point (PC2_point) and count the number of 4-digit postcode points (PC4_point) in a 2-digit postcode point (PC2_point).
-   Download the project [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip) and unzip the downloaded project file to a projDir like _C:/prj/GeoDMSAcadamy_.
-   Open the file *exercise.dms* (in the GeoDMS_Academy\basics_multiple_domains\cfg subfolder of your downloaded project) with a text editor. 
-   Configure a new domain unit, PC2_Points, with the unique occurrences of PC2 codes in the PC4 domain. Tip: create a new attribute with the two left string characters of the PC4 code, and use the [unique](https://github.com/ObjectVision/GeoDMS/wiki/unique "wikilink") operator to configure the new domain unit].
-   Create a relation from the PC4_Points domain towards the new PC2_Points domain.
-   Next, try counting the number of PC4 points per PC2 point.

First, try to figure it out yourself. The configuration with the results is also available in the downloaded project; just open the *result.dms* file with the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS-GUI "wikilink") in the cfg subfolder of your downloaded project.

------------------------------------------------------------------------

Go to **previous** module: [[Module 1b, Learning the basic concepts of GeoDMS, understanding units]]

Go to **next** module: [[Module 1d, Learning the basic concepts of GeoDMS, classifying and visualising data]]