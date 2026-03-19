# OpenStreetMap A* Path Planner

## Description
A C++ application that finds the shortest path between two points on a real-world map using OpenStreetMap data. The project involves parsing XML map data and implementing an optimized A* search algorithm to navigate a network of nodes and roads.

This project was developed as part of the Udacity C++ Nanodegree program. I was responsible for implementing the core pathfinding logic, including the A* search loop, heuristic cost estimation, and node expansion.

## Key Technical Implementations
* A* Search Algorithm: Implementation of the main search loop using a priority-based open list.
* Heuristic Function: Euclidean distance calculation ($h$-value) for efficient goal-directed search.
* Node Navigation: Logic for neighbor discovery, cost calculation ($g+h$), and parent-tracing for path reconstruction.
* Data Integration: Mapping raw OpenStreetMap nodes to a custom RouteModel for spatial queries.

## Dependencies
* CMake >= 3.11.3
* make >= 4.1
* gcc/g++ >= 7.4.0
* IO2D library (P0267_RefImpl)
* pugixml

## Building the Project
From the root directory of the project, run the following commands:

mkdir build
cd build
cmake ..
make

## Running the Application
After building, run the executable from the build directory:

./OSM_A_star_search -f ../map.osm

You will be prompted to enter start and end coordinates (values from 0 to 100).

## Testing
The project includes unit tests based on Google Test. To run them, execute the following from the build directory:

./test

## Credits and License
The map rendering framework and starter code are provided by Udacity. The A* search implementation and pathfinding logic are my original contributions. This project is distributed under the terms of the Creative Commons Attribution-NonCommercial-NoDerivs 3.0 License.