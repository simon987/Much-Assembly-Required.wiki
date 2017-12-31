This good old random number generator from Cube Electronics is the perfect tool for all your randomization needs!

### Specifications
Manufacturer: 立方電子  
Version: 1.0B  
Default address: `0x0007`  
Hardware ID: `0x0007`   
Random number bounds: `0x0000` - `0xFFFF`

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| (any) | `RANDOM_POLL` | `1 kJ` | Copy a randomly generated word into the B register  |