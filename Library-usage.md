# Library Usage
In addition to generating dungeons, the Dungeon Forge asset pack also includes a library of functions that you can use to build upon the generated content. These functions can be accessed through the DFAlgoBank class in your Unity scripts.

## Accessing the Library
To access the library functions, simply add a reference to the name space "DungeonForge.Utils" class in your script. For example:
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
Once you have a reference to the DFAlgoBank class, you can call any of the functions provided by the library.

## Library Functions
Below are some examples of the functions provided by the Dungeon Generator library:

<br\>

### Perlin Noise Section


#### Perlin Noise
##### Brief description: Generate a Perlin noise map with values ranging from 0 to 1.

##### Function signature:
```public static void PerlinNoise(DFTile[,] gridArr, float scale, int octaves, float persistance, float lacu, int offsetX, int offsetY, float threashold = 0)```

##### Input parameters:
* gridArr: The 2D array of DFTile objects.
* scale: The scale of the Perlin noise.
* octaves: The number of octaves to use in the noise generation.
* persistance: The persistence value (influences amplitude changes across octaves).
* lacu: The lacunarity value (influences frequency changes across octaves).
* offsetX: The x-axis offset for the noise generation.
* offsetY: The y-axis offset for the noise generation.
* threashold: If this value is bigger than 0, anything below will have a set weight of 0, and anything above will have a set weight of 1.

<br><br>



#### Perlin Noise Smooth Step
##### Brief description: Apply a smooth step function to the weightings of the Perlin noise.

##### Function signature:
```public static void PerlinNoiseSmoothStep(DFTile[,] gridArr, float scale, int octaves, float persistance, float lacu, int offsetX, int offsetY)```

##### Input parameters:
* gridArr: The 2D array of DFTile objects.
* scale: The scale of the Perlin noise.
* octaves: The number of octaves to use in the noise generation.
* persistance: The persistence value (influences amplitude changes across octaves).
* lacu: The lacunarity value (influences frequency changes across octaves).
* offsetX: The x-axis offset for the noise generation.
* offsetY: The y-axis offset for the noise generation.

<br><br>


#### Perlin Noise Easing Out
##### Brief description: Apply easing out functions to the weightings of the Perlin noise, resulting in lots of highs and a quick fall.

##### Function signature:
```public static void PerlinNoiseEasingOut(DFTile[,] gridArr, float scale, int octaves, float persistance, float lacu, int offsetX, int offsetY, int formulaType)```

##### Input parameters:
* gridArr: The 2D array of DFTile objects.
* scale: The scale of the Perlin noise.
* octaves: The number of octaves to use in the noise generation.
* persistance: The persistence value (influences amplitude changes across octaves).
* lacu: The lacunarity value (influences frequency changes across octaves).
* offsetX: The x-axis offset for the noise generation.
* offsetY: The y-axis offset for the noise generation.
* formulaType: Number from 1 to 4. 1 = Quadratic easing, 2 = Cubic easing, 3 = Quartic easing, 4 = Exponential easing.

<br><br>




#### Perlin Noise Smooth Start
##### Brief description: Apply a smooth start function to the weightings of the Perlin noise, resulting in flat-ish lands with occasional high peaks.

##### Function signature:
```public static void PerlinNoiseSmoothStart(DFTile[,] gridArr, float scale, int octaves, float persistance, float lacu, int offsetX, int offsetY)```

##### Input parameters:
* gridArr: The 2D array of DFTile objects.
* scale: The scale of the Perlin noise.
* octaves: The number of octaves to use in the noise generation.
* persistance: The persistence value (influences amplitude changes across octaves).
* lacu: The lacunarity value (influences frequency changes across octaves).
* offsetX: The x-axis offset for the noise generation.
* offsetY: The y-axis offset for the noise generation.

<br><br>



#### Perlin Noise Absolute Value
##### Brief description: Apply an absolute value function to the weightings of the Perlin noise, which is good for creating channels.

##### Function signature:
```public static void PerlinNoiseAbsoluteValue(DFTile[,] gridArr, float scale, int octaves, float persistance, float lacu, int offsetX, int offsetY, float absoluteValue)```

##### Input parameters:
* gridArr: The 2D array of DFTile objects.
* scale: The scale of the Perlin noise.
* octaves: The number of octaves to use in the noise generation.
* persistance: The persistence value (influences amplitude changes across octaves).
* lacu: The lacunarity value (influences frequency changes across octaves).
* offsetX: The x-axis offset for the noise generation.
* offsetY: The y-axis offset for the noise generation.
* absoluteValue: The threshold used for the absolute value function applied to the noise weight.

<br><br>


### Pathfinding Section

