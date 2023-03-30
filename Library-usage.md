# Library Usage
In addition to generating dungeons, the Dungeon Generator asset pack also includes a library of functions that you can use to build upon the generated content. These functions can be accessed through the DungeonGenerator class in your Unity scripts.

## Accessing the Library
To access the library functions, simply add a reference to the DungeonGenerator class in your script. For example:
```
using DungeonForge.Utils;  // to use the the Util classes import the namespace

public class testScirpt : MonoBehaviour
{
    private DFTile[,] perlinNoiseGrid = new DFTile[512,512];  // initiate the varaible grid of type DFTile 

    private void Start()
    {
        DFGeneralUtil.RestartGrid(perlinNoiseGrid);   // Initilaize all the values
        DFAlgoBank.PerlinNoise(perlinNoiseGrid, 23, 4, 0.5f, 0.3f, 1002, 3000);  // Use the built in function to set the weights of each tile using the 
                                                                                    perlin noise algorithm
    }
}
```
Once you have a reference to the DungeonGenerator class, you can call any of the functions provided by the library.

## Library Functions
Below are some examples of the functions provided by the Dungeon Generator library:

GetRooms()
Returns a list of all the rooms in the generated dungeon.
```
List<Room> rooms = dungeonGenerator.GetRooms();
foreach (Room room in rooms) {
    // Do something with the room
}
```


