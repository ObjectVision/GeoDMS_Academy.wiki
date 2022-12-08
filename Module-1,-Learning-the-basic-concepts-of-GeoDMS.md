*learning objective: learning key concepts of the GeoDMS and work with
expressions on attributes of the same domain*

## key concepts

We start with some key concepts, fundamental to understand the
[GeoDMS](/GeoDMS "wikilink").

The [GeoDMS](/GeoDMS "wikilink") structures all elements for modelling
in a hierarchical structure (a tree). Therefore all items are called
[tree items. Each tree item has a](/Tree_item "wikilink")
[name.](/Naming_conventions "wikilink")

[Tree items](/Tree_item "wikilink") can have different roles, we will
discuss them in the different modules. Items that refer to data, with
which calculations can be made, are called [data
items](/Data_item "wikilink").

### data item

Every [data item](/data_item "wikilink") item has:

-   a [domain unit](/domain_unit "wikilink"), which defines the entity
    (the table). For example, we have a data set with provinces in the
    Netherlands. As the Netherlands has 12 provinces, the [domain
    unit](/domain_unit "wikilink") has 12 rows, one row for each
    province. For this [domain unit](/domain_unit "wikilink") we have
    data about each province: for example: name, number of inhabitants,
    surface, and [geometry](/geometry "wikilink"). In the
    [GeoDMS](/GeoDMS "wikilink"), these are different
    [attribute](/attribute "wikilink")s for the same [domain
    unit](/domain_unit "wikilink"): province.

[Attributes](/Attribute "wikilink") refer to data, which can be numbers,
text, booleans or coordinates. To inform the
[GeoDMS](/GeoDMS "wikilink") about the kind of data, each [data
item](/data_item "wikilink") has also:

-   a [values unit](/values_unit "wikilink"), which defines the [value
    type](/Value_Type "wikilink") and the [metric](/metric "wikilink").
    The [value type](/Value_Type "wikilink") defines the type of values
    (string, integer, boolean), the [metric](/metric "wikilink") the
    semantic of the values (meter, second, euro).

So, if we would see a data set as a table, the number of rows (and its
fixed order) is he [domain unit](/domain_unit "wikilink") and the
columns represent [attributes](/attribute "wikilink") of that [domain
unit](/domain_unit "wikilink").

examples:

[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> name           (province)`
[`attribute`](/attribute "wikilink")<nr_inh>` inhabitants    (province)`
[`attribute`](/attribute "wikilink")<m2>`     surface        (province)`
[`attribute`](/attribute "wikilink")<rdc>`    geometry (poly, province) // `<span style="color:#008800">` poly (short for polygon) is a `[`composition`` ``type`](/Composition "wikilink")` needed to inform the GeoDMS the coordinates need to be interpreted as a polygon.`

Except from attributes, a [data item](/data_item "wikilink") can also be
a [parameter](/parameter "wikilink"). A
[parameter](/parameter "wikilink") is a [data
item](/data_item "wikilink") with a [domain
unit](/domain_unit "wikilink") of just one row (one value). For a
[parameter no](/Parameter "wikilink") [domain
unit](/DomainUnit "wikilink") has to be configured.

### structuring items

[GeoDMS](/GeoDMS "wikilink") configurations tend to have a lot of [data
items](/data_item "wikilink"). To structure a configuration, we use
structuring [tree items.](/Tree_item "wikilink")

[Attribute](/Attribute "wikilink")s with the same [domain
unit](/domain_unit "wikilink") are often grouped together, using
[containers](/container "wikilink") or [units](/Unit "wikilink"). They
can be compared to folders on your disk to group files together in a
hierarchical structure.

When you open the [GeoDMS GUI](/GeoDMS_GUI "wikilink") you'll see in the
tree view at the left, where all items are structured hierarchically,
comparable to folders and files in the Windows explorer.

examples:

[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> province: nrofrows = 12`
[`container`](/container "wikilink")` region`
`{`
`    `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> name           (province);`
`    `[`attribute`](/attribute "wikilink")<nr_inh>` inhabitants    (province);`
`    `[`attribute`](/attribute "wikilink")<m2>`     surface        (province);`
`    `[`attribute`](/attribute "wikilink")<rdc>`    geometry (poly, province);`
`}`

[`unit`](/unit "wikilink")`<`[`uint32`](/uint32 "wikilink")`> province: nrofrows = 12`
`{`
`    `[`attribute`](/attribute "wikilink")`<`[`string`](/string "wikilink")`> name;`
`    `[`attribute`](/attribute "wikilink")<nr_inh>` inhabitants;`
`    `[`attribute`](/attribute "wikilink")<m2>`     surface;`
`    `[`attribute`](/attribute "wikilink")<rdc>`    geometry (poly);`
`}`

The first example uses as a generic structuring element, the
[container](/container "wikilink"). In the second example, the
[unit](/unit "wikilink") is the [domain unit](/domain_unit "wikilink")
for the [attributes](/Attribute "wikilink") but also has the similar
structuring function.

As the unit is the [parent item](/parent_item "wikilink") and the
[domain unit](/domain_unit "wikilink") of all the configured attributes,
the [GeoDMS](/GeoDMS "wikilink") derives the domain unit for these
[attributes](/Attribute "wikilink") from the [parent
item](/parent_item "wikilink") and does not have to be configured.

Some basic syntax rules:

-   [Attribute](/Attribute "wikilink")s are configured with [values
    units](/Values_unit "wikilink") between \<\> characters in front of
    the [name](/Tree_item_name "wikilink") and [domain
    units](/Domain_unit "wikilink") between () characters after the
    [name](/Tree_item_name "wikilink").
-   [Subitems](/Subitem "wikilink") are configured between { }
    characters.
-   [Tree items](/Tree_item "wikilink") end with a ; character, unless
    they are are used as [parent item](/parent_item "wikilink")

*Reading tip: for more information see the section: [configuration
basics](/Configuration_Basics "wikilink")*

### expression

[Data items](/Data_item "wikilink") refer to actual data. This data can
be read from a [data source](/data_source "wikilink") or calculated with
an [expression](/expression "wikilink"). To configure an
[expression](/expression "wikilink") for an
[attribute](/attribute "wikilink"), use the following syntax:

[`attribute`](/attribute "wikilink")`<`[`ValuesUnit`](/ValuesUnit "wikilink")`> name (`[`DomainUnit`](/DomainUnit "wikilink")`) := `[`expression`](/expression "wikilink")`;`

We already learned that [attributes](/Attribute "wikilink") have a
[values unit](/values_unit "wikilink"), a
[name](/Tree_item_name "wikilink") and a [domain
unit](/domain_unit "wikilink"). More [properties](/Property "wikilink")
can be configured for a [tree item](/tree_item "wikilink") after the
colon (:).

An often configured [property](/property "wikilink") is the calculation
rule or [expression.](/Expression "wikilink") The '=' sign means after
the colon indicates an expression is configured, see the following
examples:

[`attribute`](/attribute "wikilink")<nr_inh>` inhabitants       (province) := sourcedata/provinces/inhabitants`[`[`](/Value "wikilink")`nr_inh[[/Value|<nowiki>]]];`
[`attribute`](/attribute "wikilink")<nr_inh>` inhabitants_const (province) := `[`const`](/const "wikilink")`(100`[`[`](/Value "wikilink")`nr_inh[[/Value|<nowiki>]]], province);`

[`parameter`](/parameter "wikilink")<float32>` some_calculation := 2f `[`*`](/Mul "wikilink")` 9f`[`^`](/Pow "wikilink")`2f `[`+`](/+ "wikilink")` 3f `[`*`](/Mul "wikilink")` sqrt(4f);`
[`parameter`](/parameter "wikilink")<float32>` some_condition   := A == 1f `[`?`](/Iif "wikilink")` B `[`:`](/Iif "wikilink")` C;`

The [expression](/expression "wikilink") for the *inhabitants* example
refers to another item (sourcedata/provinces/inhabitants), for instance
where data is read from a source file. The *\[nr_inh\]* part of the
[expression](/expression "wikilink") is a short notation of the
[value](/value "wikilink") function, used to convert the source
attribute to the requested [values unit](/values_unit "wikilink"):
*nr_inh*.

The [expression](/expression "wikilink") for the *inhabitants_const*
example results in a value of 100 for each value of the
[attribute:](/Attribute "wikilink") *inhabitants_const* in the domain
unit *provincie.*

The [expression](/expression "wikilink") for the first
[parameter](/parameter "wikilink") *some_calculation* shows some basic
[operators](/Operators_and_functions "wikilink") and [arithmetic
functions](/arithmetic_functions "wikilink"). The f character after each
number is shorthand for [value type](/Value_Type "wikilink")
[float32](/float32 "wikilink"). See the [value
type](/Value_Type "wikilink") table for all shorthand notations.

It is necessary to configure the [value type](/Value_Type "wikilink") of
each numeric value, otherwise the default value type uint32 is assumed
for values without a decimal separator and float64 with a decimal
separator.

In the expression of the second [parameter](/parameter "wikilink")
*some_condition,* a condition is used in an iif operator, with the
advised syntax '?' and ':'. Before the '?' a condition is configured of
which the outcome is true or false. The '?' says then this, and the ':'
says and else this.

*Reading tip: for an overview of all operators and functions see the
section: [operators and functions](/operators_and_functions "wikilink")*

## try it yourself!

In this exercise, you will learn to make calculations with the
[GeoDMS](/GeoDMS "wikilink") on [attributes](/attribute "wikilink") of
the same [domain](/Domain_unit "wikilink"):

-   Download the project
    [here](https://www.geodms.nl/downloads/GeoDMS_Academy/basics_single_domain.zip)
    and unzip the downloaded project file to a projDir like
    C:/prj/GeoDMSAcadamy.
-   Open the file *exercise.dms* (in the cfg subfolder of your
    downloaded project) with a [text
    editor](/Configuration_File_Editor "wikilink").
-   Note that at this point you don't have to understand every aspect of
    the .dms file, for instance reading of SourceData will be explained
    in [Module 2: Loading and storing data
    sources](/Module_2:_Loading_and_storing_data_sources "wikilink")

<!-- -->

-   Try to create the following [attribute](/attribute "wikilink")s in
    the Results [container](/container "wikilink"):
    -   the number of capitals per province (always the value 1 for each
        province);
    -   a province code, the first two characters of each province name,
        in uppercases (tip: look at the [String
        functions](/String_functions "wikilink"));
    -   a true or false value, indicating if a province has more than 1
        million inhabitants;
    -   to find out which province has the largest population density
        (tip: use the [Geometric
        function](/Geometric_functions "wikilink"):
        [area](/area "wikilink")).
-   Start the [GeoDMS GUI](/GeoDMS_GUI "wikilink"), open your
    configuration and make a table of all the new attributes.

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the [GeoDMS GUI](/GeoDMS_GUI "wikilink") in the cfg subfolder
of your downloaded project.

-   In case you are familiar with Python, see [GeoDMS through Python:
    Module 1](/GeoDMS_through_Python:_Module_1 "wikilink").

------------------------------------------------------------------------

[Go to **previous** module: Module 0: Install GeoDMS GUI and setup a
configuration](/Module_0:_Install_GeoDMS_GUI_and_setup_a_configuration "wikilink")
[Go to **next** module: Module 1a: Learning the basic concepts of
GeoDMS, naming items and
namespaces](/Module_1a:_Learning_the_basic_concepts_of_GeoDMS,_naming_items_and_namespaces "wikilink")