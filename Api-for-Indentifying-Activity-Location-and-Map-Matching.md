https://wiki.openstreetmap.org/wiki/API_v0.6
This API<sup>1</sup> will be used to fetch activity locations for an inputted bounded box close to the stops 

Fetch Activity Locations Procedure
Input: Set of stop episodes for a specific ID
    
    Input example
    StopEpisode_ID | User_ID | Latitude   | Longitude  | Start time                             | Stop Time
    1              ! grandma | -23.546498 | -46.691141 | 2016-06-18 01:00:25.632773 GMT +0000   | 2016-06-18 01:01:25.672773 GMT +0000
    2              ! grandma | -28.498000 | -99.691141 | 2016-07-18 01:00:25.632773 GMT +0000   | 2016-07-18 01:00:25.788773 GMT +0000

Output: Set of possible activity locations 

    Output example
    StopEpisode_ID | Possible Activity Locations
    1              | {Pizza Pizza, 1972 Peel Avenue - Unit A1, Brampton, Ontario, L8S 0P7} {Tim Hortons, 1972 Peel Avenue - Unit A2, Brampton, Ontario}
    2              | {John's Pizza, 1872 Mississauga Road, Mississauga, Ontario, M0M 9O9}

Procedure
  1. Receive formatted input
  2. Calculate left (long), bottom (lat), right (long), top (lat) based on 15 foot<sup>2</sup> tolerance
  3. Use the overpy<sup>3</sup> library to query the system based on these latitudes 
  4. Receive response in format specified below
  5. Parse nodes to include only local businesses

Notes
-----------------------------------------------------------------------------------------------------------------------------------------------------
1) Why are we using OSM (Open street maps)
    There are very few sources for open source activity location/transportation route data. The only other options that are quite as vast are paid (such as Google maps API). Although we forgo a little bit of accuracy, it is in the spirit of our project (and the goal of our supervisor, Dr. Paez) to ensure that all components are open source. 

2) How did we come up with this tolerance? 
    Through our research, we found that:
    _"The United States government currently claims 4 meter RMS (7.8 meter 95% Confidence Interval) horizontal accuracy for civilian (SPS) GPS."_ 

    However, this is assuming ideal weather conditions.

    Accounting for atmospheric inaccurances
    _"With most low cost GPS receivers, the horizontal error (without SA now that it is off) is specified to be within about +/- 15 meters."_

    Hence the 15 meter tolerance

3) Why aren't we using regular HTTP requests?
    The Overpass API (formerly known as OSM Server Side Scripting, or OSM3S before 2011) is a read-only API that serves up custom selected parts of the OSM map data. The most important part is that it is READ-ONLY so, we cannot accidentally update OSM with incorrect information. This ensures the integrity of the data we are pulling from. Although there is always a risk using crowd funded data, at least we do our part to ensure we don't add inaccuracy. 



Implementation Plan - Identifying Activity Locations
1. Receive Input and call API based on tolerance - Smita, Moksha (January 12th, 2023)
2. Parse API output and return the possible activity locations - Smita, Moksha (January 12th, 2023)
3. Update code to account for edge cases and add unit tests - Smita, Moksha (January 14th, 2023)
4. Display the Activity locations on a map - Smita, Moksha (January 14th, 2023)



