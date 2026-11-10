![](images/academy.png)

*learning objective: How to use the GeoDMS to calculate with networks*

## introduction

In this module, we will use the OpenStreetMap road network, population data and the train stations of the province of Utrecht, to calculate the number of people that can be reached within a set amount of time by car from each station. However, first, we must prepare the network since the downloaded OSM is just a set of lines with a typology. We must make sure that the network is connected and, therefore, we connect the origin and destination point sets to the network. For this purpose, we use a script that is quite extensive but necessary. In this section, you will build the script needed, and be guided through the more complex aspects of the script. In that way, you will be able to understand the different steps and begin to understand the GeoDMS logic behind it.

Before we begin, if you haven't downloaded the configuration yet, you can find it [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip). Open the configuration *GeoDMS_Academy-main/networks_car/cfg/exercise.dms*. The worked-out answer is *GeoDMS_Academy-main/networks_car/cfg/result.dms*.

## adding data

For this example, we will calculate the number of people that can be reached within a set amount of time by car from each train station. For that, we need several components: a point data set containing train stations, a point set with population data, and an arc data set of a car network. All three cover the province of Utrecht.

Go to the configuration file. Here, you'll see an empty SourceData container in which you will create three units: *Inhabitants*, *Train_stations*, and *Car_network.* All three are read from a GeoPackage with the StorageType *gdal.vect*. If you are not sure how to configure this, look at [[Module 2, Loading and storing data sources]].

1.  *Inhabitants*, pointset in GeoPackage format, located at %ProjDir%/Data/Inwoners_2019_500m.gpkg. You should configure four [attribute](https://github.com/ObjectVision/GeoDMS/wiki/Attribute)s in this [unit](https://github.com/ObjectVision/GeoDMS/wiki/Unit):
    1.  *geometry*, with a rdc [ValuesUnit](https://github.com/ObjectVision/GeoDMS/wiki/ValuesUnit).
    2.  *Inhabitants_2019*, the number of inhabitants in 2019, with an [int32](https://github.com/ObjectVision/GeoDMS/wiki/Int32) [Value Type](https://github.com/ObjectVision/GeoDMS/wiki/Value-type).
    3.  *label*, with a String Value Type.
    4.  *name*, with a String Value Type and the expression *label* (this is not strictly necessary, but the conversion of the OD matrix to a wide format further on uses the *name* of the origins and destinations).
2.  *Train_stations*, pointset in GeoPackage format, located at %ProjDir%/Data/Train_stations_2019.gpkg
    1.  *geometry*, with a rdc ValuesUnit.
    2.  *label*, with a [String](https://github.com/ObjectVision/GeoDMS/wiki/String) Value Type.
    3.  *name*, with a String Value Type and the expression *label*.
3.  *Car_network*, arc set in GeoPackage format, located at %ProjDir%/Data/car_network_20210803_NL.gpkg
    1.  *geometry*, which is an arc set (`attribute<rdc> geometry (arc);`), with a rdc ValuesUnit.
    2.  *roadtype*, with the ValuesUnit *classifications/OSM/roadtype*.
    3.  *max_speed*, the maximum speed, with the ValuesUnit *km_hr*.

## setting up the analysis

Next, head to the analysis [container](https://github.com/ObjectVision/GeoDMS/wiki/Container). Here, create three units named *org, dest,* and *network*. We create those to make the input for the analysis easier to change and more robust to changes. They are simply redirections to the origin and destination domains that you have configured in the SourceData. The Value Type should be equal to the one configured in the SourceData, in this case [uint32](https://github.com/ObjectVision/GeoDMS/wiki/Uint32). The expression is simply a redirection, so the path of the domain, i.e. *SourceData/Train_stations*.

In this way, you can access sub-items from *SourceData/Train_stations* by simply referring to, for example, *org/geometry*. This is not necessary, but makes the code shorter and, more importantly, it makes the code more versatile and easier to change. When, for example, you change the origin point set to something else. Only the unit *org* has to change instead of all the references to items in *org*.

Furthermore, we will create a parameter, *MaxTravelTime*, that will be used later to refer to the number of seconds we want the maximum travel time to be. Since we are going to express it in seconds, the ValuesUnit should also indicate seconds. Look in the container with units to see which ones are already configured. In this case, we want the maximum travel time to be 30 minutes, so 1800 seconds. Just typing 1800 as the expression will give an error. As you might have read before, that would result in the default Value Type uint32. To make it seconds, you could type *value(1800, s)*, or the shorter version *1800\[s\]*. Both methods convert the uint32 number 1800 to a number with the ValuesUnit *s.*

`parameter<s> MaxTravelTime := 1800[s]; // 1800 seconds is 30 minutes`

Now, it is time to create the network. For this, we will make use of a template that is already present in your downloaded project folder. It is called *MakeNetwork* and is located in the container *Templates*, in the file *GeoDMS_Academy-main/networks_car/cfg/exercise/templates.dms*. This template is quite complex to go over at this stage. However, if you are interested to see how it works, look here: [[Deepening I, How to make a network]].

What we are going to do is simply use that [template](https://github.com/ObjectVision/GeoDMS/wiki/Template). This is called *template instantiation*. 
A template is a set of calculation rules with at least one [case parameter](https://github.com/ObjectVision/GeoDMS/wiki/Case-parameter). In this case, the calculation rules create a usable network. This specific template needs seven arguments:

1.  The origin domain
2.  The destination domain
3.  The network domain
4.  The path to the origin point geometry
5.  The path to the destination point geometry
6.  The path to the network arc geometry
7.  A string value that indicates which transportation mode we are going to use. In this example, we will use the car.

A template is always instantiated using a container, and then the template name is followed by all its arguments. In this case, this will look like this:

```
container NetworkSpec := templates/MakeNetwork(
    org  
  , dest
  , network
  , org/geometry
  , dest/geometry
  , network/geometry
  , 'car'
);
```

The template *MakeNetwork* passes along the configured set of case parameters. This particular template needs 7 case parameters. What case parameters are needed is configured at the beginning of the template itself and looks like this:

```
template MakeNetwork
{  
   // begin case parameters  
   unit<uint32> orgDomain;  
   unit<uint32> destDomain;  
   unit<uint32> roadDomain;  
  
   attribute<rdc> orgLocations  (orgDomain);
   attribute<rdc> destLocations (destDomain);
   attribute<rdc> roads         (arc, roadDomain);
  
   parameter<string> network_type;
    // end case parameters 
  
   ...  
}
```

So, this template interprets the first seven arguments as these units/attributes/parameters. Within this template, you can refer to these case parameters as you would refer to any other item.

<big>**If you want to deep dive into how the network is created, go to the following page: [[Deepening I, How to make a network]]. Otherwise, we skip that part for now and continue with the created network.**</big>

## using an impedance algorithm

So, at this point, the network is created. We have roads, origin points, destination points, and roads connecting both pointsets to the road network. Furthermore, we have created a link set of each road segment and its corresponding impedance (or travel speed). With this done, we can actually begin the analysis. The first analysis we will do is calculate the number of people that can be reached from each train station within 30 minutes. For this case, we will use an [impedance algorithm](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-general) (we will not go into detail at this point), which is specified with a couple of options: a string with several settings separated by a semi-colon; additional settings for an option are specified using a colon. This string is followed by seven arguments separated by a comma:

```
impedance_matrix_od64('bidirectional(link_flag);startPoint(Node_rel);endPoint(Node_rel);cut(OrgZone_max_imp);od:OrgZone_rel,DstZone_rel'
```

1.  The first argument is *bidirectional(link_flag)*; this tells the algorithm that all roads are bidirectional except those specified using the *link flag*. The term between brackets shows that we need to give it some value. So, we give an argument which tells it which segments are not bidirectional. Those are the links that are motorways or motorway links.
2.  The second argument, *startPoint(Node_rel)*, tells the algorithm the index number of the origin points, the *nr_orgNode*.
3.  Third, *endPoint(Node_rel)*, these are the index numbers of the destination points, the *nr_destNode*.
4.  Fourth, *cut(OrgZone_max_imp)*, in this analysis, we want the algorithm to stop at a certain value. We want to know how many destinations can be reached within a set amount of time. So, we cut the search short at the maximum time (impedance) from the origin location.
5.  And lastly, *od:OrgZone_rel,DstZone_rel*, this argument tells the algorithm what information we want to see as output. In this case, we want to have for each origin point the reached destinations. So we ask for the *OrgZone_rel* and the *DstZone_rel*.

After the string with options, the arguments are listed. The first three are always required, no matter which settings you use: impedance, F1 and F2. 
That is the impedance (travel time in seconds) over a link (a connection between two points), and the F1 and F2 are the beginning and endpoints of said link. Then, the four arguments that are needed for the specified options we gave (the ones between brackets) are *link_flag*, *nr_orgNode*, *nr_destNode*, and *MaxTravelTime*.

```
unit<uint64> Dijkstra_cut :=
impedance_matrix_od64('bidirectional(link_flag);startPoint(Node_rel);endPoint(Node_rel);cut(OrgZone_max_imp);od:OrgZone_rel,DstZone_rel'
  , NetworkSpec/OrgToDest/impedance
  , NetworkSpec/OrgToDest/F1
  , NetworkSpec/OrgToDest/F2
//////
  ,    NetworkSpec/OrgToDest/LinkSet/roadtype != classifications/OSM/roadtype/V/motorway
    && NetworkSpec/OrgToDest/LinkSet/roadtype != classifications/OSM/roadtype/V/motorway_link
  , NetworkSpec/OrgToDest/nr_orgNode  
  , NetworkSpec/OrgToDest/nr_destNode 
  , MaxTravelTime
);
```

This operator now creates two attributes: *OrgZone_rel* and *DstZone_rel*, as already explained above. These two items provide a lot of information that is not that convenient. So first, inside the unit *Dijkstra_cut*, we make a relation from the *DstZone_rel* to the real destination points in order to visualise them properly:

```
attribute<int32> Inhabitants := dest/Inhabitants_2019[DstZone_rel];
```

And then we sum the number of inhabitants reached from each origin point, by summing over the *OrgZone_rel*:

```
attribute<int32> Inhabitants_org (org) := sum(Inhabitants, OrgZone_rel);
```

In the GeoDMS GUI, double-click on this last item (Inhabitants_org). After a few seconds, it shows for each train station the number of people that can be reached by car within a 30-minute drive. If you are knowledgeable about Dutch topography/infrastructure, you can assess whether the outcome seems plausible. Keep in mind that the network and the population points of this exercise cover only the province of Utrecht, so stations near its edge, such as Rhenen and Abcoude, reach fewer people than they would in a national network. And compare Hoevelaken with Amersfoort, right next to it: they reach about the same number of people. That is not self-evident. The nearest road to Hoevelaken station is the A1 motorway, 31 m away, while the nearest ordinary road is 78 m away. Connected to the A1, the station would start every trip on the motorway, in one direction only, and reach nobody. The template therefore connects each point to the nearest road that is not a motorway, see [[Deepening I, How to make a network]].

## Calculating other impedance applications

There are many other applications for the impedance algorithm available within GeoDMS. For a full overview, look at [Network functions](https://github.com/ObjectVision/GeoDMS/wiki/Network-functions). In this section, you will explore several variants.

### Full OD matrix

For the next analysis, we will calculate a full origin-destination matrix. So, the travel time from each origin to each destination. For this, we use the same inputs as before. Remember that if we want to have the travel time from each origin to each destination, the output is quickly going to explode in size. In this case, we have 33 train stations and 3,024 population points. So that results in 33 \* 3,024 = 99,792 origin-destination-pairs.

The [impedance options](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-options) that we will use for this application are slightly different than in the previous assignment. We omit the *cut* option since we want to know the travel time to each destination regardless of how long it will take. And we add the output option *impedance* to *od*. Configure the rest yourself and see if you get what we need! Like the previous one, this calculation takes only a few seconds.

By now, it should have created three attributes: *impedance, OrgZone_rel,* and *DstZone_rel.* As mentioned earlier, we now have almost 100,000 rows of information. This is not very convenient, and if you have experience with OD matrices, you are probably more interested in data in a *wide format* instead of the now-displayed *long format*. So, let's convert it to something more usable that can also be exported to other applications. To see how that can be achieved, look at [convert long to wide format](https://github.com/ObjectVision/GeoDMS/wiki/Convert-OD-long-to-wide-format).

With the GeoDMS, many OD matrices have been calculated; a nice example is the PC4 travel time matrix for Nederland van Boven (VPRO).

### Travel time to reach a number of inhabitants

We can also invert the first impedance variant we made. Instead of calculating how many inhabitants we can reach within a set amount of time, we can calculate how long it will take to reach a certain amount of people. We used the option *cut* to cut off the allowed travel time. Now we will use the option *limit* to limit the number of inhabitants that we can reach. Limit the number of inhabitants to, for example, 10,000. To get the travel time itself, add the option *max_imp* to the startPoint section, *startPoint(Node_rel):max_imp*: it produces a subitem *OrgZone_MaxImp* with, for each origin zone, the maximum impedance of the destinations it reached. Combined with *limit*, that is the travel time needed to reach 10,000 inhabitants.

Try it yourself! Look through the impedance documentation in [impedance options, section filters](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-options#filters) to find out which options you should be using.

### Travel time to the nearest train station

Instead of looking at the travel time to multiple destinations, we may also be interested in finding the nearest destination and getting feedback on how long it takes to travel there.

Instead of using the *impedance_matrix*, we now use the *impedance_table* variant. This variant differs from the matrix variants in two ways (see [Impedance functions](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-functions)):

1.  All startPoints are considered to belong to a single origin zone.
2.  The result is not a unit with od-pairs, but a single [attribute](https://github.com/ObjectVision/GeoDMS/wiki/Attribute): for each node in the network, it contains the impedance of the shortest route from the *nearest* startPoint.

That is exactly what we need here, with one twist: we configure the *train stations* as the startPoints. Since our network is bidirectional (apart from the motorways, which the *link_flag* argument takes care of), the travel time from the nearest station to a node is the same as the travel time from that node to the nearest station.

The options string only needs the sections *bidirectional(link_flag)* and *startPoint(Node_rel)*. After the three obligatory arguments (the impedance, F1 and F2) follow the two additional arguments announced between brackets: the *link_flag* condition and the index numbers of the origin nodes. In the result configuration, this attribute and the next one are in the container *Dijkstra_nearest*:

```
attribute<s> TraveltimeToNearestDest (NetworkSpec/OrgToDest/NodeSet) :=
impedance_table('bidirectional(link_flag);startPoint(Node_rel)'
  , NetworkSpec/OrgToDest/impedance
  , NetworkSpec/OrgToDest/F1
  , NetworkSpec/OrgToDest/F2
//////
  ,    NetworkSpec/OrgToDest/LinkSet/roadtype != classifications/OSM/roadtype/V/motorway
    && NetworkSpec/OrgToDest/LinkSet/roadtype != classifications/OSM/roadtype/V/motorway_link
  , NetworkSpec/OrgToDest/nr_orgNode  
);
```

Note that we configure the result as an attribute this time, not as a unit. Since we did not specify any endPoints, every node is considered a separate destination zone. The resulting attribute therefore has the *NodeSet* (the set of unique network nodes that the *MakeNetwork* template created) as its [domain unit](https://github.com/ObjectVision/GeoDMS/wiki/Domain-unit), and the values unit of the impedance argument (seconds) as its [ValuesUnit](https://github.com/ObjectVision/GeoDMS/wiki/ValuesUnit).

The last step is to relate this per-node result back to our population points, using the same node relation we used before as an [index](https://github.com/ObjectVision/GeoDMS/wiki/Lookup):

```
attribute<s> TraveltimeToNearestDest_perDest (dest) := TraveltimeToNearestDest[NetworkSpec/OrgToDest/nr_destNode];
```

Double-click on this item and check the result in the map view: for each population point, the car travel time to the nearest train station. For more background on this application, see [Impedance example origin to nearest destination](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-example-origin-to-nearest-destination).

The result configuration goes one step further, as an extra, in the container *Dijkstra_nearest/Interpolate*. It sums the travel times and the number of population points per cell of a 500 m grid (*Geography/grid_500m*), spreads both sums over the neighbouring cells with the [potential](https://github.com/ObjectVision/GeoDMS/wiki/Potential) function, with a weight that decreases to zero at 5 km, and divides the two. The result, *Interpolated*, is a map of the travel time to the nearest station that also covers the cells between the population points. Grids and *potential* are explained in [[Module 5, Basic analyses with grid data]].

### What else?

What other network analyses would be interesting to you? Let me know via [email](mailto:jclaassens@objectvision.nl)!

------------------------------------------------------------------------

Go to **previous** module: [[Module 5, Basic analyses with grid data]]

Go to **next** module: [[Module 6b, Working with networks in a public transport setting]]