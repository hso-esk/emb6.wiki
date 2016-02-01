# Running a virtual emb::6
## Introduction
The virtualization in `emb::6` is a mechanism to compile and run the stack on a Linux machine, instead of an embedded device. The radio interface is virtualized to use [ Lightweight Communication and Marshalling (LCM)](https://lcm-proj.github.io/). This enables developers to experiment with emb::6 with out the need to have the necessary embedded hardware.

## Creating a topology
LCM provides a publish/subscribe message passing model. With two network nodes in place, LCM creates a communication channel that is similar with a bus topology. Any message sent on the channel is broadcasted on the bus and received by the other node. When creating a topology with multiple nodes or multiple channels the same logic is extended to result in multiple bus topologies along with broadcast on each topology.
<br>

To create a specific topology a configuration describing the nodes and the channel it subscribes to has to be created in the configuration file. The  virtual topology is created in the [lcmnetwork.conf](https://github.com/hso-esk/emb6/blob/develop/lcmnetwork.conf) configuration file. For two nodes, shown below, that are connected to each other the following configuration is necessary:

```
                    +-------------+
                    |   0x00AA    |
                    +------^------+
                           |
                           |
                    +------v------+
                    |   0x00BB    |
                    +-------------+
```
```
# Configuration
##############################
# Node Address	TRx Channel  #
##############################
0x00AA			0x00BB
0x00BB			0x00AA
```
As the configuration shows it is only required to have the node address and in parallel the address of the node(s) it is connected to. The left column represents a given node and the right column represents the nodes that it's connected to.
<br>

A second example is shown below and more example can be found in [lcmnetwork.conf](https://github.com/hso-esk/emb6/blob/develop/lcmnetwork.conf).


```
                       +-------------+
                       |   0x00AA    |
                       +------^------+
                              |
   +-------------+            |           +-------------+
   |   0x00CC    <------------o----------->   0x00DD    |
   +-------------+            |           +-------------+
                              |
                       +------v------+
                       |    0x00XX   |
                       +-------------+
```
```
# Configuration
########################################
# Node Address		     TRx Channel   #
########################################
0x00AA				0x00BB,0x00CC,0x00DD
0x00BB				0x00AA,0x00CC,0x00DD
0x00CC				0x00AA,0x00BB,0x00DD
0x00DD				0x00AA,0x00BB,0x00CC
```
## Running a demo with virtual radio interface
To compile a demo application for a target that uses the virtual radio interface, a target called 'native' in `emb::6`, there are few configurations in [targets.scons](https://github.com/hso-esk/emb6/blob/develop/targets.scons) as a starting point. There are two configurations that run the [CoAP server](https://github.com/hso-esk/emb6/wiki/Demo-Applications#coap-server) '`cs_luxsrv`' and [client](https://github.com/hso-esk/emb6/wiki/Demo-Applications#coap-client) '`cs_luxcli`' demos using the virtual radio interface. To build for such a target it is as simple as executing scons with the necessary [building parameters](https://github.com/hso-esk/emb6/wiki/Building-options).
<br>

Before going to the build step it is necessary to install LCM on the Linux machine. More description on how to do this can be found on the [LCM documentation](https://lcm-proj.github.io/build_instructions.html). After the installation is completed, to compile `emb::6` for a topology with two nodes as described above - node 0x00AA as CoAP server and node 0x00BB as CoAP client - it can be done with the commands shown below. The `--logger` option is used to enable debugging to demonstrate the messages exchanged on the radio interface. In addition, the `LOGGER_RADIO` macro in [emb6_conf.h](https://github.com/hso-esk/emb6/blob/develop/emb6/emb6_conf.h) has to be set to `TRUE` to enable debugging at the radio level.
<pre>
scons --target=cs_luxsrv --mac=0x00AA --logger=3
scons --target=cs_luxcli --mac=0x00BB --logger=3
</pre>

The last step is to run the executables as shown below.
<pre>
#./bin/cs_luxsrv_0x00AA.elf
#./bin/cs_luxcli_0x00BB.elf
</pre>
By running the demo applications the logging from the radio interface can be used for further analyzing the stack. 

![virtual_radio_log_c](https://github.com/hso-esk/_meta/blob/master/virtual_radio_log_client.png)
<br>*Virtual radio interface log - client*

![virtual_radio_log_s](https://github.com/hso-esk/_meta/blob/master/virtual_radio_log_server.png)
<br>*Virtual radio interface log - server*