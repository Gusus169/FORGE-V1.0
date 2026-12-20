# Build evidence

I am using my ASIC test for the build proof of forge 

What's Happening in the Video?
The IcePi FPGA runs my controller’s Verilog. It requests channels 0, 1, and 2 and receives readings over SPI from Forge, my custom dev board, which emulates the MCP3008 ADC. Forge cycles through three sets of values written in code, and the FPGA uses these readings to generate the red, green, and blue PWM outputs. These outputs drive the onboard FPGA LEDs and are also connected to three external pins for demonstration.

So basically, in this test the dev board is making up readings like the MCP3008 (an analog-to-digital IC) would, and the IcePi is producing results based on the virlog and the input fed to it

https://github.com/user-attachments/assets/71e6d715-23fc-4ac0-8e6c-dc67d3a1fa8e

