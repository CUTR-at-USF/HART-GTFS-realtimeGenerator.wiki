This project retrieves real-time transit data from [Hillsborough Area Regional Transit (HART)'s](http://www.gohart.org/) OrbCAD Automatic Vehicle Location (AVL) system and formats the data into the [General Transit Feed Specification (GTFS)-realtime format](https://developers.google.com/transit/gtfs-realtime/).  GTFS-realtime feeds can be consumed by applications such as [OneBusAway](http://onebusaway.org/) and [Google Transit](http://www.google.com/transit) to provide real-time transit data updates.

In this project, we serve up two types of GTFS-realtime data for HART: 
* [Trip Updates](https://developers.google.com/transit/gtfs-realtime/trip-updates)
* [Vehicle Positions](https://developers.google.com/transit/gtfs-realtime/vehicle-positions)

We use the [OneBusAway GTFS-realtime Exporter project](https://github.com/OneBusAway/onebusaway-gtfs-realtime-exporter/wiki/) to help produce and serve the GTFS-realtime feed.

Here's the architecture that is being used, with this project ("HART GTFS-realtime Generator") being the module in the middle:

<img src="https://github.com/CUTR-at-USF/HART-GTFS-realtimeGenerator/wiki/HART_OrbCAD_GTFS-realtime_architecture.png" width="690" height="248" align=center title="GTFS-realtime Generator"/>

## Running the application

Below are the 5 arguments that we can feed into the program:

1. **tripUpdatesUrl** - The url tripUpdates feed will be located
2. **vehiclePositionsUrl** - The url vehiclePositions feed will be located 
3. **tripUpdatesPath** - The location on disk where tripUpdates feed will be stored
4. **vehiclePositionsPath** - The location on disk where vehiclePositions feed will be stored
5. **refreshInterval** - The amount of time (in second) between two consecutive queries to update new information. The default time is set to **_30 seconds_**. 

Execute the following via the command line to start the software that retrieves the real-time data from HART and hosts the Trip Updates and Vehicle Positions GTFS-realtime files on a web server:

    java -jar cutr-gtfs-realtime-hart-0.0.1-SNAPSHOT-withAllDependencies.jar 
      --tripUpdatesUrl=http://localhost:8088/trip-updates  
      --vehiclePositionsUrl=http://localhost:8088/vehicle-positions 
      --tripUpdatesPath=C:\Test\tripUpdates.pb 
      --vehiclePositionsPath=C:\Test\vehiclePositions.pb 
      --refreshInterval=20

## Testing the application

### Trip Updates Feed
While the application is running, we can check the Trip Updates feed by browsing to links in an internet browser *on the machine this application is running on*:
* Check `http://localhost:8088/trip-updates?debug` to see the Trip Updates feed in plain text, for HART debugging purposes only.
* Check `http://localhost:8088/trip-updates` to see the feed in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.
 
### Vehicle Positions Feed
While the application is running, we can check the Vehicle Positions feed by browsing to following links in an internet browser *on the machine this application is running on*:
* Check `http://localhost:8088/vehicle-positions?debug` to see the feed in plain text, for HART debugging purposes only.
* Check `http://localhost:8088/vehicle-positions` to see the feed in [Protocol Buffer format](https://developers.google.com/protocol-buffers/), which is the default GTFS-realtime format that would be consumed by applications.



## Deployment of this application

This application is currently serving data to the [OneBusAway Tampa instance](http://www.usf.edu/onebusaway).  The [OneBusAway Tampa wiki](https://github.com/CUTR-at-USF/onebusaway-application-modules/wiki) has a detailed system architecture diagram for this deployment/  

Here's example links to view the information in the plain text debugging format:

* *http://onebusaway.forest.usf.edu:8088/trip-updates?debug* - For estimate arrival time updates
* *http://onebusaway.forest.usf.edu:8088/vehicle-positions?debug* - For vehicle positions

...and Protocol Buffer Format (should be used by apps):

* *http://onebusaway.forest.usf.edu:8088/trip-updates* - For estimate arrival time updates
* *http://onebusaway.forest.usf.edu:8088/vehicle-positions* - For vehicle positions