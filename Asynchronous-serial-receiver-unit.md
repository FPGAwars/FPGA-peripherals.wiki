![](https://github.com/Obijuan/FPGA-peripherals/raw/master/uart-rx/images/uart-rx-ports.png)

[Access to the repo](https://github.com/Obijuan/FPGA-peripherals/tree/master/uart-rx)

# Introduction
Asynchronous serial receiver unit for the **Icestick board**, synthetized with Opensource [Icestorm tools](http://www.clifford.at/icestorm/)

# Features
* **Baudrates**: 300, 600, 300, 600, 1200, 4800, 9600, 19200, 38400, 115200
* **Clock frequency**: 12Mhz
* **Start bits**: 1
* **Data bits**: 8
* **Parity**: None
* **Stop bits**: 1
* **Description language**: Verilog
* **Toolchain**: Opensource: [Yosys](https://github.com/cliffordwolf/yosys), [Arachne-pnr](https://github.com/cseed/arachne-pnr), [Icestorm project](http://www.clifford.at/icestorm/)