Bexsh Optics's LiDAR device is used to accurately map the area around your Cubot. It is equipped with an on board path finding module and is able to detect underground resources such as iron or copper.

### Specifications
Manufacturer: Bexsh Optics  
Version: 1.0B  
Default address: `0x0003`  
Hardware ID: `0x0003`  

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `LIDAR_GET_POS` | `0 kJ` | Copy the current (x,y) coordinates in the World in the X and Y registers |
| `2` | `LIDAR_GET_PATH` | `50 kJ` | Calculate the shortest path to the specified coordinates and copy it to memory|
| `3` | `LIDAR_GET_MAP` | `10 kJ` | Generate the current World's map and copy it to memory starting at the address specified in the X register |
| `4` | `LIDAR_GET_WORLD_POS` | `0 kJ` | Copy the current (x,y) coordinates in the Universe in the X and Y registers |

`LIDAR_GET_PATH` generates a path as a direction sequence of 1 word each starting at memory address `0x0000`. You indicate the coordinates of the destination with the X and Y registers, and specify the desired range (Manhattan distance from the destination) with the B register. For example, if you want to get within 1 tile of a biomass blob, specify a distance of `1`. The last word in the sequence is `0xAAAA` to indicate the end of the path. A single value of `0xFFFF` is set at memory address `0x0000` to indicate an invalid path.   
`NORTH` = `0x0000`  
`EAST` = `0x0001`  
`SOUTH` = `0x0002`  
`WEST` = `0x0003`  


`LIDAR_GET_MAP` generates a map of the current world as a tile sequence of 256 words starting at the memory address in the X register, each word representing a tile. The LiDAR starts reading the tiles west to east, north to south: (0,0) (1,0) (2,0) ... (15,0) (0,1) (1,1) ...

Each tile is encoded as a bit field:  
`1000 0000 0000 0000` (`0x8000`) : Blocked (wall) tile  
`0100 0000 0000 0000` (`0x4000`) : Biomass  
`0010 0000 0000 0000` (`0x2000`) : Factory  
`0001 0000 0000 0000` (`0x1000`) : Radio Tower  
`0000 1000 0000 0000` (`0x0800`) : Vault  
`0000 0100 0000 0000` (`0x0400`) : Electric Box  
`0000 0010 0000 0000` (`0x0200`) : Iron tile  
`0000 0001 0000 0000` (`0x0100`) : Copper tile  
`0000 0000 1000 0000` (`0x0080`) : Cubot  
`0000 0000 0100 0000` (`0x0040`) : NPC   
`0000 0000 0010 0000` (`0x0020`) : Portal  
`0000 0000 0001 0000` (`0x0010`) :     
`0000 0000 0000 1000` (`0x0008`) :     
`0000 0000 0000 0100` (`0x0004`) :     
`0000 0000 0000 0010` (`0x0002`) :     
`0000 0000 0000 0001` (`0x0001`) :     