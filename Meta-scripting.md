![](https://github.com/ObjectVision/GeoDMS_Academy/wiki/images/academy.png)

*learning objective: learning how to use templates and for_each statements to write reusable and scalable GeoDMS configurations*

## introduction

As GeoDMS configurations grow in size and complexity, repeating the same model logic for multiple scenarios, datasets or time periods quickly becomes tedious and error-prone. Meta scripting addresses this by providing two powerful mechanisms:

- **Templates**: define reusable model logic once and instantiate it multiple times with different inputs.
- **for_each**: generate a set of tree items dynamically, based on a list or the contents of a data item.
- **indirect expression**

Together, these concepts bring a level of abstraction to GeoDMS scripting comparable to functions and loops in a general-purpose programming language. They are essential for writing clean, maintainable models and for scenario analyses where the same calculations need to be applied across many variants.

*Reading tip: for background on tree items, expressions and namespaces, see [Module 1](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-1,-Learning-the-basic-concepts-of-GeoDMS)*

---

## templates

### what is a template?

In GeoDMS, a **template** is a container of calculation rules (model logic) that includes at least one **case parameter** — an input whose value is not yet known at definition time. A template can be compared to a function in a programming language: the logic is defined once, and you call it with different arguments to produce different results.

The formal definitions:

> *A template is defined as a set of calculation rules (model logic) with at least one case parameter.*

> *A case is defined as an instantiated template with values set for each case parameter.*

### how to define a template

A template is defined using the `Template` keyword followed by the template name and a set of subitems enclosed in curly braces:

```
Template MyTemplate
{
  // begin case parameters
  attribute<float32> input_attribute (domain);
  // end case parameters

  attribute<float32> result (domain) := input_attribute * 2.0;
}
```

Key points:
- The **case parameters** are configured as the **first subitems** of the template, before any model logic.
- It is good practice to mark the beginning and end of the case parameters with comments, as shown above.
- Case parameters are not explicitly marked in the syntax; the convention of using comments makes the configuration much easier to read and maintain.
- Do not use existing GeoDMS [function names](https://geodms.nl/docs/operators-and-functions.html) as template names.

*Reading tip: for more information on case parameters, see the page: [case parameter](https://geodms.nl/docs/case-parameter.html)*

### default values for case parameters

A case parameter can optionally be given a default value via an expression or primary data:

```
Template MyTemplate
{
  // begin case parameters
  attribute<float32> input_attribute (domain) := const(0.0, domain);
  // end case parameters

  attribute<float32> result (domain) := input_attribute * 2.0;
}
```

If a default is set, the template can be instantiated without specifying a value for that parameter, and the default will be used. Values supplied at instantiation always override the defaults.

### case instantiation

To use a template, you create a **case instantiation**: a container whose expression calls the template name and provides values for each case parameter.

```
container Cases
{
  container scenario_A := MyTemplate(data/scenario_A_values);
  container scenario_B := MyTemplate(data/scenario_B_values);
  container scenario_C := MyTemplate(data/scenario_C_values);
}
```

Each instantiation creates a separate subtree with all the items defined in the template, but calculated using the supplied case parameter values. This makes it straightforward to compare results across scenarios within the GeoDMS GUI.

*Reading tip: for more information, see the page: [case instantiation](https://geodms.nl/docs/case-instantiation.html)*

### a practical template example

The following example defines a template that calculates accessibility scores for a given set of facilities, then aggregates the results to multiple spatial levels:

```
Template CalcAccessibility
{
  // begin case parameters
  attribute<meter>  dist_to_facility (residential/vbo);
  parameter<string> facility_label;
  // end case parameters

  attribute<meter>  dist_clipped (residential/vbo) := min_elem(dist_to_facility, 5000[meter]);

  container by_neighbourhood := AggregateToNeighbourhood(dist_clipped);
  container by_municipality  := AggregateToMunicipality(dist_clipped);
}

container Accessibility
{
  container supermarket    := CalcAccessibility(distances/supermarket,    'Supermarket');
  container general_pract  := CalcAccessibility(distances/general_pract,  'GP');
  container primary_school := CalcAccessibility(distances/primary_school, 'Primary school');
}
```

Because all three cases use the same template, a change to the model logic (e.g. changing the clipping distance) only needs to be made in one place.

### nesting templates

Templates can call other templates. This allows you to build up a hierarchy of reusable components:

```
Template AggregateToNeighbourhood
{
  // begin case parameters
  attribute<meter> dist_values (residential/vbo);
  // end case parameters

  attribute<meter> mean_dist (neighbourhoods) := mean(dist_values, residential/neighbourhood_rel);
}
```

The template `CalcAccessibility` in the example above calls `AggregateToNeighbourhood` and `AggregateToMunicipality`, which are themselves templates. This nested structure is a common pattern in larger GeoDMS models.

---

## for_each and for_each_ind

### what is for_each?

Where templates allow you to instantiate the same logic for a manually specified set of cases, **for_each** goes one step further: it generates a set of tree items automatically, based on the values occurring in a data item of a domain unit.

> *The for_each group represents a family of functions used to generate a set of items for each element of a domain unit.*

This is the GeoDMS equivalent of a loop: instead of writing out `container year_2000 := ...`, `container year_2010 := ...`, `container year_2020 := ...` by hand, you define the logic once and let for_each create the containers for each element in a `years` domain unit.

### for_each_ind: the modern variant

Since GeoDMS version 7.163, the original `for_each` family of functions is gradually being replaced by the more flexible **`for_each_ind`** function. The suffix `_ind` stands for *indirect*: the function's options are passed as a string in the first argument, rather than being encoded in the function name itself.

It is recommended to use `for_each_ind` in new configurations. The older `for_each_*` variants are still supported for backwards compatibility.

### syntax

**for_each (legacy)**:
```
container result := for_each_<options>(name_attribute, ...other arguments...);
```

**for_each_ind (recommended)**:
```
container result := for_each_ind('<options>', name_attribute, ...other arguments...);
```

The `options` string controls which arguments the function expects. The possible option characters are:

| Character | Meaning |
| --- | --- |
| **n** | name for each new item (always required, and always first) |
| **e** | expression for each new item |
| **t** | template to be instantiated for each new item |
| **d**[n] | domain unit; optional **n** if units come from a named container |
| **v**[n] | values unit; optional **n** if units come from a named container |
| **l** | label property |
| **d** | description property |
| **a**[t] | storagename; optional **t** for storage type |
| **s** | sqlstring property |
| **c** | cdf property |
| **u** | url property |

The `|` in the notation `[e|t]` means exactly one of the two must be selected: either an expression (`e`) or a template (`t`), but not both.

### example 1: simple parameters from a domain

Generate a parameter for each province, with the number of inhabitants as its value:

```
container regions := for_each_ind(
     'nedvld'                                  // options: name, expression, domain, values, label, description
    ,Relational/Region/Name                    // name attribute
    ,'Relational/Region/NrInhabitants[rel]'    // expression (indirect)
    ,void                                      // domain unit
    ,uint32                                    // values unit
    ,Relational/Region/Label                   // label
    ,Relational/Region/Descr                   // description
);
```

Given this input domain:

| Name | NrInhabitants | Label | Descr |
| --- | --- | --- | --- |
| NoordHolland | 550 | | |
| ZuidHolland | 1025 | | |
| Utrecht | 300 | | |
| NoordBrabant | 300 | | |
| Gelderland | 0 | | |

The result is a container `regions` with a parameter for each province, named after the province, containing the number of inhabitants.

Note the indirect expression syntax: `'Relational/Region/NrInhabitants[rel]'` is a *string* that GeoDMS evaluates in the context of each generated item. The placeholder `[rel]` refers to the index of the current element in the domain unit.

*Reading tip: for more information on indirect expressions, see the page: [indirect expression](https://geodms.nl/docs/indirect-expression.html)*

### example 2: reading files dynamically

Generate an attribute for each factor by reading a `.tif` file per factor:

```
container FactorData := for_each_ind(
     'ndvnda'                                          // options: name, domain, values (named container), description, storagename
    ,MetaData/Factors/Name                             // name attribute
    ,Geography/Albers1kmGrid                           // domain unit
    ,Units                                             // container where values units are found
    ,MetaData/Factors/ValuesUnit                       // values unit (looked up in Units container)
    ,MetaData/Factors/Descr                            // description
    ,'%sourceDataProjDir%/' + FileName + '.tif'        // storage name
);
```

This is a common pattern when working with a large collection of raster files that share the same spatial domain but have different value types. The metadata (names, units, file paths) is stored in a small lookup table, and `for_each_ind` generates the reading configuration automatically.

### example 3: using a template with for_each_ind

When the generated items need subitems of their own, a **template** is used instead of an expression. The `t` option triggers this:

```
Template YearTemplate
{
  // begin case parameters
  parameter<string> year_name;
  // end case parameters

  attribute<uint32> population (grid) :=
      read(gridDomain, '%SourceDataDir%/pop/' + year_name + '.tif', gdal.grid);

  attribute<uint32> pop_per_municipality (municipalities) :=
      sum(population, grid/municipality_rel);
}

container PopulationByYear := for_each_ind(
     'nt'                   // options: name, template
    ,period/Name            // name attribute (e.g. '2000', '2010', '2020', '2030')
    ,YearTemplate           // template to instantiate
);
```

The result is a container `PopulationByYear` with a subcontainer for each year, each containing a `population` grid and a `pop_per_municipality` attribute.

### example 4: reading shapefiles per category

```
container Read_Shapefiles := for_each_ind(
     'nxat'
    ,Classifications/Services/name
    ,uint32
    ,'%ProjDir%/Data/src/' + Services/name + '_selection.shp'
    ,'gdal.vect'
);
```

Here `x` specifies the value type directly (rather than looking it up from a container), and `at` sets both the storage name and the storage type.

### be aware: performance

The evaluation of a `for_each_ind` (and its predecessors) is triggered when the GeoDMS GUI generates the meta/scheme information for the tree — i.e. when you expand items in the tree view. If the `name` argument or any other argument depends on reading large primary data files or performing complex calculations, this can make the tree view slow to expand.

**Advice**: keep the arguments to `for_each_ind` as lightweight as possible. Use small metadata tables (e.g. a simple list of names stored as a parameter or in a small FSS file) rather than deriving names from large datasets.

### asitemname

The attribute used as the `name` argument must contain values that are valid as GeoDMS item names (alphanumeric and underscores only, not starting with a digit). If your names contain spaces or other special characters, use the [`asitemname`](https://geodms.nl/docs/asitemname.html) function to convert them:

```
container results := for_each_ind(
     'ne'
    ,asitemname(MyDomain/RawNames)
    ,'some_expression[rel]'
);
```

---

## combining templates and for_each_ind

Templates and `for_each_ind` are most powerful when combined. A common pattern in real-world GeoDMS models is:

1. Define a template that captures the full analysis for one scenario or dataset.
2. Use `for_each_ind` to instantiate that template for each element of a scenario domain unit.

```
Template ScenarioAnalysis
{
  // begin case parameters
  parameter<string> scenario_name;
  // end case parameters

  attribute<float32> suitability (grid) :=
      read(gridDomain, '%ProjDir%/suitability/' + scenario_name + '.tif', gdal.grid);

  attribute<float32> mean_suitability_per_region (regions) :=
      mean(suitability, grid/region_rel);
}

container Scenarios := for_each_ind(
     'nt'
    ,ScenarioList/name
    ,ScenarioAnalysis
);
```

This approach scales gracefully: adding a new scenario requires only adding a row to `ScenarioList`, with no changes to the analysis logic.

---

## try it yourself!

In this exercise, you will apply templates and `for_each_ind` to refactor a configuration that repeats the same analysis logic for multiple land-use types.

- Download the project [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip) and unzip to a folder like *C:/prj/GeoDMSAcademy*.
- Open the file *exercise.dms* in the `GeoDMS_Academy\meta_scripting\cfg` subfolder with the GeoDMS GUI.
- The configuration currently contains three separate containers — `residential`, `commercial` and `industrial` — each with an identical set of calculations applied to different input data. The code works correctly but is highly repetitive.

We ask you to refactor the configuration by:

1. Defining a template that captures the shared calculation logic. Which items are the case parameters?
2. Replacing the three containers with three case instantiations of your new template.
3. **(Advanced)** Add a metadata table `LandUseTypes` with the names and file paths for each land-use type, and use `for_each_ind` to generate the three cases automatically.

Check your result against the *result.dms* file in the same subfolder.

---

Go to **previous** module: [Module 2, Loading and storing data sources](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-2,-Loading-and-storing-data-sources)

Go to **next** module: [Module 3, Basic analyses with vector data](https://github.com/ObjectVision/GeoDMS_Academy/wiki/Module-3,-Basic-analyses-with-vector-data)

*GeoDMS Academy*

© Object Vision BV
