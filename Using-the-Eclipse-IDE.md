# Installation Guide
The installation guide describes the setup of the Eclipse IDE of the gcc toolchain for coding, flashing and debugging the emb6 targets.
##Supported Targets
In the following table you will have an overview of the available targets with related information.

|TARGET           |MCU                 |Transceiver      |TOOLCHAIN        |DEBUGGER|
|-----------------|--------------------|-----------------|-----------------|--------|
|Atany900         |ATMEGA1281          |AT86RF212        |avr-gcc          |        | 
|Efm32stk3600     |EFM32LG990F256      |AT86RF212b       |arm-none-eabi-gcc|J-Link  |
|SamD20XplainedPro|SAMD20J18 AT86RF212b|arm-none-eabi-gcc|OpenOCD          |        |

## Eclipse IDE
Eclipse is an open source development environment and is used to develop the C/C++ based applications.
Eclipse offers the possibilities to expand the functionality with plugins to the users need. For the selected
targets a cross-compiler and linker has to be installed. Therefore a basic environment for building C/C++
programs is necessary. To complete the environment a debugger has to be installed. 

Download the latest version of eclipse from:
https://eclipse.org/downloads/

With the compatible IDE extension for C/C++ Developer (CDT) and install the IDE. The version used
for this installation guide was Kepler:
https://eclipse.org/downloads/packages/release/Kepler/SR2

But the version Luna is also possible:
https://eclipse.org/downloads/packages/release/Luna/R.

Additional installation instructions can be found on:
http://www.eclipse.org/cdt/downloads.