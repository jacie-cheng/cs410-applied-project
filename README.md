This Git repo contains all of the files required to run v to measure accessibility of social services in Cleveland, OH.

Required packages:
* osmnx
* networkx
* pandas
* numpy
* geopandas
* time
* matplotlib
* geopy
* shapely

To run:
1. Download git repo
2. Pip install
3. Open and run implement_dijkstra.ipynb
4. View results

** Note: First run will take an extended amount of time. Downloading road information and coordinates can take 10 or minutes. Running Dijkstra's algorithm with an adjacency list and priority queue can take 5 minutes for 400+ regions. Running Dijkstra's algorithm with an adjacency matrix can take an hour for all 400+ regions.
 
