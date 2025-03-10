Memory regions are mapped as follows:

## Standby RAM (SRAM). 
4-Kbytes of static RAM
Mapped to 0x00ffe000 in the bootloader
Memory addresses 0x00ffe000 to 0x00fff000 are therefore located in the SRAM.

It should be noted that the bootloader sets the SP (stack pointer) and USP (user stack pointer) to 0x00ffe500 which means that the SP will grow downwards from 0x00ffe500 as it gets larger. The other half of the SRAM appears to be used for variables as there are numerous references to memory addresses between 0x00ffe501 and 0x00fff000.

## System Integration Module (SIM). 
The SIM manages the following spaces

| Start Address | Block Size | End Address | Chip Select | Notes |
|---------------|------------|-------------|-------------|-------|
| 0x00ff8000    | 0x800      | 0x00ff87ff  | CS5         | This is the Dual Ported RAM referred to in the Funktionsrahmen. CS5 of the SIM provides a shared RAM that the Master and Slave CPUs can both access for the purposes of sharing information.|
| 