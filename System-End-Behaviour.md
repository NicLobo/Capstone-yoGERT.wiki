Yogert step through process
1. User clones yoGERT repository
2. User traverses to local yoGERT repo
3. user opens read me, sees first time setup instructions and documentation
4. User runs setup script for environment
5. Things the user could do with yoGERT
   1. - validate gps trace data (does it have all required components?) 
        - is it invalid? 
       - clean up gps trace data
        - ESRI wkt form for the time
   2. - get episode and segments from their gps trace data
        - if data has no id, warning that assumption is these are all for the same user
        - you upload as ONE user
        - ID -> multiple episodes
        - each episode has multiple trip segments 
        - each segment has a mode (walk, stop, bus, car)
        - add an output with stop episodes 

   3. - Identify activity locations for stop episodes
        - Assumes you have gotten episodes and segments
      - Alternative route generation
        - Assumes you have gotten episodes and segments 

6. User can view any created outputs through their preferred html viewer

- the route generation module requires
- longitude and latitude 