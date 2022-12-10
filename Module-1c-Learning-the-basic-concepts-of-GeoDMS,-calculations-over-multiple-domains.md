[[images/academy.png]][[images/join.png]]

*learning objective: Learning how to make calculations with multiple
domains*

## introduction

In modelling, data often needs to be related and or (dis)aggregated
between multiple [domain units](Domain_unit "wikilink"). In a relational
database model this is done by joins and group by statements.

In [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink") configurations, usually multiple [domain
units](https://github.com/ObjectVision/GeoDMS/wiki/Domain_unit "wikilink") occur. Explicitly configured
[relations](https://github.com/ObjectVision/GeoDMS/wiki/Relation "wikilink") are used to make calculations over
these different domain units.

## relation

A relation is an [attribute](attribute "wikilink") that relates two domain units and is used if data is calculated between those domains.

The relation attribute indicates for each element in domain unit A, what the related position ([index
number)](https://github.com/ObjectVision/GeoDMS/wiki/Index_numbers "wikilink") in domain unit B is. So, for example, the first row in a
municipality table relates to the third row in a province table.

The values unit of the relation are the positions in the related domain unit.

In module 1b, we learned that the domain unit defines the positions in a domain. Combining this, results in the definition of a relation:

*A relation is an attribute with as domain unit unit A and as [values
unit](https://github.com/ObjectVision/GeoDMS/wiki/values_unit "wikilink") domain unit: unit B. This attribute is
needed to relate attributes between domain units A and B.*

*It is a [naming convention](https://github.com/ObjectVision/GeoDMS/wiki/Naming_conventions "wikilink") to use the
name of the domain unit with the suffix \_rel
as name of the relation. So a relation towards a country should be
named: country_rel.*

By using relations index numbers, calculating attributes between domains becomes very fast.

## how to make a relation

The GeoDMS has multiple functions resulting in a relation. In this module we will look at 3 possible ways to make such a relation:

-   based on attributes with code/keys that can be used to calculate a
    relation. Assume that we have a CBS
    neighbourhood table with a CBS municipality code as an attribute. We
    can use the [rlookup](rlookup "wikilink") function to create a
    relation based on this
    attribute.
-   use a geographic relation. For instance with the [point in
    polygon](https://github.com/ObjectVision/GeoDMS/wiki/point_in_polygon "wikilink") function you can make a
    relation from a dpmain unit with a set of [points](https://github.com/ObjectVision/GeoDMS/wiki/Point "wikilink") and a domain unit with a set of
    [polygons.](https://github.com/ObjectVision/GeoDMS/wiki/Polygon "wikilink")
-   based on a classification. With a [classify functions](https://github.com/ObjectVision/GeoDMS/wiki/classify_functions "wikilink") numeric [data items](https://github.com/ObjectVision/GeoDMS/wiki/Data_item "wikilink") can be classified to class units.

More [functions](https://github.com/ObjectVision/GeoDMS/wiki/Operators_and_functions "wikilink") in the GeoDMS results in relations,
see the specific signature of the function.

## how to use a relation

In calculations with attributes from different domain units, relations are used. In this module we will look at two examples:

-   subsets: Selections are made with the [subset](https://github.com/ObjectVision/GeoDMS/wiki/subset "wikilink") function. This results in a new domain unit and a relation
    (*nr_OrgEntity*) from the new domain unit towards the original domain unit. We often see the construction:

<pre>
attribute &lt;ValuesUnit&gt; selection_att (selected_domain) := org_domain/att[nr_OrgEntity];
</pre>

The [lookup](https://github.com/ObjectVision/GeoDMS/wiki/lookup "wikilink") function is used to relate attributes from the original towards the new selection domain.

-   aggregations: With relations, aggregations
    can be configured, e.g. to calculate the number of inhabitants per
    municipality, based on the number of inhabitants per neighbourhood
    and the relation from neighbourhoud to
    municipality, with a construction like:  

<pre>
attribute &lt;nr_inh&gt; nr_inhabitants (municipality) := sum(neighboorhoud/nr_inhabitants, neighboorhoud/municipality_rel);
</pre>

## try it yourself!

In this exercise, you will make a relation from the 4-digit-postcode
point (PC4_point) to the 2-digit-postcode point (PC2_point) and count
the numbers of 4-digit-postcode points (PC4_point) in a 2-digit-postcode
point (PC2_point).

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_multiple_domains.zip)
    and and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   Open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with a [text
    editor](https://github.com/ObjectVision/GeoDMS/wiki/Configuration_File_Editor "wikilink").
-   Configure a new domain unit PC2_Points
    with the unique occurrences of PC2 codes in the PC4 domain. Tip:
    create a new attribute which the 2 left
    string characters of the PC4 code, use the
    [unique](https://github.com/ObjectVision/GeoDMS/wiki/unique "wikilink") operator to configure the new domain unit].
-   Create a relation from the PC4_Points domain
    towards the new PC2_Points domain.
-   Next, try counting the number of PC4 points per PC2 point.

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

------------------------------------------------------------------------

[Go to **previous** module: Module 1b: Learning the basic concepts of
GeoDMS, understanding
units](Module_1b:_Learning_the_basic_concepts_of_GeoDMS,_understanding_units "wikilink")

[Go to **next** module: Module 1d: Learning the basic concepts of
GeoDMS, classifying and visualising
data](Module_1d:_Learning_the_basic_concepts_of_GeoDMS,_classifying_and_visualising_data "wikilink")