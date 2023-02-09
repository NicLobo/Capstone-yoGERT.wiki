### Problem  
Find shortest path for a travel episode, a set of points from start point (A) to end point (B). The shortest path must be feasible for the detected mode of transportation. Also, find travel path for an alternative method of transport from A to B.
***

### Input  
* Travel episode GPS data points in the form of csv file. 
* Mode of travel/transport such as bus, car, or on foot. 
***

### Output  
* Mapped shortest path for inputted GPS points.
* Mapped bike transport path. 
***

### Solution  
#### Shortest Path Pseudocode
* Find longest distance(m) from the start point to a point within inputted csv file. 
* Create a network graph covering all GPS points with nodes for street intersections and edges for streets/walkways.
* Find nodes at start, end, and stop coordinate points.
* Find shortest path from the starting node passing all the stop nodes and ending at the destination node. (Dijkstra's Algorithm)
* Plot the routes on the map and save it locally. 
![image](https://user-images.githubusercontent.com/56668770/212823325-cceaa593-c1ef-4246-a99c-5c84cee2f6ac.png)


### Implementation Plan
1. Shortest path implementation -- Abeer (Jan. 12, 2023)
2. Alternative transportation path : bus path implementation -- Abeer (Jan. 15, 2023)