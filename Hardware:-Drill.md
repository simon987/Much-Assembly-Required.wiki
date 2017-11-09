Apachicorp's _APH13 Mining drill_ is an all-in-one solution for all your excavation needs! Its electric motor can operate at two different speeds.

### Specifications
Manufacturer: Apachicorp  
Version: 1.0B  
Default address: `0x0005`  
Hardware ID: `0x0005`  

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `POLL` | `0 kJ` | Get the status of the drill |
| `2` | `GATHER_SLOW` | `14,000 kJ` | Gather the resource located under the Cubot (4 tick) |
| `3` | `GATHER_FAST` | `20,000 kJ` | Gather the resource located under the Cubot (1 tick) |

The drill status is either `STATUS_OK` (`0x0000`) or `STATUS_BUSY` = (`0x0001`). When trying to activate the mining drill while it is busy, it will fail silently.