Welcome to the _Coreboard_ ZB020 and _Baseboard_ wiki!

This is a placeholder for information found or discovered for the Coreboard ZB010/ZB020 Zynq-7000 modules and its Baseboard schematics.

The Coreboard ZB020 module implements the Xilinx xc7z020clg400-2 capable of operating up to 766.0 MHz. The module has 2x Micron MT41K256M16HA-125:E for a total of 1GByte DDR3 RAM.

### Core Module Supplies
The Coreboard module power is supplied from its expansion header J1 pins VCC_5V0. This voltage is attached to the TPS62140 buck regulators only. Although labelled as VCC_5V0, this component is capable of accepting up to 17V maximum. However, the Coreboard operational voltage maximum is limited by the input capacitors C1, C2, C3 & C4 rating, which is probably 16V, so the _**safe limit**_ would be around 12V.  
The 4 buck regulators generate the main operational FPGA and DDR3 voltages of 1.0V, 1.5V 1.8V and 3.3V. These regulated voltages are also given out through the expansion header for a baseboard to use.

### FPGA Bank Supplies
Bank 0 power is fixed at 3.3V  
Bank 1 power is attached to core expansion header J1 as VCC_B501. Baseboard fixes this as 1.8V  
Bank 13 power (for ZB020 only) is attached to module expansion header J3 as VCC_B13. Baseboard currently fixes this at 3.3V through R7. Other options are available through R10, R31).  
Bank 34 power is attached to core expansion header J1 as VCC_B34. Baseboard currently fixes this at 3.3V through R5. Other options are through R8, R14.  
Bank 35 power is attached to core expansion header J1 as VCC_B35. Baseboard currently fixes this at 3.3V through R6. Other options are throuhg R9, R17.  


