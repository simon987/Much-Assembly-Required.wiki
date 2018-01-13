Apachicorp's _Medium Capacity Inventory_ adds one cargo slot to your Cubot's configuration. 

### Specifications
Manufacturer: Apachicorp  
Version: 1.0B  
Default address: `0x0006`  
Hardware ID: `0x0006` 

### Interrupt Behavior
| Value of A | Action | Energy cost | Result |
| --- | --- | --- | --- |
| `0` | `INV_CLEAR` | `100 kJ` | Safely destroy the contents of the inventory. If biomass was destroyed, recharges battery. |
| `1` | `INV_POLL` | `0 kJ` | Get the contents of the inventory (B = Item ID, `0x0000` if empty) |
