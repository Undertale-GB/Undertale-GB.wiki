## Overview
Room Local Variables are a set of 5 variables that are shared by all actors in a room. These variables are named "room_local_0X" (where X is a number from 0 to 4) and can be used to store information that is relevant only to the current room. The values of these variables can be set and read by any actor in the room, making them a powerful tool for creating dynamic and interactive game environments.

### Resetting Room Local Variables

To reset the values of all Room Local Variables to their default values (which is 0), you can use the "Room Locals Reset" script. This script can be found in the "Scripts" folder of your project. To use it, simply add a "Run Script" action to the room init and select "Room Locals Reset" from the list of available scripts.


### Variables
1. room_local_01
2. room_local_02
3. room_local_03
4. room_local_04
5. room_local_05

### Code : 
```nasm
VM_SET_CONST VAR_ROOM_LOCAL_01, 0
VM_SET_CONST VAR_ROOM_LOCAL_02, 0
VM_SET_CONST VAR_ROOM_LOCAL_03, 0
VM_SET_CONST VAR_ROOM_LOCAL_04, 0
VM_SET_CONST VAR_ROOM_LOCAL_05, 0
```

### adding more variables
If you ever need more variables you can allocate one in the global variable tab, make sure to name it room_local_0X (where X is the current number of your variable) and you also need to edit the reset script to make him reset your variable

## GBVM VM_SET_CONST DOC

`VM_SET_CONST IDX, VAL`

Assigns immediate value to the variable

- IDX: Target variable
- VAL: Source immediate value