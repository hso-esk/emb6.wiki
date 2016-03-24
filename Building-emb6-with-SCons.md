## emb6 SCons script structure
Building emb6 stack is done via a set of SCons script files. 

```
root
|-- SConscript
|-- SConstruct
|-- targets.scons
|-- demo
|   |-- <app_name>
|       |-- client
|       |   |-- SConscript 
|       |
|       `-- server
|           |-- SConscript 
|    
|-- target
    |-- arch
    |   |-- <arch_name
    |       |-- <mcu_name>
    |           |-- <vendor_name>
    |               |-- SConscript
    |               `-- toolchain
    |                   |-- <compiler_name>
    |                       |-- SConsript
    |-- bsp
         |-- bsp.scons
         `-- <platform_name>
             |-- SConscript
```

#### SConstruct
The Sconstruct file is the main input file that SCons reads to control the build. In emb6, the SConstruct file is responsible for organizing environment variables which are then fed to main SConscript for building processes.

#### SConscript(s)
The SConscript files are used to share different types of environment variables.
- Main SConscript: handles compiling, creating different outputs, and cleaning process.
- Application variables: define application-specific symbols and set of directories where C files necessary for the application can be found. 
- Microprocessor variables: define name of toolchain-specific programming tools (i.e. Assembly Compiler, C Compiler, Linker), and generic compiling and linking options.
- Platform variables: provide descriptions of microprocessor and radio transceiver to use, and platform-specific symbols for compiling and linking process.

#### targets.scons
This file contains list of target-specific configurations which define following parameters:
- Unique configuration identifier
- Description of applications that the configuration uses
- Description of platform for which the configuration is built

#### bsp.scons
This file contains list of platform descriptions with following attributes:
- Unique platform identifier
- Platform configuration options such as MAC address, modulation scheme for the transceiver.

## Add support for a new platform (MCU combined with RF)
SCons simplifies configuration procedure of the building process. It holds true also when a new platform needs to be added to the emb6 building system. Following SCons files shall be updated in corresponding to their functionality mentioned earlier.
- Microprocessor-specific SConscript
- targets.scons
- bsp.scons

#### Example for running CoAP server demo application on SiLab EFM32 Gecko paired with transceiver Atmel AT86RF212B
Following steps shall be taken:

**Step 1**: Create a new platform under bsp folder
Supporting a new plat form shall start with creating a new folder under root/target/bsp. Name of the new folder shall specify MCU and RF of the platform, for example "efm32gecko_212b" in this case.
```
root
|-- target
    |-- bsp
         `-- efm32gecko_212b
```
**Step 2**: Create platform-specific SConscript under the newly create folder



**Step 3**: Extend bsp.scons script
A BSP configuration description should be added to the bsp.scons script. Like name of the platform folder, identifier of BSP shall also specify MCU and RF of the platform.
MAC Address attribute specifies last 2 bytes of MAC address assigned to the transceiver.
txrx, mode attributes specifies respectively desired transmit power, sensitivity values, and modulation scheme for the transceiver. 
```
bsp += [{
    'id'        : 'efm32gecko_212b',  'mac_addr' : '0xCAFE',
    'txrx'      : ['11','-100'],      'mode'     :  qpsk100
}]
```

**Step 4**: Extend targets.scons script
A target configuration description should be added to the targets.scons script. The identifier shall start with prefix cs_ and application configuration attribute apps_conf is set to coap_srv, indicating CoAP Server demo application is used. 
Parameter for function get_descr shall be identical to identifier of newly created BSP configuration. A sample configuration is as following:
```
trg += [{
    'id'        : 'cs_efm32gecko_212b',
    'apps_conf' : [ coap_srv ],
    'bsp'       : get_descr(bsp, 'efm32gecko_212b')
}]
```
