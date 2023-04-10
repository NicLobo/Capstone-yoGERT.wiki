### yoGERT step through process:
1. User installs library. 
3. User opens the repository read me file, sees first time setup instructions and documentation
4. User prepares Python file. 
5. Things the user could do with yoGERT
   1. Validate GPS trace data (does it have all required components?) 
        - is it invalid? 
        - clean up GPS trace data
        - Distinguish different traces
   2. Get episodes and segments for each trace data
        - mode detection enabled.
        - each episode has multiple trip segments of one mode.  
        - each segment has a mode (walk, stop, bus, car)
        - enable statistics output if needed. 
   3. Identify activity locations for stop episodes
        - Assumes you have gotten episodes and segments.
        - Get description on nearby amenities within the radius range user requests. 
   4. Shortest route generation
        - Assumes you have gotten episodes and segments.
        - Generate routes for episodes or traces. 
        - Generate routes with sampling the GPS pings to control the accuracy of the route.  
   5. Alternative route generation
        - Assumes you have gotten episodes and segments.
        - Generate route for bus mode with a given trace or stop episodes. 
6. User can view any created outputs through their preferred html viewer.
7. User can access most outputs with CSV files. 