# Library Usage
In addition to generating dungeons, the Dungeon Generator asset pack also includes a library of functions that you can use to build upon the generated content. These functions can be accessed through the DungeonGenerator class in your Unity scripts.

## Accessing the Library
To access the library functions, simply add a reference to the DungeonGenerator class in your script. For example:

`using DungeonGenerator;`

`public class MyScript : MonoBehaviour {`
    `DungeonGenerator dungeonGenerator;`

    `void Start() {`
        `dungeonGenerator = GetComponent<DungeonGenerator>();`
    `}`

    `// Use the library functions here`
`}`

Once you have a reference to the DungeonGenerator class, you can call any of the functions provided by the library.

## Library Functions
Below are some examples of the functions provided by the Dungeon Generator library:

GetRooms()
Returns a list of all the rooms in the generated dungeon.
`List<Room> rooms = dungeonGenerator.GetRooms();`
`foreach (Room room in rooms) {`
    `// Do something with the room`
`}`



