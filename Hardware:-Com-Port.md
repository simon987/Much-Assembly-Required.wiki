NOTE: This is based off of a quick reading of the source code. YMMV - mlaga97

### Specifications
Manufacturer: Apachicorp  
Version: ????
Default address: `0x000D`  
Hardware ID: `0x000D`

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `0` | `SELF_CLEAR` | `0 kJ` | Clear the console output |
| `1` | `POLL` | `4 kJ` | Read all messages in the console buffer to memory at X, sets B to the number of messages |
| `2` | `FRONT_PORT_OUT` | `20 kJ` | Copies 8 words starting from the address in X to the object directly in front of the cubot |
| `3` | `SELF_OUT` | `1 kJ` | Copies 8 words starting from the address in X to the console output |