# Introduction

Asynchronous serial transmitter unit for the **Icestick board**

# Features
* **Baudrates**: 300, 600, 300, 600, 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200
* **Clock frequency**: 12Mhz
* **Start bits**: 1
* **Data bits**: 8
* **Parity**: None
* **Stop bits**: 1
* **Description language**: Verilog
* **Toolchain**: Opensource: Yosys, Arachne-pnr, Icestorm project

# Serial packages

Serial packages consist of three parts: the start bit, the 8-bit data and the stop bit

![](https://github.com/Obijuan/FPGA-peripherals/raw/master/uart-tx/images/serial-package-1.png)

Example of the serial transmission of the K character (ASCII 0x4B: Binary: 01001011)

![](https://github.com/Obijuan/FPGA-peripherals/raw/master/uart-tx/images/serial-package-2.png)

# UART-TX details
## Ports

![](https://github.com/Obijuan/FPGA-peripherals/raw/master/uart-tx/images/uart-tx-ports.png)

## Chronogram

## Block diagram

## Controller

# Examples of use

# More info
* [Asynchronous Serial Transmitter and Receiver, on FPGA](http://www.esng.dibe.unige.it/deeds/LearningMaterials/LM/T050/050430_AsynchSerialTXRX_On_FPGA/Index.htm)
* [Tutorial. Capítulo 24: Unidad de transmisión serie asíncrona](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki/Cap%C3%ADtulo-24%3A-Unidad-de-transmisi%C3%B3n-serie-as%C3%ADncrona) (In spanish)