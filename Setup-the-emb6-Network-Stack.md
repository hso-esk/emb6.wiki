#Setup the emb6 Network Stack
##Introduction
This chapter describes the steps to setup the emb6 - embedded IPv6 network stack. The parameters
are listed and the initialization and configuration steps are shown.
##Repository
The structure of the emb6 repository is shown in Figure 3.1.
![6lowpan_stack](https://raw.github.com/hso-esk/_meta/master/6lowpan_stack.png)
_Figure 3.1: emb6 repository structure_

##File and Folder structure
```
.
|-- SConsTargets
|-- SConscript
|-- SConstruct
|-- bin
|-- build
|-- demo
|   |-- aptb
|   |   |-- client
|   |   `-- server
|   |-- coap
|   |   |-- client
|   |   `-- server
|   |-- demo_main.c
|   |-- extif
|   |-- sniffer
|   |-- udp_alive
|   `-- x86
|       |-- client
|       `-- server
|-- doc
|   |-- doxygen
|   `-- pdf
|-- emb6
|   |-- SConscript
|   |-- emb6.c
|   |-- emb6.h
|   |-- emb6_conf.h
|   |-- inc
|   |   |-- apl
|   |   |-- mac
|   |   |-- net
|   |   `-- tport
|   `-- src
|       |-- apl
|       |-- mac
|       |-- net
|       `-- tport
|-- target
|   |-- arch
|   |   |-- arm
|   |   |-- avr
|   |   `-- x86
|   |-- bsp
|   |   |-- atany900
|   |   |-- atany900_basic
|   |   |-- atany900_pro3
|   |   |-- atany900_pro5
|   |   |-- bsp.c
|   |   |-- efm32stk3600
|   |   |-- samd20xpro_rf212
|   |   |-- samd20xpro_rf212b
|   |   `-- x86
|   |-- if
|   |   |-- at86rf212
|   |   |-- at86rf212b
|   |   |-- at86rf230
|   |   `-- native
|   |-- mcu
|   |   |-- atmega1281
|   |   |-- efm32lg990f256
|   |   |-- linux
|   |   |-- samd20
|   |   `-- samd21
|   `-- target.h
|-- tools
`-- utils
```
Listing 3.1: File and Folder structure

##emb6 stack setup parameters
###Architecture
The stack is controlled and configured by two central files.
* emb6_conf.h: contains all compile time parameters.
* emb6.h: contains the definitions and declarations of structures with function pointers to access the
specific layer functions.  
The emb6 network stack makes use of a global structure called netstack which is defined and declared in
the emb6.h. (cf. chapter 2.5). The netstack-structure contains a pointer to each layer structure which
contains likewise function pointers to each accessible function of the layer. Over this the layer specific
functions for initializing and packet processing can be used. The layer specific structures are also defined
and declared in the emb6.h, initialization is done in the specific source file of the layer.

###Compile time parameter
The emb6_conf.h contains the compile time parameters. These parameters cover constants and prepro-
cessor instructions. With them, it is possible to configure the stack for individual device specific use
cases. Table 3.1 shows the most important parameters.

|Section          |Parameter         |Default Value  |Description    |
|-----------------|------------------|---------------|---------------|
|Application Layer|EMB_USE_DAGROOT   |FALSE          |If TRUE node act as DAG root|
|                 |NETWORK_PREFIX _DODAG|0xaaaa, 0x0000, 0x0000, 0x0000|IPv6 network prefix for dag root|
|Transport Layer  |UIP_CONF_UDP      |FALSE          |Define using UDP|
|                 |UIP_CONF_UDP_CONNS|4              |number of concurrent UDP connections|
|                 |UIP_CONF_TCP      |FALSE          |Define using TCP, do not change|
|Network Layer    |UIP_CONF_IPV6     |TRUE           |Define IPv6 as based protocol|
|                 |UIP_CONF_ICMP6    |TRUE           |Define using of ICMP6|
|                 |UIP_CONF_ROUTER   |TRUE           |Define router functionality|
|                 |NBR_TABLE_CONF _MAX_NEIGHBORS|10  |Number of entries in the neighbour table|
|                 |UIP_CONF_MAX _ROUTES|10           |Number of entries in the routing table|
|                 |UIP_CONF_DS6 _ADDR_NBU|3          |Unicast address list|
|                 |UIP_CONF_DS6 _LL_NUD|TRUE         |Should we use link layer acks in NUD|
|                 |SICSLOWPAN_CONF _ACK_ALL|TRUE     |Force acknowledge from sender|
|                 |SICSLOWPAN_CONF _FRAG|TRUE        |Support of 6lowpan fragmentation|
|                 |SICSLOWPAN_CONF _MAXAGE|3         |Most browsers reissue GETs after 3 seconds which stops frag reassembly, longer MAXAGE does no good|
|                 |SICSLOWPAN_CONF _COMPRESSION|SICSLOWPAN _COMPRESSION _HC06|6LoWPAN Header compression|
|                 |UIP_CONF_BUFFER _SIZE|240         |Default uip_aligned_buf and sicslowpan_aligned_buf|
|Neighbor Discovery Config|UIP_ND6_SEND_RA|FALSE     |enable/disable Router Advertisement sending, not needed when using RPL|
|                 |UIP_ND6_SEND_NA   |FALSE          |enable/disable Neighbor Advertisement sending, not needed when using RPL|
|RPL Section      |RPL_LEAF_ONLY     |FALSE          |This value decides if this node must stay as a leaf or not, leaf => RFD (reduced function device)|
|                 |UIP_CONF_IPV6_RPL |TRUE           |Enable/Disable RPL|
|                 |RPL_CONF_STATS    |FALSE          |Enable/Disable RPL statistics|
|                 |RPL_CONF_DAO _LATENCY|bsp_get (E_BSP_GET_TRES)|Set board depended latency|
|                 |RPL_CONF_DAG_MC   |RPL_DAG_MC_ETX |Routing metric|
_Table 3.1: Overview Compile Time Parameter_

###Reduced Function Device (RFD)
There are several parameters to set up a reduced function device, for the example in chapter 2.2 the
parameters shown in table 3.2 are set.

|Section          |Parameter         |Default Value  |Description    |
|-----------------|------------------|---------------|---------------|
|Transport Layer  |UIP_CONF_UDP_CONNS|2              |Number of concurrent UDP connections    |
|Network Layer    |NBR_TABLE_CONF_MAX _NEIGHBORS|5   |number of entries in the neighbour table|
|                 |UIP_CONF_MAX _ROUTES|5            |Number of entries in the routing table  |
|                 |UIP_CONF_BUFFER _SIZE|130         |Default uip_aligned_buf and sicslowpan_aligned_buf|
|Neighbor Discovery Configuration|UIP_ND6_SEND_RA|FALSE|Enable/disable router advertisement sending, not needed when using RPL|
|                 |UIP_ND6_SEND_NA   |FALSE          |Enable/disable Neighbor Advertisement sending, not needed when using RPL|
|RPL section      |RPL_LEAF_ONLY     |TRUE           |This value decides if this node must stay as a leaf or not, leaf => RFD (reduced function device)|
_Table 3.2: Overview RFD Parameter_

###Run time parameter
**RPL Parameters**  
The dynamic RPL parameters are relevant only if the node acts as a DAG-root. If the node acts as a
normal router or leaf the RPL parameters are taken from the broadcast DIO messages.
The rpl_config structure is initialized in the emb6.c with the default values, shown in table 3.3.

|Structure      |Element           |Default Value    |Description    |
|---------------|------------------|-----------------|---------------|
|s_rpl_conf_t rpl_config|DIO_interval_min|8          |The RPL-DIO interval (n) represents 2n ms|
|               |DIO_interval _doublings|12          |Maximum amount of timer doublings|
|               |default _instance |0x1e             |This value decides which DAG instance we should participate in by default|
|               |init_link _metric |2                |Initial metric attributed to a link when the ETX is unknown|
|               |default_route _lifetime_unit|0xffff |Default route lifetime unit. This is the granularity of time used in RPL lifetime values, in seconds|
|               |default_route _lifetime|0xff        |Default route lifetime as a multiple of the lifetime unit|
_Table 3.3: Overview RPL dynamic configuration_

**The MAC and PHY parameters**  
Within this structure, initialized in the emb6.c, the initial RF-Transceiver settings are configured. By
default the receive sensitivity and transmit power is set to maximum. The MAC address and PAN-ID are
set to fixed values. These parameters can be changed during the initialization process. It is also possible
to change these parameters during runtime but after this the RF-interface has to be reinitialized.
All the MAC and PHY parameters are shown in Tab. 3.4.

|Structure      |Element           |Default Value    |Description    |
|---------------|------------------|-----------------|---------------|
|s_mac_phy _conf_t mac_phy_config|mac_address|0x00, 0x50, 0xc2, 0xff, 0xfe, 0xa8, 0xdd, 0xdd|64bit MAC address, used also as IPv6 address|
|               |pan_id            |0xabcd           |PAN-ID                         |
|               |init_power        |11               |Initial transmit power in dBm  |
|               |init_sensitivity  |-100             |Initial receive sensitivity dBm|
|               |modulation        |MODULATION _QPSK100|RF modulation type, possible values: MODULATION_QPSK100, MODULATION_BPSK20|
_Table 3.4: Overview MAC and PHY dynamic configuration_

###Board configuration
"Board" represents always a complete embedded device with connected and used periphery. Transceiver
and other target board specific configurations and parameters can be found in the board_conf.h. This
file contains e.g. the pinning of LEDs and RF-Transceiver.