In this project, we support 2 features of HART GTFS realtime: Trip Updates and Vehicle Positions. Below are the 5 arguments that we can feed into the program:

1. **tripUpdatesUrl** - The url tripUpdates feed will be located
2. **vehiclePositionsUrl** - The url vehiclePositions feed will be located 
3. **tripUpdatesPath** - The location on disk where tripUpdates feed will be stored
4. **vehiclePositionsPath** - The location on disk where vehiclePositions feed will be stored
5. **refreshInterval** - The amount of time (in second) between two consecutive queries to update new information. The default time is set to **_30 seconds_**. 

Here is a sample run of this application:

    java -jar cutr-gtfs-realtime-hart-0.0.1-SNAPSHOT-withAllDependencies.jar 
      --tripUpdatesUrl=http://localhost:8088/trip-updates  
      --vehiclePositionsUrl=http://localhost:8088/vehicle-positions 
      --tripUpdatesPath=C:\Test\tripUpdates.pb 
      --vehiclePositionsPath=C:\Test\vehiclePositions.pb 
      --refreshInterval=20

While the application is running, we can check the realtime feeds by browsing _**http://localhost:8088/trip-updates**_ to see the feed in Protocol Buffer format or browsing _**http://localhost:8088/trip-updates?debug**_ to see the feed in text.