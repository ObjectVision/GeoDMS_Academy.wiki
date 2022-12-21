[[images/academy.png]]

*learning objective: How to use the GeoDMS to calculate with transport networks*

## Introduction

In this module we will continue working with networks and its related Dijkstra algorithms. However, instead of using a road network, we will now focus on using public transport. 
For this purpose we will use Google's publicly available GTFS-feeds.

These are downloadable from here, for example the Netherlands: <https://transitfeeds.com/p/ov/814> . They are available for up to four years in the past with multiple versions every month.

It contains all public transport modes, such as train, bus, tram, metro, ferries. It contains all stops, all departure and arrival times. All defined transport lines. 
And also exceptions to the common roster, and if inserted in the feed, the transfer rules. For example if two trains wait for each other on the opposing platform.

## Possibilities

Using this data in a network model enables the modeller to perform a route planner application millions of times in a structured and efficient way, and even more. Since we can start a journey from a bus stop and travel to a tram stop near the destination. 
But we can also include the walking route and its travel time from the true origin to the first stop, and similarly the walking route and time from the last stop to the destination. Or travel that first leg of the journey by bike. 
And there are much more variations and possibilities to be done with such a model.

A big difference between a public transport model and a 'simple' road model, is the aspect of time. Travelling by public transport requires you to choose a departure or arrival time, and that choice will inevitably influence the outcome. 
The time it will take to reach your destination when you depart at 3 in the morning or depart at noon will probably be different.

Moreover, departing a 12.00h will also be different than departing at 12.10h. Maybe the required train only depart once per hour. So you have to keep that in mind when configuring such a model.

The figure below gives an example of possible routes we can take from point A to B, if we depart at exactly 7.00h in the morning. 
In route A we first have to walk a bit to reach a tram stop, and a relevant tram departs at 7.11h, whereas a relevant train departs at 7.12h at the train stop. 
In both instances, departing at exactly 7.00h is not needed, so we first wait a couple of minutes and then set off (of course in reality we might depart earlier to get ourselves a buffer). 
From the four possible routes in this example, route A will us there the earliest. However, route A takes 18 minutes without the initial waiting and route B takes 15 minutes. 
So while route B has the shortest travel time, the model chooses route A because that will get us there the earliest from our set departure time. This is an important factor to remember when using such a model.

[[images/OVtransport.png]]

## Components

This model consist of several components:

-   Creating a road network from the origin to a set of nearby stops, and from the last stops to the destination.
-   Reading and preparing the public transport timetable, into a network with a time dimension.
-   Performing Dijkstra-algorithms on a time-restricted subset of those networks.
-   Combining public transport OD-sets with non-public transport outcomes such as walking or biking from the origin to the destination directly.

### Creating the road network

We need to create road networks from the origin point to nearby public transport stops and from the last stops to the destination. These road routes are later added to the public transport network. 
We also need to create a direct route from the origin to the destination. Which can be travelled by foot or by bike. For example, if a destination is very close to an origin, it is illogical to first walk to the first stop,
 get on public transport and to travel back to the same or nearby stop and walk to that destination, when directly walking to the destination is faster.

How we create a road is discussed in [[I: How to make a network|Deepening I, How to make a network]] at length. In this step we also perform a Dijkstra on this network to determine the fastest route from the origin to the relevant nearby stops. 
How many stops we will consider around a origin and to what the maximum search distance is, is determined by a parameter setting.

### Preparing the public transport timetable

The public transport timetable data (GTFS-feed) consists of several text files (descriptions from [1](https://developers.google.com/transit/gtfs/reference) ):

-   Stops: Stops where vehicles pick up or drop off riders. Also defines stations and station entrances.
-   Routes: Transit routes. A route is a group of trips that are displayed to riders as a single service.
-   Trips: Trips for each route. A trip is a sequence of two or more stops that occur during a specific time period.
-   Stop times: Times that a vehicle arrives at and departs from stops for each trip.
-   Calendar: Service dates specified using a weekly schedule with start and end dates. This file is required unless all dates of service are defined in `calendar_dates.txt`.
-   Calendar dates: Exceptions for the services defined in the `calendar.txt`. If `calendar.txt` is omitted, then `calendar_dates.txt` is required and must contain all dates of service.
-   Shapes: Rules for mapping vehicle travel paths, sometimes referred to as route alignments.
-   Transfers: Rules for making connections at transfer points between routes.

These files will be read into GeoDMS, then stored as the internal .fss format for faster access. Relations between the different table will be created. And then a set of scheduled link will be created. 
Which are trips for a certain range of dates/times. It is defined as the departure stop, departure time, arrival stop and arrival time, and thus its consequential travel time. To be able to transfer between trips/routes,
waiting times and/or transfer path need to be created. Here the walking network comes into play again, to calculate the travel time to a set of near stops. as additional links.

At this point it is important to note that this not simply a 2D geographical network anymore, but has a new dimesion which is time. Taking a certain choice in route depends also on time. 
Since trips are only departing at set times at set locations. Thus creating space-time-paths.

### Dijkstra algorithms

Since we now have a network, we can use the Dijkstra algorithms in a similar way as described in the previous module: [[5a: Working with networks over a road network|Module 5a, Working with networks over a road network]].

In the following example we will calculate the case where we want the travel time from origins to destinations by first walking to the first stop, taking public transport, and then concluding the trip by foot to the destination from the last stop.

In the previous module you have learned how to use the different [options](https://github.com/ObjectVision/GeoDMS/wiki/Dijkstra_options "wikilink") in the Dijkstra operator. 
In this case, we indicate that it is directed, or one-way. Then we give information about the start point. Between the brackets are three terms, so that means that we also need to give three arguments. 
Similarly, we give information about the end point. Then to cut off the analysis for calculation speed purporse we use the cut option to limit how long the public transport trips can maximally be. 
And finally we want some information from the operator, namely: the impedance between the OD-pair, and to identify the OD-pair, the index number of the orgin and the destination.

As you might remember there are always three terms required in a Dijkstra, the impedance of a link (travel time, or duration), and the F1 and F2, which are beginning and endpoint of said link.

And now the part that is different from a 'normal' road Dijkstra. The current network only has information for the first stop to the last stop. Nothing about the walking route/time from the origin to that first
stop, or from the last stop to the destination. That is what the information with the startPoint and endPoint are for. As the startPoint we add the OD-pairs with its impedance (duration) from each origin to a
set of first stops as created in the step 'Creating the road network'. And similarly for the endPoints. And the last argument is the cut off value, in this case a parameter setting called 'MaxOVDuration'.

<pre>
unit&lt;uint64&gt; OD_traveltime_W_OV_W := 
   dijkstra_m64('directed;startPoint(Node_rel,impedance,OrgZone_rel);endPoint(Node_rel,impedance,DstZone_rel);cut(OrgZone_max_imp);od:impedance,OrgZone_rel,DstZone_rel'
  ,StaticNet_subset/Duration[float32]
  ,StaticNet_subset/F1
  ,StaticNet_subset/F2
  //////
  ,TransitionTypes/Org2StopWalk/Transition/NodeRef_O2S, TransitionTypes/Org2StopWalk/Transition/Duration[float32], TransitionTypes/Org2StopWalk/Transition/Org_rel
  ,TransitionTypes/Stop2DestWalk/Transition/NodeRef_S2D, TransitionTypes/Stop2DestWalk/Transition/Duration[float32], TransitionTypes/Stop2DestWalk/Transition/Dest_rel
  ,MaxOVDuration
);
</pre>

### Combining public transport OD with non-public transport ODs

The in the previous section discussed Dijkstra's are executed for each transportation type combination. For example, walking - public transport - walking, or biking - public transport - walking. 
However, this method has one drawback. What if a origin is very close to a destination? Then this method requires you to first walk (or bike) to a near stop, 
get on public transport and then get back there to finish the trip to the destination by foot. in such cases it might be much faster if one would be allowed to directly walk or bike to the destination. 
We, therefore, must also include those travel options.

In order to this, we combine the resulting OD's with their impedance (or travel time), and choose the trips with the shortest travel time.

## what to use this for?

These resulting OD matrices are useful in many ways. For example, as a full origin-destination matrix to calculate spatial weights. Or to used to calculate the number of jobs that can be reached from each location,
in combination with a distance decay function.

For example in the next example. Here we calculate the OD-pairs for the combination walking - public transport - walking. Then find the number of jobs present in each destination. Apply a predefined distance decay
function (the coeffecients are set in the parameter settings), and then per OD-pair determine the highest amount of jobs that can be reached, and then sum that per origin point. They you have per origin the number
of decayed jobs that can be reach using public transport (or by foot or bike) at a certain depature time.

<pre>
unit&lt;uint64&gt; OD_traveltime_W_OV_W :=
   dijkstra_m64('directed;startPoint(Node_rel,impedance,OrgZone_rel);endPoint(Node_rel,impedance,DstZone_rel);cut(OrgZone_max_imp);od:impedance,OrgZone_rel,DstZone_rel'
  ,StaticNet_subset/Duration[float32]
  ,StaticNet_subset/F1
  ,StaticNet_subset/F2
  //////
  ,TransitionTypes/Org2StopWalk/Transition/NodeRef_O2S, TransitionTypes/Org2StopWalk/Transition/Duration[float32], TransitionTypes/Org2StopWalk/Transition/Org_rel
  ,TransitionTypes/Stop2DestWalk/Transition/NodeRef_S2D, TransitionTypes/Stop2DestWalk/Transition/Duration[float32], TransitionTypes/Stop2DestWalk/Transition/Dest_rel
  ,MaxOVDuration
)
{
   attribute&lt;float32&gt;         traveltime_min  := impedance / 60f;
   attribute&lt;Combine_OrgDest&gt; OD_number       := combine_data(Combine_OrgDest, OrgZone_rel, DstZone_rel);
   attribute&lt;float32&gt;         jobs            := dest/nr_jobs[float32][DstZone_rel];
   attribute&lt;float32&gt;         decay_function  := traveltime_min == 0ft? 1fm: 1f / (1f + exp(ov_a + ov_b*log(traveltime_min) + ov_c*traveltime_min));
   attribute&lt;float32&gt;         jobs_decayed    := MakeDefined(jobs* decay_function,0f);

   attribute&lt;float32&gt;        jobs_reached_decayed (Org) := sum(UniqueOD/highest_jobs_decayed, value(UniqueOD/values / uint64(#dest), org));

   unit&lt;uint64&gt; UniqueOD := unique(OD_nummer)
   {
       attribute&lt;float32&gt; highest_jobs_decayed := max(../jobs_decayed, ../UniqueOD_rel);
   }
}
</pre>

## do it yourself!

Now that you roughly know how this model works, you can work with it yourself!

Before we begin, let's download the public transport model configuration: [here](https://surfdrive.surf.nl/files/index.php/s/acEKYCXqKAqNhZG)

1.  The first Dijkstra is filled in, like in the example above. Now add a Dijkstra where you first bike to the first stop, and then take public transport and finish by foot again. Create it here:
    /NetworkSetup/Configuration/PublicTransport/PerMeasureMoment/At_07h00m00s/CreateODs
2.  Next create a Dijkstra where you only travel by bike (hint: this is similar as in the previous module).
3.  You'll see a unit called *OD_traveltime_W\_OV_W\_with_BB* in the downloaded configuration which is commented out. Enable it, and fix all paths.
This unit combines the *W_OV_W* output with the *BB* output and determines what is the optimal choice between those two options. Export the resulting output using *Export_CSV_values_reached_W\_OV_W\_with_BB.*