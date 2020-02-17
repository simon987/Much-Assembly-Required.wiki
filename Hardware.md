The game's microprocessor can handle up to 65535 hardware devices connected to addresses 0x0000-0xFFFF. Hardware devices can interact with the CPU, its memory and its registers. 

The **HWQ** (Hardware Query) instruction can be used to get information about the hardware connected at an address.

Example:
```assembly
MOV A, 0x0005
HWQ A
; The hardware id of the hardware at address 0x0005 is stored in the B register
; If there is no hardware device connected at this address, B = 0
```

The **HWI** (Hardware Interupt) instruction sends an interrupt to the hardware device at the specified address
```assembly
INVENTORY_HW equ 0x0006 ; An inventory module is connected at address 0x006. Define a constant
MOV A, 1 ; The Inventory hardware expects 1 (POLL) or 2 (CLEAR)
HWI INVENTORY_HW
; B = current held item id 
```

### Hardware Devices:

| Device | Default Address |
| -------- | ------- |
| [Legs](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Legs) | `0x0001` |
| [Laser](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Laser) | `0x0002` |
| [LiDAR](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-LiDAR) | `0x0003` |
| [Keyboard](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Keyboard) | `0x0004` |
| [Drill](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Drill) | `0x0005` |
| [Inventory](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Inventory) | `0x0006` |
| [Random number generator](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Random-Number-Generator) | `0x0007` |
| [Clock](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Clock) | `0x0008` |
| [Hologram Projector](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Hologram-Projector) | `0x0009` |
| [Battery](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Battery) | `0x000A` |
| [Floppy Drive](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Floppy-Drive) | `0x000B` |
| [Radio Receiver](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Radio-Receiver) | `0x000C` |
| [Universal Com Port](https://github.com/simon987/Much-Assembly-Required/wiki/(Hardware)-Universal-Com-Port) | `0x000D` |
| [Core]() | `0x000E` |
| [Shield]() | `0x000F` |
| [Construction Arm]() | `0x0010` |