The first functionality that we implemented in our flash controller is it's ability to read from flash memory. A basic read SPI transaction could read one word every 64 clock cycles. 8 of those cycles are for the read command, 24 cycles for the address and then the data that is read back takes 32 cycles. 

![Basic SPI read transaction](basic-spi.png)

# Adding a QSPI Flash Controller

For a flash controller to be compatible with most of the flash memories available today, we need to be able to read them as quick as possible. This can be done if we group four data lines together instead of just one data line. This brings us down to 28 clock cycles per read, i.e. 8 cycles for getting into the QSPI mode, 6 cycles each for a 24-bit address and 24 dummy bits and finally 8 cycles for 32-bit data. 

![Basic QSPI read transaction](basic-qspi.png)

If we can start by sending the addres of the next read right afterwards instead of the flash command, we can save 8 clock cycles. This is called eXecute-In-Place (XIP) mode and brings the clock cycles per read count to 20.

![Basic QPSI read with XIP](basic-qspi-xip.png)