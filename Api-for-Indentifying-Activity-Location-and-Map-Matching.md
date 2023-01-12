https://wiki.openstreetmap.org/wiki/API_v0.6
This API will be used to fetch activity locations for an inputted bounded box close to the stops 

Fetch Activity Locations Procedure
Input: Set of stop episodes for a specific ID
    
    Input example
    StopEpisode_ID | User_ID | Latitude   | Longitude  | Start time                             | Stop Time
    1              ! grandma | -23.546498 | -46.691141 | 2016-06-18 01:00:25.632773 GMT +0000   | 2016-06-18 01:01:25.672773 GMT +0000
    2              ! grandma | -28.498000 | -99.691141 | 2016-07-18 01:00:25.632773 GMT +0000   | 2016-07-18 01:00:25.788773 GMT +0000

    Output example
    StopEpisode_ID | Possible Activity Locations
    1              | {Pizza Pizza, 1972 Peel Avenue - Unit A1, Brampton, Ontario, L8S 0P7} {Tim Hortons, 1972 Peel Avenue - Unit A2, Brampton, Ontario}
    2              | {John's Pizza, 1872 Mississauga Road, Mississauga, Ontario, M0M 9O9}

Procedure
  1. Receive formatted input
  2.    