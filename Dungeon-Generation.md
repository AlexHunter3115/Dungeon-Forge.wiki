# Dungeon Generation
The Dungeon Generator asset pack includes several algorithms for generating procedurally generated dungeons in Unity. Each algorithm has its own strengths and weaknesses, and can be customized using various parameters. Below are brief descriptions of the algorithms included in the pack:

* Random Walk
The Random Walk algorithm generates a dungeon by randomly "walking" from room to room, creating doors between adjacent rooms as it goes. This algorithm tends to create sprawling, maze-like dungeons with many dead ends.

* BSP
The Binary Space Partitioning (BSP) algorithm generates a dungeon by recursively splitting the dungeon space into rectangular "rooms" and connecting them with corridors. This algorithm tends to create more structured dungeons with larger, more open rooms.

* Cellular Automata
The Cellular Automata algorithm generates a dungeon by simulating the growth of a cellular automaton on a grid. This algorithm tends to create more organic-looking dungeons with irregularly shaped rooms and passages.

* Delaunay Triangulation
The Delaunay Triangulation algorithm generates a dungeon by triangulating a set of points and generating corridors between adjacent triangles. This algorithm tends to create more complex, interconnected dungeons with many branching paths.

Each algorithm can be customized using various parameters, such as the size of the dungeon, the number of rooms, and the frequency of dead ends. To generate a dungeon using one of these algorithms, simply select the algorithm in the "Dungeon Generator" window and adjust the parameters as desired.