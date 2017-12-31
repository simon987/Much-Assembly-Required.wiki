Bexsh Optics's _Multi Purpose Laser_ is an indispensable tool for any automated machinery! Its revolutionary design enables precise transfer of items over a distance of 1 tile using only a fraction of the energy of the ordinary robotic arm.

### Specifications
Manufacturer: Bexsh Optics  
Version: 1.0B  
Default address: `0x0002`  
Hardware ID: `0x0002`  

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `1` | `LASER_WITHDRAW` | `30 kJ` | Withdraw the desired item |
| `2` | `LASER_DEPOSIT` | `30 kJ` | Deposit the desired item |

Specify the desired item by setting the value of the B register with an item ID.