[[images/academy.png]]

*learning objective: How to setup a network with the GeoDMS*

In this section we will do a deep dive in how to create a connected work and all the consequential items we need to create before using Dijkstra algoritms.

This module is a continuation/deepening of [[Module 5a, Working with networks over a road network]].

### template instantiation to create the network

In the configuration file you'll find the [container](https://github.com/ObjectVision/GeoDMS/wiki/container "wikilink") *NetwerkSpec*, in here the actual network is created, amended and thus prepared for the analysis.

<pre>
container NetworkSpec :=
  templates/MakeNetwork(  
      org 
    , dest
    , SourceData/Car_network
    , org/WeightedAddressCentroid
    , dest/geometry
    , SourceData/Car_network/line
    , 'car'
);
</pre>

This is called a [template](https://github.com/ObjectVision/GeoDMS/wiki/template "wikilink") instantiation. A container is configured which calls the template *MakeNetwork*, and passes along a set of
case [parameters](https://github.com/ObjectVision/GeoDMS/wiki/parameter "wikilink"). This particular template needs 7 case parameters, what case parameters are needed is configured in the template itself:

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

So this template interprets the first 7 arguments as these [units](unit "wikilink")/[attributes](https://github.com/ObjectVision/GeoDMS/wiki/attribute "wikilink")/parameters.
Within this template you can refer to these case parameters as you would refer to any other item.

### select a fully connected network

The next container in the template is called *MakeConnectedRoads*, this piece of script makes sure that only roads that are actually connected to the main netwerk are considered. 
Since we cannot travel to and from a road that has no connection to the main network. First we make two [attributes](attribute "wikilink") which contain the start and endpoints of each arc in the road network
, using the [first \_node](https://github.com/ObjectVision/GeoDMS/wiki/first_node "wikilink") and [last_node](https://github.com/ObjectVision/GeoDMS/wiki/last_node "wikilink") functions.

<pre>
attribute&lt;rdc&gt; first_point (roadDomain) := first_node(roads);  
attribute&lt;rdc&gt; last_point  (roadDomain) := last_node(roads);
</pre>

Using the function [union_unit](https://github.com/ObjectVision/GeoDMS/wiki/union_unit "wikilink"), the domain [unit](https://github.com/ObjectVision/GeoDMS/wiki/unit "wikilink") roadDomain is duplicated and appended. 
In combination with the attribute function [union_data](https://github.com/ObjectVision/GeoDMS/wiki/union_data "wikilink") the pointset first_point and last_point from the roadDomain are combined into a single pointset. 
To assign the SequenceNr, or relation to the original arcs, to each point, you will take the id number ([id](https://github.com/ObjectVision/GeoDMS/wiki/id "wikilink")) modulo the number of rows ([nrofrows](https://github.com/ObjectVision/GeoDMS/wiki/nrofrows "wikilink")) from the roadDomain. 
To tell GeoDMS that this is an index number to another domain, set the value type to that domain (roadDomain) and cast the expression to that value type using the [value](https://github.com/ObjectVision/GeoDMS/wiki/value "wikilink") function. 
By right-clicking on the item in the GeoDMS GUI or pressing CTRL + D while selecting this item, you can view the data in a table form.

<pre>
attribute&lt;roadDomain&gt; SequenceNr := value(id(.) % nrofrows(roadDomain), roadDomain);
</pre>

The next important step is to find unique nodes in the network. A node in this case is each begin or endpoint of a link. We find the unique nodes by using the [unique](https://github.com/ObjectVision/GeoDMS/wiki/unique "wikilink") function of the point geometries. 
This results in a new domain, which consequently has a smaller or equal number of records than the original domain (in this case the Pointset).

Then, you'll find the F1 and F2, which are the relation attributes to the from points (start node) and to points (end node) of the links. 
We find this relation by looking up the first_point geometry in the NodeSet (which was the set of unique points), using the [rlookup](https://github.com/ObjectVision/GeoDMS/wiki/rlookup "wikilink") function. 
Remember, since this is again a relation attribute, we must set the value type to the target domain.

<pre>
attribute&lt;NodeSet&gt; F1 (roadDomain) := rlookup(first_point, NodeSet/Values);  
attribute&lt;NodeSet&gt; F2 (roadDomain) := rlookup(last_point,  NodeSet/Values);
</pre>

We then use those in combination with the [connected_parts](https://github.com/ObjectVision/GeoDMS/wiki/connected_parts "wikilink") function to see to which connected network a link is connected. 
That function creates an attribute called PartNr that relates to the network (or part) to which a link is connected. 
You could assume that the network with the most nodes in it is the main network, so in order to determine this, we count the number of nodes in each part. This can be accomplished by giving each record the value 1
([const](https://github.com/ObjectVision/GeoDMS/wiki/const "wikilink")) and then summing ([sum](https://github.com/ObjectVision/GeoDMS/wiki/sum "wikilink")) each record over the PartNr:

<pre>
attribute&lt;uint32&gt; NrOfNodes := sum(const(1, NodeSet), PartNr);
</pre>

Then by determining the maximum value ([max](https://github.com/ObjectVision/GeoDMS/wiki/max "wikilink")) we can lookup which PartNr (or sub-network) has the most nodes and therefore should be considered the main network.

<pre>
parameter&lt;uint32&gt; MaxNrOfNodes := max(NrOfNodes);  
parameter&lt;.&gt;      Main         := rlookup(MaxNrOfNodes, NrOfNodes);
</pre>

We then create a [subset](https://github.com/ObjectVision/GeoDMS/wiki/subset "wikilink") of the nodes which are not connected to that main network. When creating a subset based on a certain condition, we can lookup and add attributes using that selection with the nr_OrgEntity. 
That is the index number of the records that are in the selection.

<pre>
unit&lt;uint32&gt; NodesNotConnected := Subset(networks/partnr <> networks/main)  
{  
   attribute&lt;rdc&gt; Point := NodeSet/Values[Nr_OrgEntity];  
}
</pre>

Now, we need to make an attribute in the roadDomain that identifies which arcs are part of the connected network, so that we can create subset based on that. 
This is a compound expression, first we do a [rlookup](https://github.com/ObjectVision/GeoDMS/wiki/rlookup "wikilink") that gives the index number of each point in Pointset domain from the NodesNotConnected domain. 
Since these are nodes that are *not* connected, we create a boolean of those points that are not in the NodesNotConnected domain. And finally, we want the arc not the points. So we use the inverted relation of the SequenceNr to find those arcs.

<pre>
attribute&lt;bool&gt; IsConnected (roadDomain) := 
   isNull(rlookup(Pointset/point, NodesNotConnected/point))[invert(Pointset/SequenceNr)];
</pre>

As mentioned earlier, we now only need to take a subset to get all the connected roads:

<pre>
unit&lt;uint32&gt; Result := Subset(IsConnected)  
{  
   attribute&lt;rdc&gt;          line (arc) := roads[nr_OrgEntity];  
   attribute&lt;OSM/roadtype&gt; roadtype   := roadDomain/roadtype[nr_OrgEntity];  
}
</pre>

### connect origin and destinations to network

In the previous section we have selected a fully connected network. Now we will connect our origin and destination points to that network. Points could seemingly lie on a road, but might not exactly do so, or
points could be far away from a road. In either case, we need to connect them (for an illustration (in Dutch) look [here](Hoe_worden_afstanden_berekend_over_een_wegennetwerk "wikilink")).
Therefore we first combine all points into a single unit using union_unit and [union_data](https://github.com/ObjectVision/GeoDMS/wiki/union_data "wikilink") as you have seen before. Since there could be duplicates, we identify and omit those using the
unique function:

<pre>
unit&lt;uint32&gt; locations := union_unit(orgDomain, destDomain)  
{  
   attribute&lt;rdc&gt; Values := union_data(., orgLocations, destLocations)   
}
unit&lt;uint32&gt; UniqueLocation := unique(locations/values);
</pre>

And finally we use the [connect](https://github.com/ObjectVision/GeoDMS/wiki/connect "wikilink") function to connect the points to the road network. Obviously, these new connection do not have an assigned roadtype. 
We therefore manually assign a roadtype called 'connecting link' to those, the index number of that road type is 99.

<pre>
unit&lt;uint32&gt; RoadsWithLocations := 
   connect(MakeConnectedRoads/result/line, OrgToDest/UniqueLocation/values)  
{  
    attribute&lt;OSM/roadtype&gt; roadtype := 
       MakeDefined(MakeConnectedRoads/result/roadtype[nr_OrgEntity], value(99, OSM/roadtype));  
}
</pre>

### create a linkset and calculate impedances

Now we have a fully connected network, to which our origin and destination points are connected, but we do not have a complete set of impedances. Impedance is the resistance of a segment of road. 
It is displayed as the time needed to travel over that segment. It, therefore, depends on type of transport used. In this example, we are using the car. 
In the OSM classifications the maximum speed per road type is pre-configured. Since we know the road type for each segment we can look this up. 
But first, we will need to split the arc set to segments using [arc2segm](https://github.com/ObjectVision/GeoDMS/wiki/arc2segm "wikilink"), we then have individual straight segments. We calculate then the impedance per segment by first measuring
the length of that segment using [arc_length](https://github.com/ObjectVision/GeoDMS/wiki/arc_length "wikilink") and dividing that by the looked up speed from the classifications.

<pre>
unit&lt;uint32&gt; LinkSet := arc2segm(RoadsWithLocations/UnionData)  
,   DialogData = "segments"  
,   DialogType = "Map"  
{  
   attribute&lt;rdc&gt;          segments (arc) := 
      points2sequence(PointSet/Point, PointSet/SequenceNr, PointSet/Ordinal);  
   attribute&lt;OSM/roadtype&gt; roadtype       := RoadsWithLocations/roadtype[SequenceNr];  
   attribute&lt;second&gt;       impedance_link := arc_length(segments, m) / OSM/roadtype/CarSpeedOutside_ms[roadtype];  
   
   unit&lt;uint32&gt; PointSet := union_unit(LinkSet, LinkSet)  
   {  
      attribute&lt;rdc&gt;     Point      := Union_Data(., LinkSet/point, LinkSet/nextpoint);  
      attribute&lt;LinkSet&gt; SequenceNr := value(id(.) % nrofrows(LinkSet), LinkSet);  
      attribute&lt;uint32&gt;  Ordinal    := id(.) / nrofrows(LinkSet);  
   }  
}
</pre>

The Dijkstra algorithm we will use to do the actual network analysis needs several attributes to run. First, it needs a unit that contains all the nodes in the network, the NodeSet. In order to create this, we will. like we have done before, create a point set with all points using union_unit and union_data. 
The second and third item are the F1 and F2, which are the starting and end point of each link (segment). The fourth item we need is the previously created impedance, here we only link to that item. 
The fifth and sixth items are the index numbers of origin and destination nodes in the NodeSet.

<pre>
unit&lt;uint32&gt; NodeSet  := unique(LinkSet/PointSet/Point);  
  
attribute&lt;NodeSet&gt; F1 (LinkSet) := rlookup(LinkSet/Point,     NodeSet/Values);  
attribute&lt;NodeSet&gt; F2 (LinkSet) := rlookup(LinkSet/nextpoint, NodeSet/Values);  
  
attribute&lt;second&gt;  impedance   (LinkSet)    := LinkSet/impedance_link;   
attribute&lt;NodeSet&gt; nr_orgNode  (orgDomain)  := rlookup(orgLocations, NodeSet/Values);  
attribute&lt;NodeSet&gt; nr_destNode (destDomain) := rlookup(destLocations, NodeSet/Values);
</pre>