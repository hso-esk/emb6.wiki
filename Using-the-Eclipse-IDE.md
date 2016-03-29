# Installation Guide
The installation guide describes the setup of the Eclipse IDE of the gcc toolchain for coding, flashing and debugging the emb6 targets.

##Supported Targets
In the following table you will have an overview of the available targets with related information.

|TARGET           |MCU                 |Transceiver      |TOOLCHAIN        |DEBUGGER|
|-----------------|--------------------|-----------------|-----------------|--------|
|Atany900         |ATMEGA1281          |AT86RF212        |avr-gcc          |[AVaRICE](http://avarice.sourceforge.net/) |
|Atany900-Basic   |ATMEGA1281          |AT86RF212b       |avr-gcc          |[AVaRICE](http://avarice.sourceforge.net/) |
|Efm32stk3600     |EFM32LG990F256      |AT86RF212b       |arm-none-eabi-gcc|[J-Link](https://www.segger.com/jlink-software.html)  |
|Efm32stk3600     |EFM32LG990F256      |TI CC1120        |arm-none-eabi-gcc|[J-Link](https://www.segger.com/jlink-software.html)  |
|Efm32stk3600     |EFM32LG990F256      |TI CC1200        |arm-none-eabi-gcc|[J-Link](https://www.segger.com/jlink-software.html)  |
|SamD20XplainedPro|SAMD20J18           |AT86RF212b       |arm-none-eabi-gcc|[OpenOCD](http://openocd.org/) |
|Atany900pro      |SAMD20G18           |AT86RF212b       |arm-none-eabi-gcc|[OpenOCD](http://openocd.org/)|
|X86              |Linux               |Native (LCM)     |gcc              |gdb     |
*Supported Targets*

## Eclipse IDE
Eclipse is an open source development environment and is used to develop the C/C++ based applications.
Eclipse offers the possibilities to expand the functionality with plugins to the users need. For the selected
targets a cross-compiler and linker has to be installed. The emb6-Stack uses the gcc-toolchain. To complete the environment a board dependent debugger has to be installed. 

* Download the latest version of Eclipse IDE for C/C++ Developers from official website (https://eclipse.org/downloads/), preferable versions are (Kepler, Luna, Mars)  
* Additional installation instructions can be found on Eclipse CDT Downloads webpage (http://www.eclipse.org/cdt/downloads)

## GCC Toolchain
### GCC Toolchain for ARM and AVR architecture
Download and install GCC toolchains for ARM and AVR architectures from Launchpad (https://launchpad.net/gcc-arm-embedded/+download) for your OS: 
* **Windows** installation package (4.9-2015): https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update/+download/gcc-arm-none-eabi-4_9-2015q3-20150921-win32.exe
* **Linux** installation package (4.9-2015): https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update/+download/gcc-arm-none-eabi-4_9-2015q3-20150921-linux.tar.bz2
* **Linux** source package (4.9-2015): https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update/+download/gcc-arm-none-eabi-4_9-2015q3-20150921-src.tar.bz2
* Installation manual: https://launchpad.net/gcc-arm-embedded/4.9/4.9-2015-q3-update/+download/How-to-build-toolchain.pdf

### GNU ARM Eclipse plugin
With the GNU ARM Eclipse plugin a add-on is provided for the developer to setup and perform the compiling, linking and debugging. The GNU ARM Eclipse plugin can be installed directly using the Eclipse IDE with the included software update procedure at "Help/Install New Software...".  
Add following software repository to have the plug in available:  
http://gnuarmeclipse.sourceforge.net/updates

![GNU_ARM_PlugIn](https://raw.github.com/hso-esk/_meta/master/InstallGuide_GNU_ARM_PlugIn.PNG)
*Installation of GNU ARM PlugIn*

Open the property dialog at "Project->Properties->C/C++-Build->Environment" and add the path of
GNU ARM tool chain or the AVR Atmel Studio to the PATH variable of the belonging configuration.

|Architecture|Path                                                                   |
|------------|-----------------------------------------------------------------------|
|ARM         | \GNU Tools ARM Embedded\4.9 2014q4\bin                                |
|AVR         | \Atmel\Atmel Toolchain\AVR8 GCC\Native\3.4.1061\avr8-gnu-toolchain\bin|
*Path for GNU ARM and AVR Toolchain*

![MinGW_Path](https://raw.github.com/hso-esk/_meta/master/InstallGuide_MinGW_Path.png)
*Path for GNU ARM Toolchain*

##SCons
SCons is a replacement for make with improved features. SCons is based on Python what makes the
tool very powerful for the build process. To install SCons an installation of Phyton and the Phyton-
Win32-Extensions for Windows is required. Download the from following URL:  
* Phyton version 2.7.9: https://www.python.org/downloads/release/python-279/    
**Warning:** SCons requires a Phyton version below 3.0.  
* Phyton-Win32-Extensions for version 2.7.9: http://sourceforge.net/projects/pywin32/files/
* SCons version 2.3.4: http://www.scons.org/download.php

###Setup the target cofigurations
SCons provide the possibility to set up the several required target configuration in the SConsTarget file.
This configuration can be build as described in the chapter below.  
Example setup:
  
|Setting            |Value             |
|--------------     |------------------|
|Application        |coap as server    |
|Board              |samd20xpro_rf212  |
|MAC Address        |0x20B0            |
|Transmission Power |11dBm             |
|Receive Sensitivity|-100dBm           |
|Type of Modulation |MODULATION_QPSK100|
*Example for target configuration*

```
trg += [{
    'id'        : 'cs_xpro_212',
    'apps_conf' : [ coap_srv, udp_alive ],
    'bsp'       : get_descr(bsp, 'samd20xpro_rf212')
}]
```
*Supported target configurations with SCons can be found in root/targets.scons. Detailed descriptions on emb6's SCons building system are provided <a href="https://github.com/hso-esk/emb6/wiki/Building-emb6-with-SCons">here</a>.*

###SCons setup for the configurations
To build the configurations using SCons the build command and the path has to be adapted as follow:  
**Windows:** The default 'Build command' has to be modified exactly as shown in Figure below with
the '.bat' extension, i.e. Build command: 'scons.bat --target=cs_xpro_212'.

![SCons_Config_BuildCmd_BuilderSettings](https://raw.github.com/hso-esk/_meta/master/InstallGuide_SCons_Config_BuildCmd_BuilderSettings.png)
*Setup for SCons builder settings*

![SCons_Config_BuildCmd_Behavior](https://raw.github.com/hso-esk/_meta/master/InstallGuide_SCons_Config_BuildCmd_Behavior.png)
*Setup for SCons build behavior*

![SCons_Config_Path](https://raw.github.com/hso-esk/_meta/master/InstallGuide_SCons_Config_Path.png)
*Path for the SCons build procedure for Windows*  
**Attention:** Do not add the path to the global Windows PATH environment variable. Use the Eclipse
specific PATH variable as shown in figure above to get access to the tool chain. Adapt the settings described
above to your local settings and add this path setting to all used configurations.  
**Linux:** The build command is accordingly 'scons target=cs_xpro_212'. A special path setting is not necessary in the Linux environment.

## **Windows error: The command line is too long**
The error occurred because input of a command line during building process is too long. Information on command line string limitation is described <a href="https://support.microsoft.com/en-us/kb/830473">here</a>.
A solution to this problem is to shorten identifier name of the target. Example below demonstrates the solution. The upper script uses a long identifier name, which causes the error. The lower script fixes the error with a short name.
```
trg += [{
    'id'        : 'dc_stk3600_cc112x_long_name', # causes the error 'The command line is too long' on Windows
    ...
}]
``` 
``` 
trg += [{
    'id'        : 'dcStk1120',	# a shorter name that fixes the error
    ...
}]
```

## **Errors on some GNU ARM GCC toolchain**
While building the emb6 stack, C library related errors might occur on some specific versions of the GNU ARM GCC toolchain. Therefore it is recommended to use version 4.9.2015q3 for building the stack.
