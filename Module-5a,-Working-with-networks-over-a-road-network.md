[[images/academy.png]]

*learning objective: How to use the GeoDMS to calculate with networks*

## introduction

In this module we will use the OpenStreetMap network and population data and Dutch intercity trainstations, to calculate the number of people that can be reached within a set amount of time by car from each intercity trainstation. 
However, first, we must prepare the network since the downloaded OSM is just a set of lines with a typology. We must make sure that the network is connected and, therefore, we connect the origin and destination point sets to the network. For this purpose we use a script that is quite extensive but necessary. In this section you
will built the script needed, and guided through the more complex aspects of the script, in that way you will be able to understand the different steps, and begin to understand the GeoDMS logic behind it.

Before we begin, if you haven't downloaded the configuration yet you can find it [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip).
And open the networks_car configuration.

## adding data

For this example, we will calculate the number of people that can be reached within a set amount of time by car from each intercity train station. For that we need several components: a point data set containing intercity trainstations, a point set with population data, and a arc data set of a car network.

Go to the configuration file, here you'll see an empty SourceData container. In here you will create three units: *Inhabitants*, *Train_stations*, and *Car_network.* If you are not sure how to configure this, look at 
*[Module 2, Working with different data sources]*

1.  *Inhabitants*, pointset in shapefile format, located at %ProjDir%/Data/Inwoners_2019_500m.shp. You should configure three [attribute](https://github.com/ObjectVision/GeoDMS/wiki/attribute "wikilink")s in this [unit](https://github.com/ObjectVision/GeoDMS/wiki/unit "wikilink"):
    1.  *geometry*, with a rdc [ValuesUnit](https://github.com/ObjectVision/GeoDMS/wiki/ValuesUnit "wikilink").
    2.  *Inwoners_2*, with a [int32](https://github.com/ObjectVision/GeoDMS/wiki/int32 "wikilink") [Value Type](https://github.com/ObjectVision/GeoDMS/wiki/Value_Type "wikilink") (the number of characters in a name field of a shapefile is limited and cut off. In this case the last 3 characters, '019', were cut off).
    3.  *Inhabitants_2019*, with a int32 Value Type (this is not extremely necessary, but translates it to English like the rest of the configuration. And adds the full year for clarification reasons).
2.  *Train_stations*, pointset in fss format, located at %ProjDir%/Data/IC_Stations_2019.fss 
    1.  *geometry*, with a rdc ValuesUnit.
    2.  *label*, with a [String](https://github.com/ObjectVision/GeoDMS/wiki/String "wikilink") Value Type
3.  *Car_network*, arc set in fss format, located at %ProjDir%/Data/car_network_20200117_NL.fss
    1.  *line*, which is an arc set, with a rdc ValuesUnit.
    2.  *wegtype*, (Dutch for road type), with the ValuesUnit *classifications/OSM/roadtype* *.* 
    3.  *maxspeed*, with the int32 ValuesUnit.

## setting up the analysis

Next, head to the analysis [container](container "wikilink"). Here, create three units named *org, dest,* and *network*. We create those to make the input for the analysis easier to change and more robust to changes. 
They are simply redirections to the origin and destination domains that you have configured in the SourceData. The Value Type should be equal to the one configured in the SourceData
, in this case [uint32](https://github.com/ObjectVision/GeoDMS/wiki/uint32 "wikilink"). The expression is simply a redirection, so the path of the domain, i.e. *SourceData/Train_stations*.

In this way you can access sub items from *SourceData/Train_stations* by simply referring to, for example, *org/geometry*. 
This is not necessary, but makes the code shorter and more importantly it makes the code more versatile and easier to change. 
When, for example, you change the origin point set to something else. Only the unit *org* has to change instead of all the references to items in *org*.

Furthermore, we will create a parameter, *MaxTravelTime,* that will be used later to refer to the number of seconds we want the maximum traveltime to be. 
Since we are going to express it in seconds, the ValuesUnit should also indicate seconds. 
Look in the container with units to see which ones are already configured. In this case, we want the maximum travel time to be 30 minutes, so 1800 seconds. Just typing 1800 as the expression will give an error. 
As you might have read before, that would result in the default Value Type uint32. To make it seconds, you could type *value(1800, s)*, or shorter version *1800\[s\]*. 
Both methods convert the uint32 number 1800 to a number with the ValuesUnit *s.*

<pre>
parameter&lt;s&gt; MaxTravelTime := 1800[s]; // 1800 seconds is 30 minutes`
</pre>

Now it is time to create the network. For this we will make use a template that is already present in your downloaded project folder. It is called *MakeNetwork* and is located in the folder *Templates*. 
This template is quite complex to go over at this stage. However, if you are interested to see how it works, look here: [Module 5: How to make a network](Module_5:_How_to_make_a_network "wikilink").

What we are going to do, is simply use that [template](https://github.com/ObjectVision/GeoDMS/wiki/template "wikilink"). This is called a *template instantiation*. 
A template is a set of calculation rules with at least one [case parameter](https://github.com/ObjectVision/GeoDMS/wiki/case_parameter "wikilink"). In this case, the calculation rules to create a usable network. This specific template needs 7
arguments:

1.  The origin domain
2.  The destination domain
3.  The network domain
4.  The path to the origin point geometry
5.  The path to the destination point geometry
6.  The path to the network arc geometry
7.  A string value that indicates which transportation mode we are going to use. In this example, we will use the car.

A template is always instantiated using a container, and then the template name followed by all its arguments. In this case, this will look like this:

<pre>
container NetworkSpec :=  templates/MakeNetwork(  
    org  
  , dest
  , network
  , org/geometry
  , dest/geometry
  , network/geometry
  , 'car'`  
);
</pre>

The template *MakeNetwork* passes along the configured set of case [parameters](parameter "wikilink"). This particular template needs 7 case [parameters](https://github.com/ObjectVision/GeoDMS/wiki/parameter "wikilink"), what case 
parameters are needed is configured in the beginning of the template itself and looks like this:

<pre>
template MakeNetwork
{  
   // begin case parameters  
   unit&lt;uint32&gt; orgDomain;  
   unit&lt;uint32&gt; destDomain;  
   unit&lt;uint32&gt; roadDomain;  
  
   attribute&lt;rdc&gt; orgLocations  (orgDomain);
   attribute&lt;rdc&gt; destLocations (destDomain);
   attribute&lt;rdc&gt; roads         (arc, roadDomain);
  
   parameter&lt;string&gt; network_type;
    // end case parameters 
  
   ...  
}
</pre>

So this template interprets the first 7 arguments as these units/[attributes](attribute "wikilink")/parameters.
Within this template you can refer to these case parameters as you would refer to any other item.

<big>**If you want to deep dive into how the network is created, go to the following page [[Module 5, How to make a network]]. Otherwise, we skip that part for now and continue with the created network.**</big>

## using a Dijkstra algorithm

So at this point the network is created. We have roads, origin points, destination points, and roads connecting both pointsets to the road network. Furthermore, we have created a linkset of each road segment and
its corresponding impedance (or travel speed). With this done, we can actually begin the analysis. The first analysis we will do is calculate the number of people that can be reached from each train station within 30 minutes. 
For this case we will use a Dijkstra algorithm ([dijkstra_m64](Dijkstra_functions "wikilink"), this is actually one of many different dijkstra variants. We will not go into that at this point) and is specified with a couple of options. 
In this case, a string with several settings separated by a semi-colon, additional settings for an option are specified using a colon. This string is followed by 7 arguments separated by a comma:

<pre>
dijkstra_m64('bidirectional(link_flag);startPoint(Node_rel):max_imp;endPoint(Node_rel);cut(OrgZone_max_imp);od:OrgZone_rel,DstZone_rel'
</pre>

1.  The first argument is *bidirectional(link_flag)*, this tells the algorithm that all roads are bidirectional except those specified using the *link flag*. 
The term between brackets shows that we need to give it some value. So we give an argument which tells it which segments are not bidirectional. Those are the links that are motorways or motorway link.
2.  The second argument *startPoint(Node_rel):max_imp* tells the algorithm the index number of the origin points, the *nr_orgNode*. The additional term *max_imp* says that we want the maximum impedance from each origin point to each destination point.
3.  Third, *endPoint(Node_rel)*, these are the index numbers of the destination points, the *nr_destNode*.
4.  Fourth, *cut(OrgZone_max_imp)*, in this analysis we want the algorithm to stop at a certain value. We want to know how many destinations can be reached within a set amount of time. So we cut the search short at the maximum time (impedence) from the origin location.
5.  And lastly, *od:OrgZone_rel,DstZone_rel*, this arguments tells the algorithm what information we want to see as output. In this case, we want to have for each origin point the reached desinations. So we ask for the *OrgZone_rel* and the *DstZone_rel*.

After the string with options, the arguments are listed. The first three are always required, no matter which settings you use: impedance, F1 and F2. 
That is the impedance (travel time in seconds) over a link (a connection between two points), and the F1 and F2 are the beginning and endpoint of said link. 
Then the the four arguments that are need for the specified options we gave (the ones between brackets): *link_flag*, *nr_orgNode*, *nr_destNode*, and *MaxTravelTime*.

<pre>
unit &lt;uint64&gt; Dijkstra_cut := dijkstra_m64('bidirectional(link_flag);startPoint(Node_rel);endPoint(Node_rel);cut(OrgZone_max_imp);od:OrgZone_rel,DstZone_rel'  
  , NetworkSpec/OrgToDest/impedance
  , NetworkSpec/OrgToDest/F1
  , NetworkSpec/OrgToDest/F2  
//////
  , NetworkSpec/OrgToDest/LinkSet/roadtype!= classifications/OSM/roadtype/V/motorway && NetworkSpec/OrgToDest/LinkSet/roadtype!= classifications/OSM/roadtype/V/motorway_link
  , NetworkSpec/OrgToDest/nr_orgNode  
  , NetworkSpec/OrgToDest/nr_destNode 
  , MaxTravelTime
);
</pre>

This operator creates now two attributes: *OrgZone_rel* and *DstZone_rel as* already explained above. These two items provide a lot of information that is not that convenient. 
So first we make a relation from the *DstZone_rel* to the real destination points in order to visualise them properly:

<pre>
attribute &lt;int32&gt; Inhabitants := dest/Inhabitants_2019[DstZone_rel];
</pre>

And the we sum the number of inhabitants reached from each origin point, by summing over the *OrgZone_rel*:

<pre>
attribute&lt;int32&gt; Inhabitants_org (org) := sum(Inhabitants, OrgZone_rel);
</pre>

In the GeoDMS GUI double click on this last item (Inhabitants_org), it will probably be done calculating after about 10 to 30 seconds, and show for each trainstation the amount of people that can be reached by car in 30 minutes drive. 
If you are knowledgeable with Dutch topography/infrastructure you can assess whether the outcome seems plausible.

## Calculating other Dijkstra applications

There are many other applications for the Dijkstra algorithm available within GeoDMS, for a full overview look at [Network functions](Network_functions "wikilink"). In this section, you will explore several variants.

### Full OD matrix

For the next analysis, we will calculate a full origin-destination matrix. So the travel time from each origin to each destination. For this we use the same inputs as before. 
Remember that if we want to have the travel time from each origin to each destination the output is quickly going to explode in size. In this case, we have 57 train stations, and 54,211 population points. 
So that results in 57 \* 54,211 = 3,090,027 origin-destination-pairs.

The [Dijkstra options](Dijkstra_options "wikilink") that we will use for this application is slightly different than in the previous assignment. We omit the *cut* option, since we want to know the travel time to each
destination regardless of how long it will take. And we add the output option *impedance* to *od*. Configure the rest yourself and see if you get what we need! Calculation should take, depending on your computing
power, between 20 and 60 seconds.

By now it should have created three attributes: *impedance, OrgZone_rel,* and *DstZone_rel.* As mentioned earlier, we now have now over 3 million rows of information. 
This is not very convenient, and if you have experience with OD-matrices you are probably more interested in data in a *wide format* instead of the now displayed *long format*. 
So let's convert it to something more useable that can also be exported to other applications. To see how that can be achieved, look at [convert long to wide format](Convert_OD_long_to_wide_format "wikilink").

With the [GeoDMS](https://github.com/ObjectVision/GeoDMS/wiki/GeoDMS "wikilink") many OD matrices have been calculated, a nice example is the [PC4 travel time matrix for Nederland van Boven](https://github.com/ObjectVision/GeoDMS/wiki/PC4_travel_time_matrix_for_Nederland_van_Boven "wikilink")(VPRO).

### Travel time to reach a number of inhabitants

We can also invert the first Dijkstra variant we made, instead of how many inhabitants we can reach within a set amount of time. We can calculate how long will it take to reach a certain amount of people.

We used the option *cut* to cut-off the allowed travel time. Now we will use the option *limit* to limit the number of inhabitants that we can reach. Limit the number of inhabitants to, for example, 10,000.

Try it yourself! Look through the Dijkstra documentation in [dijkstra options#filters](https://github.com/ObjectVision/GeoDMS/wiki/dijkstra_options#filters "wikilink") to find out which options you should be using.

### Travel time to the nearest trainstation

Instead of looking at the traveltime to multiple destinations, we could also be interested in finding the nearest destination and get feedback on how long that would take to travel there.

Instead of using the *dijkstra_m* we will now use the *dijkstra_s* variant:

<pre>
dijkstra_s('bidirectional(link_flag);startPoint(Node_rel)
<pre>

### What else?

What other network analyses would be interesting to you? Let me know via [email](mailto:jclaassens@objectvision.nl)!

------------------------------------------------------------------------

Go to **previous** module: [[Module 4, Basic analyses with grid data]]

Go to **next** module: [[Module 5b, Working with networks in a public transport setting]]