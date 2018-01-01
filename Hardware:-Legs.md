Articulated spider-like legs. Enables your Cubot to walk on standard surfaces.

### Specifications
Manufacturer: 立方電子  
Version: 1.0B  
Default address: `0x0001`  
Hardware ID: `0x0001` 

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `LEGS_SET_DIRECTION` | `20 kJ` | Set the direction |
| `2` | `LEGS_SET_DIRECTION_AND_WALK` | `100 kJ` | Set the direction and walk forward |

Specify the direction in the B register:  
`NORTH` = `0x0000`  
`EAST` = `0x0001`  
`SOUTH` = `0x0002`  
`WEST` = `0x0003`

### Notes

Only one direction change, and one walk can be performed per tick. Only the first direction change in a tick will be processed. If a `LEGS_SET_DIRECTION` then a `LEGS_SET_DIRECTION_AND_WALK` is performed in one tick, then the direction change from the `LEGS_SET_DIRECTION` will be handled, and the `LEGS_SET_DIRECTION_AND_WALK` will walk in that direction, ignoring its own set direction.