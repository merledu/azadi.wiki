Almost all the micro-controllers and SoCs in the industry have either on board flash memory or require external memory to be interfaced with the chip via a serial interface such as SPI. Furthermore in soft-core CPU designs, flash has become a vital component as many FPGAs load their configurations on power up from flash. The interesting thing here is that the configuration that is loaded onto the FPGA takes up very little memory and there’s usually plenty of space available for user applications to be loaded from non-volatile memory and without using the JTAG. 

Flash can not be treated like normal memory. While you can read from flash fairly quickly, writing to flash is more problematic. If you want to change something in flash, you have the choice of erasing the flash–that is to turn bits to ones and hence the bytes to 8'hFF, and then programming the flash, also known as turning bits to zeros. 

For these reasons, flash memory make a good ROM addition to your design. Furthermore, no matter how hard we try to keep our interface with the flash device dependent, we always land up with some parameters that have to be set according to vendor specific chips. More on that later. Let us start by reviewing what a flash controller can do and how many modes it can operate in when communicating with the flash.

# Adding a QSPI Flash Controller

The first functionality that we implemented in our flash controller is it's ability to read from flash memory. A basic read SPI transaction could read one word every 64 clock cycles. 8 of those cycles are for the read command, 24 cycles for the address and then the data that is read back takes 32 cycles. 

![Basic SPI read transaction](https://drive.google.com/file/d/1exHTHqk3axCRkEWSv5WtgbzmSh1BAdIn/view?usp=sharing)