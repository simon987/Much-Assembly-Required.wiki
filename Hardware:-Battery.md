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
| `1` | `POLL` | `0 kJ` | Copy the current charge of the battery in kJ in the B register  |
| `2` | `GET_MAX_CAPACITY` | `0 kJ` | Copy the maximum capacity of the battery in the B register |