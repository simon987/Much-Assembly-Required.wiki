Generic medium-capacity battery. 

### Specifications
Manufacturer: 立方電子  
Version: 1.0B  
Default address: `0x000A`  
Hardware ID: `0x000A`   
Maximum Capacity: 60,000 kJ

### Interrupt Behavior 
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `BATTERY_POLL` | `0 kJ` | Copy the current charge of the battery in kJ into the B register  |
| `2` | `BATTERY_GET_MAX_CAPACITY` | `0 kJ` | Copy the maximum capacity of the battery into the B register |

Your Cubot will turn to a red color when its battery level is below 100kJ.

As of v1.2a, the only way to refill the battery is to use the temporary `REFILL` = `0xFFFF` value in the A register (see [#2](https://github.com/simon987/Much-Assembly-Required/issues/2)):
```assembly
MOV A, 0xFFFF
HWI 0x000A
````