Apachicorp's _APH13 Mining drill_ is an all-in-one solution for all your excavation needs! Its electric motor can operate at two different speeds.

### Specifications
Manufacturer: Apachicorp  
Version: 1.0B  
Default address: `0x0005`  
Hardware ID: `0x0005`  

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `DRILL_POLL` | `0 kJ` | Get the status of the drill and store it into register `B` |
| `2` | `DRILL_GATHER_SLOW` | `1,400 kJ` | Gather the resource located under the Cubot (4 tick)* |
| `3` | `DRILL_GATHER_FAST` | `2,000 kJ` | Gather the resource located under the Cubot (1 tick) |

\* See [Issue #10](https://github.com/simon987/Much-Assembly-Required/issues/10)

The drill status is either `STATUS_OK` (`0x0000`) or `STATUS_BUSY` = (`0x0001`). When trying to activate the mining drill while it is busy, it will fail silently.