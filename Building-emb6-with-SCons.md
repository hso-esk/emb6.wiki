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