NOTE: This is based off of a quick reading of the source code. YMMV - mlaga97

### Specifications
Manufacturer: Apachicorp  
Version: ????
Default address: `0x000C`  
Hardware ID: `0x000C`

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `RADIO_LISTEN` | `? kJ` | Writes the number of messages to B, and copies the messages to RAM starting at address X |

The maximum number of messages per tick appears to be 16.