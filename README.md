# Forge V1.0

### A Raspberry Pi Pico-sized RP2040 development board with battery support and an RGB indicator

<div align="center">
   
[Key Features](#key-features) • [PCB](#pcb) • [Credits](#credits) • [License](#license)

<img width="900" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/banner1.png.png" />

<img width="900" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/banner2.png.png" />

</div>


## Key Features

- **RP2040** microcontroller, dual-core ARM Cortex-M0+
- **Raspberry Pi Pico form factor** for compatibility
- **Battery charging** with MCP73831 IC and DW01A+FS8205A protection, JST-PH connector for 1S LiPo
- **MCP1700 LDO regulator** for efficient 3.3V power
- **WS2812B RGB LED** for status indication
- **USB-C** connectivity
- **Dedicated Reset and BOOTSEL buttons**
- **16MB SPI flash** (W25Q128JVS)
- Custom silkscreen artwork



## Schematic

![Schematic](assets/Schematic_new.png)

## PCB

<div align="center">
   
|         **Top Copper Layer**            |
|:--------------------------------------: |
|<img width="900" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/top_copper_layer.png" />|
|       **Bottom Copper Layer**           |
|<img width="900" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/bottom_copper_layer.png" />|



|**Front Assembly:**|**Back Assembly:**|
|-------------------|------------------|
|<img width="800" height="650" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/assemblyfront.png"/>|<img width="800" height="650" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/assemblyback.png"/>|




|         **Physical Assembly**            |
|:--------------------------------------: |
|<img width="850" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/built_front.jpg" />|
|       **Physical Assembly**           |
|<img width="850" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/built_back.jpg" />|

</div>



<!--
### JLCPCB Order
![JLCPCB](assets/jlcpcb.png.png)
-->
## Errors: Found & Fixed

While building the physical project, I found two issues. One was really out of nowhere, and the other was just being amateur.

- The first one is related to the power regulator. After assembling the dev board, I measured across it with a multimeter to find any shorts or any other fault; I didn't find any shorts, but I did find a serious issue: the 3.3V rail was running at 4.7V. After a long troubleshooting session, I found the issue, which was the pinout of the voltage regulator. Pins 2 & 3 were flipped in the schematic; they were the power in and power out. A temporary fix was made using a jumper cable to check if that was the sole issue affecting the voltage, and it was. A permanent fix was done by scratching off insulation from the PCB and re-soldering the regulator in the correct manner.

<div align="center">
   
|**Temproary Fix:**|**Permanent Fix:**|
|-------------------|------------------|
|<img width="800" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/temporary_fix.jpg" />|<img width="800" height="550" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/permanent_fix.jpg" />|

</div>

- Another issue was a capacitor being placed in series for the RGB LED; it was an embarrassing mistake; hence, I will not let that happen again. To fix it, the capacitor was removed, and the two pads were connected with some solder and a tiny piece of wire.

<div align="center">
     
|       **Capicitor Fix**                   |
|:-----------------------------------------:|
|<img width="750" height="750" alt="image" src="https://github.com/Gusus169/FORGE-V1.0/blob/main/assets/Capicitor_fix.jpg"/>|

</div>

- Both of these have been fixed in the source and production files of the repo
  

## Credits

This project uses:
- [KiCad](https://www.kicad.org/)
- [Blender](https://www.blender.org/) for 3D renders
- Based on [Hack Club dev board tutorial](https://macondo.hackclub.com/docs/build-a-devboard#starting-the-schematic)

## License

Apache License 2.0
