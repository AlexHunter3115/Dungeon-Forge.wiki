If you are experiencing issues with the Dungeon Generator asset pack, refer to the following troubleshooting guide for possible solutions.

## Possible Console Log Errors

### ArgumentException: Getting control 12's position in a group with only 12 controls when doing repaint Aborting

Can be ignored.
<br>




## Error Messages

### Invalid Tile Rules Given
The tile objects to be used in the tile generation were not given, each of the arrays (Ceiling, Floor and Walls) need to be populated.

For guidance on how to populate it navigate to   Library Usage => Generation Methods and how to use the them => Tile Generation.

<br>

## Unintended behaviours

### Drop doesn't open any more
Unity's inspector only refreshes when the object is selected, if the drop-down menu does not open it means the object is not selected. Even if the object is locked using the lock feature in the inspector this issue will arise, the user should select the actual object in the scene for the drop-down to work.
<br>



## Performance Issues
If the generation process is slow or causes performance issues, there are several possible causes:

* Incorrect parameters
* Insufficient Space
* Algorithm Error
