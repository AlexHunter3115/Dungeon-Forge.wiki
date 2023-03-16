# Getting Started

## Installation

To use the Dungeon Generator asset pack in your Unity project, follow these steps:

1. Download the latest release from the [GitHub repository](https://github.com/your-username/your-repo/releases).
2. Import the asset pack into your Unity project by selecting Assets > Import Package > Custom Package from the Unity menu.
3. Select the downloaded asset pack file and click "Import".
4. Wait for Unity to import the assets. This may take a few minutes depending on the size of the pack.


## Using the Pack

Once you've imported the asset pack, you can start generating dungeons right away. To get started, follow these steps:

1. Open the "Dungeon Generator" window by selecting Window > Dungeon Generator from the Unity menu.
2. Configure the generator settings, such as the size of the dungeon, the number of rooms, and the generation algorithm to use.
3. Click the "Generate Dungeon" button to create the dungeon.
4. Use the provided tools to edit and refine the dungeon layout as needed.

That's it! You're now ready to start using the Dungeon Generator asset pack in your Unity game. For more information on how to use the pack, refer to the other sections of this wiki.

# Available Dungeon Generation Methods
The Dungeon Generator asset pack includes several algorithms for generating procedurally generated dungeons in Unity. Each algorithm has its own strengths and weaknesses, and can be customized using various parameters. Below are brief descriptions of the algorithms included in the pack:

* Random Walk
The Random Walk algorithm generates a dungeon by randomly "walking" from room to room, creating doors between adjacent rooms as it goes. This algorithm tends to create sprawling, maze-like dungeons with many dead ends.

* Random Room Generation
The Binary Space Partitioning (BSP) algorithm generates a dungeon by recursively splitting the dungeon space into rectangular "rooms" and connecting them with corridors. This algorithm tends to create more structured dungeons with larger, more open rooms.

* Cellular Automata
The Cellular Automata algorithm generates a dungeon by simulating the growth of a cellular automaton on a grid. This algorithm tends to create more organic-looking dungeons with irregularly shaped rooms and passages.

* Delaunay Triangulation
The Delaunay Triangulation algorithm generates a dungeon by triangulating a set of points and generating corridors between adjacent triangles. This algorithm tends to create more complex, interconnected dungeons with many branching paths.

* Voronoi 

* L-System

* Perlin Noise

* Perlin Worm

* Wave Function Collapse

* Dimaond Square

* Differential Aggregation Algorithm


Each algorithm can be customized using various parameters, such as the size of the dungeon, the number of rooms, and the frequency of dead ends. To generate a dungeon using one of these algorithms, simply select the algorithm in the "Dungeon Generator" window and adjust the parameters as desired.


