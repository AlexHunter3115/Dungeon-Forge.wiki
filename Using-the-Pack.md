# Getting Started

## Installation

To use the Dungeon Generator asset pack in your Unity project, follow these steps:

1. Copy the Link of the latest Push from the [GitHub repository](https://github.com/AlessandroBufalino3115/Dungeon-Forge).
2. Import the asset pack into your Unity project by selecting Assets > Import Package > Custom Package from the Unity menu.
3. Select the downloaded asset pack file and click "Import".
4. Wait for Unity to import the assets. This may take a few minutes depending on the size of the pack.

![Dungeon Forge Setup](https://i.imgur.com/zxcb4pR.gif)

## Using the Pack

Once you've imported the asset pack, you can start generating dungeons right away. To get started, follow these steps:

1. Start generating your dungeon by navigating to the top toolbar PCG Algorithm -> Main Generator.
2. Click on the PCG element object created.
3. In the inspector window select the size of the canvas to generate your dungeon on and the main algorithm that will act as the base generation method.
4. Click the "Generate Plane" button to Generate the canvas and click on the "Load New Algorithm Component" Button to start the generation process.
5. Use the provided tools to edit and refine the dungeon layout as needed.

![Using Dungeon Forge](https://i.imgur.com/Q9CVCCc.gif)

That's it! You're now ready to start using the Dungeon Generator asset pack in your Unity game. For more information on how to use the pack, refer to the other sections of this wiki.





# Available Dungeon Generation Methods
The Dungeon Generator asset pack includes several algorithms for generating procedurally generated dungeons in Unity. Each algorithm has its own strengths and weaknesses, and can be customized using various parameters. Below are brief descriptions of the algorithms included in the pack:

## 1. Voronoi
The Voronoi algorithm generates dungeons by dividing the space into regions based on proximity to a set of points, called seeds. The result is a series of interconnected cells, which can be used to create a dungeon with a natural, irregular appearance. This algorithm is well-suited for creating caves or organic-looking dungeon layouts.
### Method: 
#### Room to Room
1. Tick the first check box.
2. Select the number of rooms.
3. Choose the distance calculation method.
4. Generate the corridor connection.
5. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Voronoi -- Room to Room -- Heuristic](https://imgur.com/RRXJicQ.jpg)    


#### Normal Voronoi
1. Deselect the first check box.
2. Select the number of rooms.
3. Choose the distance calculation method.
4. Detect all the rooms and if necessary delete small rooms
5. Add Reference room if necessary.
6. Generate the corridor connection.
7. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Voronoi -- Heuristic](https://imgur.com/jsdQAh0.jpg)
![Voronoi -- Euclidean](https://imgur.com/OakvGAG.jpg)
<br> <br> <br> <br> <br>

## 2. L-system
L-system, or Lindenmayer system, is a string rewriting system that generates complex structures through recursive rules. In the context of dungeon generation, L-systems can be used to create intricate, branching corridors and rooms by applying predefined growth rules. This is ideal for generating dungeons with a more structured, maze-like layout.
### Method:
1. Create a L-System rule set via the top toolbar PCG Algorithm -> Spawn L-System Toolbar.
2. Find the new rule set in Resources => Resources_Algorithms => L_system.
3. Populate the Lists by looking at the legend on the top.
4. To add room create a macro.
5. Open the L-System Algoritm component by selecting it in the main Algorithm section and pressing the "Load Algortihms Component" button.
6. Load the L-System rule set by inserting the file name in the correct section and press the "Load Rule Set" button at the bottom.
7. Give a starting sentence and the amount of iterations to go through.
8. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![L-System](https://imgur.com/Cn56iu4.jpg)
<br> <br> <br> <br> <br>




## 3. Perlin Noise
Perlin Noise is a procedural noise function that can generate coherent, continuous noise patterns. By using thresholds, the algorithm can convert this noise into binary data, creating distinct regions for rooms and corridors. This results in a dungeon with a smooth, organic appearance and is suitable for generating natural-looking cave systems or dungeons with a fluid layout.
### Method:
1. Set up the necessary perlin noise values.
2. Select the number of neighbours needed for the cellular automata algorithms and choose the iteration type, if necessary.
3. Detect all the rooms and if necessary delete small rooms
4. Add Reference room if necessary.
5. Create the corridors if possible.
6. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![L-System](https://imgur.com/12VgcS1.jpg)
<br> <br> <br> <br> <br>




## 4. Perlin Worms
Perlin Worms is an extension of the Perlin Noise algorithm, which uses "worms" that follow a Perlin Noise-generated path to carve out corridors within the dungeon space. This creates a network of winding tunnels and caverns, making it ideal for generating cave-like environments or dungeons with a labyrinthine structure.
### Method:
1. Set up the necessary perlin noise values and decide on the length of each worm.
2. Add Reference room if necessary.
3. Create the corridors if possible.
4. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![L-System](https://imgur.com/Bp1QkUy.jpg)
<br> <br> <br> <br> <br>




## 5. Diamond-Square
The Diamond-Square algorithm is a terrain generation algorithm that generates height maps through a recursive process. By interpreting height values as walls or floors, this algorithm can be used to create dungeons with a fractal-like appearance. It is particularly useful for generating dungeons with a more chaotic or unpredictable layout.
### Method:
1. Select the new size necessary for this algorithm and its parameters
2. Select the number of neighbours needed for the cellular automata algorithms and choose the iteration type, if necessary.
3. Detect all the rooms and if necessary delete small rooms
4. Add Reference room if necessary.
5. Create the corridors if possible.
6. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![L-System](https://imgur.com/4Cg07eD.jpg)
<br> <br> <br> <br> <br>




## 6. Differential Aggregation Algorithms
Differential Aggregation Algorithms generate dungeons by iteratively adding new elements to an initial seed structure based on predefined growth rules. The resulting dungeons can range from organic, cave-like environments to more structured, maze-like layouts, depending on the chosen growth rules.
### Method:
1. Choose the shape and size of the middle room.
2. Choose the number of agents and the amount of cycles to run the algorithm
3. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![L-System](https://imgur.com/AJt9ssh.jpg)
![L-System](https://imgur.com/mE3UCad.jpg)
<br> <br> <br> <br> <br>



## 7. Random Walk
The Random Walk algorithm generates dungeons by randomly moving through the grid, carving out paths as it goes. This results in a simple, interconnected network of corridors and rooms, which can be used to create basic dungeon layouts. It is ideal for generating smaller, less complex dungeons or for use as a starting point for further refinement.
### Method:
1. Choose the number of random walkers and where to spawn them.
2. Select the number of neighbours needed for the cellular automata algorithms and choose the iteration type, if necessary.
3. Detect all the rooms and if necessary delete small rooms
4. Add Reference room if necessary.
5. Create the corridors if possible.
6. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.


### Example Generation:
![Random Walk -- A* Pathfinding corridors](https://imgur.com/ao52jOp.jpg)
![Random Walk -- Bezier corridors](https://imgur.com/46OynCs.jpg)
<br> <br> <br> <br> <br>




## 8. Random Room Generation
Generate a dungeon where rooms of a choosen size are the primary object to build upon.


## 8.1 Binary partition System

### Method:
1. Choose the minimum size each quadrant will be.
2. Choose the minimum amount of rooms to generate
3. toggle special algo to make the room layout be randomly generated
4. Select the number of neighbours needed for the cellular automata algorithms and choose the iteration type, if necessary.
5. Detect all the rooms and if necessary delete small rooms
6. Add Reference room if necessary.
7. Create the corridors if possible.
8. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![BPS -- Special gen -- A* Pathfinding corridors](https://imgur.com/KvyZxzu.jpg)


<br> <br>
## 8.2 Random Room Placement

### Method:
1. Choose the minimum and maximum size of the rooms,
2. Choose the amount of rooms to spawn.
3. Select the number of neighbours needed for the cellular automata algorithms and choose the iteration type, if necessary.
4. Detect all the rooms and if necessary delete small rooms
5. Add Reference room if necessary.
6. Create the corridors if possible.
7. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Random -- Special gen -- Bezier](https://imgur.com/u8AVf4Q.jpg)



<br> <br>
## 8.3 Room to Room

### Method:
1. Choose the minimum and maximum size of the rooms,
2. Choose the amount of rooms to spawn.
3. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Random -- Room to Room](https://imgur.com/4nipb75.jpg)

<br> <br> <br> <br> <br>




## 9. Cellular Automata
Cellular Automata algorithms generate dungeons based on a set of simple rules that determine the state of each cell in a grid. By using these rules to iteratively evolve the grid, the algorithm can create dungeons with a wide variety of structures and appearances. Cellular Automata is well-suited for generating cave-like environments, organic shapes, and more structured dungeon layouts, depending on the chosen rule set.
### Method:

1. Pick the percentage of alive cells to start the Cellular Automata algorithm.
2. Select the number of neighbours needed for the iteration and choose the iteration type.
3. Detect all the rooms and if necessary delete small rooms
4. Add Reference room if necessary.
5. Create the corridors if possible.
6. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Cellular Automata](https://imgur.com/32OUUXz.jpg)
<br> <br> <br> <br> <br>




## 10. Delaunay Triangulation
Delaunay Triangulation first generates random points around the map and then creates a set of non-overlapping triangles by connecting these points. Following triangulation, the algorithm connects the triangle vertices using Bezier curves, resulting in a maze-like dungeon layout. This method is suitable for generating dungeons with interconnected paths and a complex, maze-like structure.
### Method:
1. Pick what shape the middle room will be and the size.
2. Select the number of random connection points and the undulation of the generated corridors.
3. Save the file, it will be found in the Resource Folder => Resources_Algorithms => Saved_Gen_Data.

### Example Generation:
![Delunay Triangulation](https://imgur.com/h5sf0K4.jpg)
![Delunay Triangulation](https://imgur.com/Rc6LPbB.jpg)
<br> <br> <br> <br> <br>




Each algorithm can be customized using various parameters, such as the size of the dungeon, the number of rooms, and the frequency of dead ends. To generate a dungeon using one of these algorithms, simply select the algorithm in the "Dungeon Generator" window and adjust the parameters as desired.





# Generation Methods and How To Use Them
To access the Generation of the 3D dungeon component select Generate_Dungeon in the main algorithm section
1. Check if you want to use one file name or if you want to use multiple to stack the generations together (also check if you want walls to persist)
2. Insert the file name/s in the text inputs, the file names can be found in Resource Folder => Resources_Algorithms => Saved_Gen_Data.
3. Click the "Load Data" button.
4. If it's necessary to manually manipulate the loaded data use the buttons to navigate the pointer (red gizmos, remember to have your gizmos on) and select the kind of tile you want that specific coordinate to be
5. Choose between the two Generation.





  
## Tile Generation
### How to generate the Dungeon using a tile Set
![Tile generation](https://media.giphy.com/media/sfdtRsBCjHgY6DTkvM/giphy.gif)
1. Create a new TileSet rule from the top toolbar  PCG Algorithm -> Spawn TileSet Rule.
2. Find the TileSet rule in the designated folder   Resource Folder => Resources_Algorithms => Tile_Sets_Ruleset.
3. Populate the created rule by giving the prefab to spawn and the occurrence value (ratio of which it will spawn in respect to other tiles in the list).
4. Load the tileset from the loading section in the PCG Element object.

### Type of Tile Dungeon Generation Methods

There are two types of dungeon generation methods available in this system: Block Generation and Wall Directional Generation. Here's a brief explanation of each method:

#### 1. Block Generation

Block Generation is a method that uses cubes as the assets for constructing the dungeon walls, ceilings, and floors. This method is ideal when you prefer a more grid-based or blocky appearance for your dungeon. The dungeon layout will be generated using the provided 2D procedural texture, and the cubes will be placed accordingly to form the final 3D structure.  

![block type gen](https://imgur.com/oO2cz6v.jpg)

#### 2. Wall Directional Generation

Wall Directional Generation is a method that creates the dungeon layout by analyzing adjacent tile type and using a single wall type asset to build the dungeon. This method adjusts the orientation of the wall asset based on the tile coordinates next to the wall tile. For example, if there is a wall tile with void tiles on its left and right, the code will generate the wall assets in those directions. This method allows for more flexibility in terms of the dungeon's appearance and structure.

![dir type gen](https://imgur.com/th3kByv.jpg)

Choose the generation method that best suits your needs and the desired visual style for your dungeon.





    



### How to use the Chunk system
![Chunk system](https://imgur.com/SOg3t7a.gif)

Insert any entity that should be activating the chunk system in the Player List on the PCG Element object.


## Vertice Generation
### How to generate the Dungeon Mesh
![Vertice Generation](https://media.giphy.com/media/lNnBRzpw4PYefJJCmb/giphy.gif)
### How to export the mesh to blender
![Exporting Vertice Generation](https://media.giphy.com/media/YtPrupx1kyCsLDgVjf/giphy.gif)  
REMEMBER TO USE BINARY OR ELSE IT WONT WORK



# Wave Function Collapse (WFC)
The Wave Function Collapse algorithm uses a set of predefined patterns to generate dungeons that obey certain constraints. By defining a set of input patterns, the algorithm can create a dungeon with a specific aesthetic and structural coherence. This algorithm is particularly useful for generating dungeons with a consistent style or theme.

1. Create a folder in the Resource folder that contains all the tiles necessary for the generation ONLY
2. Open the WFC Algoritm component by selecting it in the main Algorithm section and pressing the "Load Algortihms Component" button.
3. Insert the file of the folder containing the tiles in the "TileSet Objects File Name" section and press the "Load TileSet" button.
<br><br>
4. Decide the way to populate the Ruleset
To pupolate the rule set for this algorithm there are 2 ways

## Using the Image System
1.  Drag the texture in the texture2D section. The max pixel size available is 64 by 64, remember ot set filter mode to point (no filter) and to allow read and write.
2. Press the "Transalte Texture" button and the "Col To Int List" will be populated with all the colours of the pixels available.
3. In the "Col To Int List" set which pixel corresponds to which element in the "Tile Set" list.
4. Click the "Run Texture Algo" button to populate the rule set.  
![Tile generation](https://media.giphy.com/media/DZSKmCk9XNK5q1QtRh/giphy.gif)

<br>
<br>  

## Using the Graphing System  
1. Deselect the "use texture" Check box.
2. Open the Graphing system window from the top toolbar PCG Algorithm -> WFC RuleBuilder. 
3. On the toolbar of the graphing window insert the name of the folder containing the tiles nad press "Refresh Rules"
4. Use the A S D key to spawn on of the Nodes depending on the necessity.
* Main Rule node: This node has four inputs (left, right, up, and down) and represents a specific tile. Users can connect other nodes to these inputs to define the tile's connectivity rules. 
* Sub Rule node: This node represents a side tile and connects to one of the inputs of the Main Tile node, specifying the allowed connection for that side of the main tile.
* Quick Rule node: This node has checkboxes for left, right, up, and down, rather than inputs, and is used for tiles that can connect to any other tile. Simply check if that side is open and deselect if that direction is closed.  
5. Save the ruleSet by giving it a name. The rule set can be found in Resource Folder => Resources_Algorithms => WFC_Rule_Sets.
6. Input the name of the Rule Set File Name in the text box and click the "Load Rule Set" button to load the rule set.  
![Tile generation](https://media.giphy.com/media/dFIl2eQf2LVW2yZIcz/giphy.gif)

<br>
<br>
5. Decide if to have tiles in the outer boundary and which tile index is on the outer boundary and Click the "Run WFC algo" button.
