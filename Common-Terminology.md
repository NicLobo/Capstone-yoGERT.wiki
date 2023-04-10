### To get started; familiarize yourself with the geospatial terminology. 
- **Entity**: A uniquely identified GPS recording device for a person, animal, or object.
- **GPS Ping**: A collection of attributes that at a minimum contain an identifier for position in space, GPS coordinate with latitude and longitude, and the time stamp.
- **Segment**: A line connecting 2 GPS pings. 
- **Transportation Mode**: Movement behavior that is identified from a collection of segments. It can be a walk, drive, or stop
mode.
- **Trace**: A collection of GPS pings for one entity. Each trace is not connected to an-other.
- **Episode**: A set of GPS pings for one type of transportation mode. It is a subset of a trace. 
- **Trip**: GPS pings representing an entity moving to a different position. 
- **Mode Detection**: Detection of transportation mode being used. 
- **Activity Locations**: Trip stops for amenities
- **Route**: Travel path to get from position A to position B.