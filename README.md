# Forge V1.0

### A Raspberry Pi Pico-sized RP2040 development board with battery support and an RGB indicator

[Key Features](#key-features) • [PCB](#pcb) • [Credits](#credits) • [License](#license)

![Forge Banner](assets/banner1.png.png)

![Forge Banner](assets/banner2.png.png)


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

![Schematic](assets/schematic.png.png)

## PCB

<div align="center">
   
|         **Top Copper Layer**           |
|:--------------------------------------:|
|![Top Layer](assets/pcb_front.png.png)  |
|       **Bottom Copper Layer**          |
|![Bottom Layer](assets/pcb_back.png.png)|



|**Front Assembly:**|**Back Assembly:**|
|-------------------|------------------|
|![PCB Front](assets/assemblyfront)|![PCB Back](assets/assemblyback)|

</div>

### JLCPCB Order

![JLCPCB](assets/jlcpcb.png.png)

## Credits

This project uses:
- [KiCad](https://www.kicad.org/)
- [Blender](https://www.blender.org/) for 3D renders
- Based on the [Hack Club dev board tutorial](https://macondo.hackclub.com/docs/build-a-devboard#starting-the-schematic)

## License

MIT
