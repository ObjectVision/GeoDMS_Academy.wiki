[[images/academy.png]] [[images/basics.png]]

*learning objective: learning key concepts of the GeoDMS and work with
expressions on attributes of the same domain*

## key concepts

We start with some key concepts, fundamental to understand the
[GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink").

The GeoDMS structures all elements for modelling
in a hierarchical structure (a tree). Therefore all items are called
[tree items. Each tree item has a](https://github.com/ObjectVision/GeoDMS/wiki/Tree_item "wikilink")
[name.](https://github.com/ObjectVision/GeoDMS/wiki/Naming_conventions "wikilink")

Tree items can have different roles, we will
discuss them in the different modules. Items that refer to data, with
which calculations can be made, are called [data
items](https://github.com/ObjectVision/GeoDMS/wiki/Data_item "wikilink").

### data item

Every data item item has:

-   a [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/domain_unit "wikilink"), which defines the entity
    (the table). For example, we have a data set with provinces in the
    Netherlands. As the Netherlands has 12 provinces, the domain unit has 12 rows, one row for each
    province. For this domain unit we have
    data about each province: for example: name, number of inhabitants,
    surface, and [geometry](https://github.com/ObjectVision/GeoDMS/wiki/geometry "wikilink"). In the
    GeoDMS, these are different
    [attribute](https://github.com/ObjectVision/GeoDMS/wiki/attribute "wikilink")s for the same domain unit: province.

attribute refer to data, which can be numbers,
text, booleans or coordinates. To inform the
GeoDMS about the kind of data, each data item has also:

-   a [values unit](https://github.com/ObjectVision/GeoDMS/wiki/values_unit "wikilink"), which defines the [value
    type](https://github.com/ObjectVision/GeoDMS/wiki/Value_Type "wikilink") and the [metric](https://github.com/ObjectVision/GeoDMS/wiki/metric "wikilink").
    The Value_Type defines the type of values (string, integer, boolean), the metric the semantic of the values (meter, second, euro).

So, if we would see a data set as a table, the number of rows (and its
fixed order) is he domain unit and the
columns represent attribute of that domainunit

examples:
<pre>
attribute&lt;string&gt; name           (province);
attribute&lt;nr_inh&gt; inhabitants    (province);
attribute&lt;m2&gt;     surface        (province);
attribute&lt;rdc&gt;    geometry (poly, province); //<I>poly indicates coordinates need to be interpreted as a polygon.</I>
</pre>

Except from attributes, a data item can also be
a [parameter](https://github.com/ObjectVision/GeoDMS/wiki/parameter "wikilink"). A
parameter is a data item with a domain unit of just one row (one value). For a
paramegter no domain unit has to be configured.

### structuring items

GeoDMS configurations tend to have a lot of data items. To structure a configuration, we use
structuring tree items.

[Attribute](https://github.com/ObjectVision/GeoDMS/wiki/Attribute "wikilink")s with the same domain unit are often grouped together, using
[containers](https://github.com/ObjectVision/GeoDMS/wiki/container "wikilink") or [units](https://github.com/ObjectVision/GeoDMS/wiki/Unit "wikilink"). They
can be compared to folders on your disk to group files together in a
hierarchical structure.

When you open the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink") you'll see in the
tree view at the left, where all items are structured hierarchically,
comparable to folders and files in the Windows explorer.

examples:

<pre>unit&lt;uint32&gt; province: nrofrows = 12 
container region
{
   attribute&lt;string&gt; name             (province);
   attribute&lt;nr_inh&gt; inhabitants      (province);
   attribute&lt;m2&gt;     surface          (province);
   attribute&lt;rdc&gt;    geometry   (poly, province);
}</pre>

<pre>unit&lt;uint32&gt; province: nrofrows = 12 
{
   attribute&lt;string&gt; name;
   attribute&lt;nr_inh&gt; inhabitants;
   attribute&lt;m2&gt;     surface;
   attribute&lt;rdc&gt;    geometry (poly);
}</pre>

The first example uses as a generic structuring element, the
container. In the second example, the unit is the domain unit
for the attribute but also has the similar structuring function.

As the unit is the [parent item](https://github.com/ObjectVision/GeoDMS/wiki/parent_item "wikilink") and the
domain unit of all the configured attributes,
the GeoDMS derives the domain unit for these
attribute from the parent item and does not have to be configured.

Some basic syntax rules:

-   Attributes are configured with values units between \<\> characters in front of
    the [name](https://github.com/ObjectVision/GeoDMS/wiki/Tree_item_name "wikilink") and domain units between () characters after the
    [name](https://github.com/ObjectVision/GeoDMS/wiki/Tree_item_name "wikilink").
-   [Subitems](https://github.com/ObjectVision/GeoDMS/wiki/Subitem "wikilink") are configured between { }
    characters.
-   Tree items end with a ; character, unless
    they are are used as parent item.

*Reading tip: for more information see the section: [configuration
basics](https://github.com/ObjectVision/GeoDMS/wiki/Configuration_Basics "wikilink")*

### expression

Data items refer to actual data. This data can
be read from a [data source](https://github.com/ObjectVision/GeoDMS/wiki/data_source "wikilink") or calculated with
an [expression](https://github.com/ObjectVision/GeoDMS/wiki/expression "wikilink"). To configure an
expression for an attribute, use the following syntax:

<pre>attribute&lt;ValuesUnit&gt; name (DomainUnit) := <I>expression</I>;</pre>

We already learned that attribute have a values unit, a name and a domain unit. More [properties](https://github.com/ObjectVision/GeoDMS/wiki/Property "wikilink")
can be configured for a tree item after the colon (:).

An often configured [property](https://github.com/ObjectVision/GeoDMS/wiki/property "wikilink") is the calculation
rule or expression. The '=' sign means after the colon indicates an expression is configured, see the following
examples:

<pre>
attribute&lt;nr_inh&gt; inhabitants       (province) := sourcedata/provinces/inhabitants[nr_inh];
attribute&lt;nr_inh&gt; inhabitants_const (province) := const(100[nr_inh], province);

parameter&lt;float32&gt; some_calculation := 2f * 9f^2f + 3f * sqrt(4f);
parameter&lt;float32&gt; some_condition   := A == 1f ? B : C;
</pre>

The expression for the *inhabitants* example
refers to another item (sourcedata/provinces/inhabitants), for instance
where data is read from a source file. The *\[nr_inh\]* part of the
expression is a short notation of the
[value](https://github.com/ObjectVision/GeoDMS/wiki/value "wikilink") function, used to convert the source
attribute to the requested values unit: *nr_inh*.

The expression for the *inhabitants_const*
example results in a value of 100 for each value of the
[attribute:](https://github.com/ObjectVision/GeoDMS/wiki/Attribute "wikilink") *inhabitants_const* in the domain
unit *provincie.*

The expression for the first
parameter *some_calculation* shows some basic
[operators](https://github.com/ObjectVision/GeoDMS/wiki/Operators_and_functions "wikilink") and [arithmetic
functions](https://github.com/ObjectVision/GeoDMS/wiki/arithmetic_functions "wikilink"). The f character after each
number is shorthand for [value type](https://github.com/ObjectVision/GeoDMS/wiki/Value_Type "wikilink")
[float32](https://github.com/ObjectVision/GeoDMS/wiki/float32 "wikilink"). See the [value
type](https://github.com/ObjectVision/GeoDMS/wiki/Value_Type "wikilink") table for all shorthand notations.

It is necessary to configure the value type of each numeric value, otherwise the default value type uint32 is assumed
for values without a decimal separator and float64 with a decimal separator.

In the expression of the second parameter
*some_condition,* a condition is used in an iif operator, with the
advised syntax '?' and ':'. Before the '?' a condition is configured of
which the outcome is true or false. The '?' says then this, and the ':'
says and else this.

*Reading tip: for an overview of all operators and functions see the
section: [operators and functions](https://github.com/ObjectVision/GeoDMS/wiki/operators_and_functions "wikilink")*

## try it yourself!

In this exercise, you will learn to make calculations with the
GeoDMS on attribute of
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

-   Try to create the following Attributes in
    the Results container:
    -   the number of capitals per province (always the value 1 for each
        province);
    -   a province code, the first two characters of each province name,
        in uppercases (tip: look at the [String
        functions](https://github.com/ObjectVision/GeoDMS/wiki/String_functions "wikilink"));
    -   a true or false value, indicating if a province has more than 1
        million inhabitants;
    -   to find out which province has the largest population density
        (tip: use the [Geometric
        function](https://github.com/ObjectVision/GeoDMS/wiki/Geometric_functions "wikilink"):
        [area](https://github.com/ObjectVision/GeoDMS/wiki/area "wikilink")).
-   Start the [GeoDMS GUI](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_GUI "wikilink"), open your
    configuration and make a table of all the new attributes.

First try to figure it out yourself. The configuration with the results
is also available in the downloaded project, just open the *result.dms*
file with the GeoDMS GUI in the cfg subfolder of your downloaded project.

-   In case you are familiar with Python, see [GeoDMS through Python:
    Module 1](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS_through_Python:_Module_1 "wikilink").

------------------------------------------------------------------------

[Go to **previous** module: Module 0: Install GeoDMS GUI and setup a
configuration](/Module_0:_Install_GeoDMS_GUI_and_setup_a_configuration "wikilink")
[Go to **next** module: Module 1a: Learning the basic concepts of
GeoDMS, naming items and
namespaces](/Module_1a:_Learning_the_basic_concepts_of_GeoDMS,_naming_items_and_namespaces "wikilink")