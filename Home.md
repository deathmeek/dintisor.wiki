### Setup and building guide:

Tools:

* ARM toolchain: https://launchpad.net/gcc-arm-embedded
* NORDIC SDK: https://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51-SDK
* JLink programmer: https://www.segger.com/jlink-software.html
* Eclipse ARM: http://gnuarmeclipse.livius.net/blog/

Tested versions:

* toolchain version: 4.9-2015q1-20150306-linux, 5.2-2015q4-20151219-linux, 5.2.0-3.fc23
* SDK version: 6.1.0_b2ec2e6, 8.0.0_5fc2c3a, 9.0.0_2e23562
* JLink version: 4.98.5, 5.10.7

setup guide: https://www.tamasbondar.info/tech/compiling-for-nRF51822-with-make-and-gcc-on-linux

modify 'nrf51822/Source/templates/gcc/Makefile.posix' with compiler path and version (4.9.3)

JLink script params: "device nrf51822_xxaa" "w4 4001e504 1" "loadbin ${workspace_loc:/blinky_example/gcc}/_build/blinky_gcc_xxaa.bin 0" "r" "g"

GDB server: JLinkGDBServer -if SWD -device nrf51822_xxaa

Alternate guides:

* https://devzone.nordicsemi.com/tutorials/7/development-with-gcc-and-eclipse/
* https://devzone.nordicsemi.com/blogs/18/development-with-eclipse-and-gcc/