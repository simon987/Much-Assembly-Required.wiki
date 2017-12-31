Generic Universe clock. 

### Specifications
Manufacturer: 立方電子  
Version: 1.0B  
Default address: `0x0008`  
Hardware ID: `0x0008`   

### Interrupt Behavior 
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| (any) | `CLOCK_POLL` | `0 kJ` | Get the current time in ticks since the beginning of the universe as a 32-bit number stored in B:C (least significant bits in C)  |