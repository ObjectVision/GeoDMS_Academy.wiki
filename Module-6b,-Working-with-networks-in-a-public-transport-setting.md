![](images/academy.png)

*learning objective: How to use the GeoDMS to calculate with transport networks*

## Introduction

We will continue working with networks and their related impedance algorithms in this module. However, we will focus on public transport instead of using a road network. For this purpose, we will use publicly available GTFS feeds. These are downloadable, for example for the Netherlands, from <https://gtfs.ovapi.nl>. They have been available for up to four years, with multiple versions every month. A feed contains all public transport modes, including trains, buses, trams, metros, and ferries. It includes all stops, all departure and arrival times, and all defined transport lines. There are also exceptions to the standard timetable and the transfer rules, if inserted in the feed. For example, if two trains wait for each other on the opposing platform.

## Possibilities

Using this data in a network model enables the modeller to perform a route planner application millions of times in a structured and efficient way and even more. Since we can start a journey from a bus stop and travel to a tram stop near the destination, but we can also include the walking route and its travel time from the true origin to the first stop, and similarly, the walking route and time from the last stop to the destination. Or travel that first leg of the journey by bike. There are many more variations and possibilities to be made with such a model.

A significant difference between a public transport model and a 'simple' road model is time. Travelling by public transport requires you to choose a departure or arrival time, and that choice will inevitably influence the outcome. The time it will take to reach your destination when you depart at 3 in the morning or depart at noon will probably be different. Moreover, departing at 12.00h will differ from departing at 12.10h. Maybe the required train only departs once per hour. So, you have to keep that in mind when configuring such a model.

The figure below shows possible routes from point A to B if we depart at exactly 7.00h in the morning. In route A, we first have to walk a bit to reach a tram stop, and a relevant tram departs at 7.11h, whereas a suitable train departs at 7.12h at the train stop. In both instances, departing at exactly 7.00h is unnecessary, so we first wait a couple of minutes and then set off (of course, in reality, we might depart earlier to get ourselves a buffer). From the four possible routes in this example, route A will be there the earliest. However, route A takes 18 minutes without the initial waiting and route B takes 15 minutes. Which of the two a model chooses depends on whether it counts the waiting time before you leave. The model of this module does not: every departure after 7.00h can be the start of a trip, and the travel time starts when you leave the origin, so it chooses route B, the shortest travel time. A model that counts the time from 7.00h on would choose route A, because that gets you there the earliest. This is an essential factor to remember when you interpret the results of such a model.

![image](https://github.com/ObjectVision/GeoDMS_Academy/assets/48675272/d1b71ee0-9682-46b2-80ee-c439981471cd)

## Components

This model consists of several components:

-   Creating a road network from the origin to a set of nearby stops and from the last stops to the destination;
-   Reading and preparing the public transport timetable into a network with a time dimension;
-   Performing impedance algorithms on a time-restricted subset of those networks; and
-   Combining public transport OD-sets with non-public transport outcomes such as walking or biking directly from the origin to the destination.

### Creating the road network

We must create road networks from the origin point to nearby public transport stops and from the last stops to the destination. These road routes are later added to the public transport network. We must also create a direct route from the origin to the destination, which can be travelled by foot or bike. For example, suppose a destination is very close to an origin. In that case, it is illogical to first walk to the first stop, get on public transport, travel back to the same or nearby stop and walk to that destination when directly walking to the destination is faster.

How we create a road network is discussed at length in [[Deepening I, How to make a network]]; this configuration uses its own template for it, createNetwork in Templates.dms. In this step, we also perform an impedance function on this network to determine the fastest route from the origin to the relevant nearby stops. Parameter settings in ModelParameters determine how many stops we will consider around an origin (MaxODconn, 25 stops) and the maximum walking or biking time to those stops (MaxWalkingTime_Org2Stop and MaxBikingTime_Org2Stop, 30 minutes).

### Preparing the public transport timetable

The public transport timetable data (GTFS-feed) consists of several text files (descriptions from <https://developers.google.com/transit/gtfs/reference>):

-   Stops: Stops where vehicles pick up or drop off riders. It also defines stations and station entrances.
-   Routes: Transit routes. A route is a group of trips displayed to riders as a single service.
-   Trips: Trips for each route. A trip is a sequence of two or more stops occurring during a specific period.
-   Stop times: These are the times that a vehicle arrives at and departs from stops for each trip.
-   Calendar: Service dates are specified using a weekly schedule with start and end dates. This file is required unless all service dates are defined in `calendar_dates.txt`.
-   Calendar dates: Exceptions for the services defined in the `calendar.txt`. If `calendar.txt` is omitted, then `calendar_dates.txt` is required and must contain all dates of service.
-   Shapes: Rules for mapping vehicle travel paths, sometimes called route alignments.
-   Transfers: Rules for making connections at transfer points between routes.

This configuration reads the first six files; shapes and transfers are not used. The source data holds them as geopackages, made beforehand from the text files of the feed; GeoDMS reads these with gdal.vect. Relations between the different tables will be created. Then, a set of scheduled links will be made, which are trips for a specific range of dates/times. It is defined as the departure stop, departure time, arrival stop and arrival time, and thus its consequential travel time. To be able to transfer between trips/routes, waiting times and/or transfer paths need to be created. A transfer path is a straight line from a stop to each other stop in its own grid cell of 500 by 500 m (MaxTransferDistKm) and in the four cells above, below, left and right of it. Its travel time is the length of that line divided by an effective walking speed of 0.93 m/s (TransferEffectiveSpeed), which allows for the detour of a real walking route.

At this point, it is essential to note that this is not simply a 2D geographical network anymore but has a new dimension: time. Taking a particular route choice also depends on the time since trips depart at set times at set locations, thus creating space-time paths.

### Impedance algorithms

Since we now have a network, we can use the impedance algorithms described in the previous module: [[Module 6a, Working with networks over a road network]]. In the following example, we will calculate the case where we want the travel time from origins to destinations by first walking to the first stop, taking public transport, and then concluding the trip by foot to the destination from the last stop.

In the previous module, you learned how to use the impedance operator's different [options](https://github.com/ObjectVision/GeoDMS/wiki/Impedance-options). In this case, we indicate that it is directed or one-way. Then we will give information about the starting point. There are three terms between the brackets, meaning we must also provide three arguments. Similarly, we offer information about the endpoint. Then, to cut off the analysis for calculation speed purposes, we use the cut option to limit how long the public transport trips can maximally be. Finally, we want some information from the operator, namely the impedance between the OD-pair and the origin and destination index number to identify the OD-pair.

As you might remember, there are always three terms required in the operator: the impedance of a link (travel time or duration) and the F1 and F2, which are the beginning and endpoints of said link.

And now, the part that is different from a 'normal' road impedance function. The current network only has information from the first stop to the last stop. Nothing about the walking route/time from the origin to that first stop or from the last stop to the destination. That is what the information with the startPoint and endPoint is for. As the start point, we add the OD-pairs with their impedance (duration) from each origin to a set of first stops as created in the 'Creating the road network' step. And similarly for the endpoints. In the configuration, these start and end points are the transitions in TransitionTypes/Org2Stop_W/Transition and TransitionTypes/Stop2Dest_W/Transition. And the last argument is the cut-off value, in this case, the parameter setting MaxOVTime in ModelParameters. It is set in minutes, so it is converted to seconds, the unit of the link impedances.

```
unit<uint64> OD_traveltime_W_OV_W := 
impedance_matrix_od64('directed;startPoint(Node_rel,impedance,OrgZone_rel);endPoint(Node_rel,impedance,DstZone_rel);cut(OrgZone_max_imp);od:impedance,OrgZone_rel,DstZone_rel'
  ,StaticNet_subset/Duration[float32]
  ,StaticNet_subset/F1
  ,StaticNet_subset/F2
  //////
  ,TransitionTypes/Org2Stop_W/Transition/NodeRef_O2S, TransitionTypes/Org2Stop_W/Transition/Duration[float32], TransitionTypes/Org2Stop_W/Transition/Org_rel
  ,TransitionTypes/Stop2Dest_W/Transition/NodeRef_S2D, TransitionTypes/Stop2Dest_W/Transition/Duration[float32], TransitionTypes/Stop2Dest_W/Transition/Dest_rel
  ,convert(ModelParameters/MaxOVTime, s_f)
);
```

### Combining public transport OD with non-public transport ODs

The previous section discussed impedance examples executed for each transportation type combination. For instance, walking - public transport - walking, or biking - public transport - walking. However, this method has one drawback. What if an origin is very close to a destination? This method requires you to first walk (or bike) to a nearby stop, get on public transport, and then get back there to finish the trip to the destination on foot. In such cases, it might be much faster if one were allowed to walk or bike to the destination directly. We, therefore, must also include those travel options. In order to do this, we combine the resulting ODs with their impedance (or travel time) and choose the trips with the shortest travel time.

## What to use this for?

These resulting OD matrices are helpful in many ways. For example, as a full origin-destination matrix to calculate spatial weights. Or to be used to calculate the number of jobs or inhabitants that can be reached from each location, in combination with a distance decay function. See this next example; here, we calculate the OD-pairs for the combination walking - public transport - walking. Then, find the number of inhabitants present in each destination: in this configuration, the destinations are cells of 5 by 5 km with their number of inhabitants (Destset and Dest_location_scale in ModelParameters). Apply a predefined distance decay function (the coefficients are set in the parameter settings), and then sum that per origin point. Then you have per origin the number of decayed inhabitants that can be reached using public transport (or by foot or bike) at a certain departure time. When the OD-pairs of two combinations are put together, as in *OD_traveltime_W\_OV_W\_with_WW*, the highest number per OD-pair is taken first, in its UniqueOD, before the sum per origin.

```
unit<uint64> OD_traveltime_W_OV_W := impedance_matrix_od64('directed;startPoint(Node_rel,impedance,OrgZone_rel);endPoint(Node_rel,impedance,DstZone_rel);cut(OrgZone_max_imp);od:impedance,OrgZone_rel,DstZone_rel'
  ,StaticNet_subset/Duration[float32]
  ,StaticNet_subset/F1
  ,StaticNet_subset/F2
  //////
  ,TransitionTypes/Org2Stop_W/Transition/NodeRef_O2S, TransitionTypes/Org2Stop_W/Transition/Duration[float32], TransitionTypes/Org2Stop_W/Transition/Org_rel
  ,TransitionTypes/Stop2Dest_W/Transition/NodeRef_S2D, TransitionTypes/Stop2Dest_W/Transition/Duration[float32], TransitionTypes/Stop2Dest_W/Transition/Dest_rel
  ,convert(ModelParameters/MaxOVTime, s_f)
)
{
   attribute<float32>         traveltime_min               := impedance / 60f;
   attribute<Combine_OrgDest> OD_nummer                    := combine_data(Combine_OrgDest, OrgZone_rel, DstZone_rel);
   attribute<UniqueOD>        UniqueOD_rel                 := rlookup(OD_nummer, UniqueOD/OD_nummer);
   attribute<string>          ModeUsed                     := const('W_OV_W',.);

   attribute<float32>         values                       := dest/nr_values[float32][DstZone_rel];
   attribute<float32>         decay_function               := traveltime_min == 0f ? 1f : 1f / (1f + exp(ov_a + ov_b*log(traveltime_min) + ov_c*traveltime_min));
   attribute<float32>         values_decayed               := MakeDefined(values * decay_function,0f);
   attribute<float32>         values_reached_decayed (Org) := sum(values_decayed, OrgZone_rel);
   attribute<float32>         values_reached (Org)         := sum(values, OrgZone_rel);

   unit<uint64> UniqueOD := select_with_org_rel(IsDefined(OD_nummer))
   {
       attribute<float32>         Best_nr_items_of_interest_decayed := ../values_decayed[org_rel];
       attribute<float32>         Best_nr_items_of_interest         := ../values[org_rel];
       attribute<float32>         ShortestTraveltime                := ../traveltime_min[org_rel];
       attribute<string>          ModeUsed                          := ../ModeUsed[org_rel];
       attribute<Combine_OrgDest> OD_nummer                         := ../OD_nummer[org_rel];
       attribute<string>          OrgName                           := Combine_OrgDest/OrgName[od_nummer];
       attribute<string>          DestName                          := Combine_OrgDest/DestName[od_nummer];
   }
}
```

## do it yourself!

Now that you roughly know how this model works, you can work with it yourself!

Before we begin, let's download the public transport model configuration: [here](https://github.com/ObjectVision/GeoDMS_Academy/archive/refs/heads/main.zip). It unpacks as GeoDMS_Academy-main; this module is the folder GeoDMS_Academy-main/networks_publictransport, with the exercise in cfg/exercise.dms and the answers in cfg/result.dms.

Then download the source data: networks_publictransport.zip (329 MB) from [this folder](https://objectvision.stack.storage/s/b3DNlaJf0JI6dHip), and unpack it in %SourceDataDir%/GeoDMS_Academy, so that the folder %SourceDataDir%/GeoDMS_Academy/networks_publictransport/ is created (for %SourceDataDir%, see [[Module 0, Install GeoDMS GUI and setup a configuration]]). This folder holds GTFS_feed/20191007 with calendar, calendar_dates, routes, stop_times, stops and trips as geopackages, Pedestrian_network_20200117.gpkg, Inwoners_2019_500m.gpkg, pc4_xy_tm2020.gpkg and Provinciegrenzen_2019.gml. The README in that folder names the sources and their licences. The configuration reads the folder from the parameter ModelParameters/SourceDataFolder.

The calculation takes time: the configuration calculates four departure times (7.00h, 7.03h, 7.07h and 7.16h), and on a fast computer each one takes about 20 minutes. To try out a change, calculate one departure time first: in ModelParameters/Advanced/SampleDay/ChosenMinutes, set nrofrows to 1 and the values to [0].

1. The first impedance matrix, *OD_traveltime_W\_OV_W*, is filled in, like in the example above. Now add an impedance matrix where you first bike to the first stop, and then take public transport and finish by foot again. Call it *OD_traveltime_B\_OV_W*, give it the same attributes as *OD_traveltime_W\_OV_W* with ModeUsed 'B_OV_W', and create it next to *OD_traveltime_W\_OV_W*, in the container CreateODs of the template GetPublicTransport in cfg/exercise/NetworkSetup/PublicTransport.dms. The configuration makes an instance of this template for each departure time, for instance /NetworkSetup/Configuration/PublicTransport/PerMeasureMoment/At_07h00m00s/CreateODs.
2. Next, create an impedance matrix where you only travel by bike (hint: this is similar to what is discussed in the previous module). Call it *OD_traveltime_B\_B* and give it the same attributes as *OD_traveltime_W\_OV_W*, with ModeUsed 'BB'; assignment 3 uses them. The road network for biking from the origins to the destinations is RoadNets_Org2Dest_B.
3. You'll see a unit called *OD_traveltime_B\_OV_W\_with_BB* in the downloaded configuration, which is commented out. Enable it, and fix all paths.
This unit combines the *B_OV_W* output with the *BB* output and determines what is the optimal choice between those two options. Export the resulting travel times: add *B_OV_W\_with_BB* to the list Export_CombinationTypes in ModelParameters/Advanced (and raise its nrofrows), and calculate CreateExports/B_OV_W\_with_BB/LongFormat/File_fullOD or WideFormat/File_fullOD. The csv files are written to %LocalDataDir%/GeoDMS_Academy/Output/.

------------------------------------------------------------------------

Go to **previous** module: [[Module 6a, Working with networks over a road network]]

Go to **next** module: [[Module 7, Allocating land use]]