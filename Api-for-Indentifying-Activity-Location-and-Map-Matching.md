https://wiki.openstreetmap.org/wiki/API_v0.6
This API will be used to fetch activity locations for an inputted bounded box close to the stops 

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
  2. Calculate left (long), bottom (lat), right (long), top (lat) based on 15 foot tolerance
  3. Send a get request in the following format to the openstreetmaps API
     GET /api/0.6/map?bbox=left,bottom,right,top   
  4. Receive response in format specified below
  5. Parse nodes to include only local businesses



How did we come up with this tolerance? 
Through our research, we found that:
    _"The United States government currently claims 4 meter RMS (7.8 meter 95% Confidence Interval) horizontal accuracy for civilian (SPS) GPS."_ 

However, this is assuming ideal weather conditions.

Accounting for atmospheric inaccurances
    _"With most low cost GPS receivers, the horizontal error (without SA now that it is off) is specified to be within about +/- 15 meters."_

Hence the 15 meter tolerance