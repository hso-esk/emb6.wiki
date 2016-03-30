## 1. Ultra-low energy consumption in Wireless Sensor Network
It is quite obvious in wireless network that a receiver must be in receive mode while the sender is transmitting data so that the receiver is able to receive the packet. However staying in receive mode without getting any data causes unsufficient idle listening in receivers. As a result, such devices wastes significant amount of energy on idle listening periods.

A common method used to minimize the energy consumption in Wireless Sensor Networks (WSNs) is duty cycling during idle mode. In this scheme the transceiver is periodically switched between active and sleeping phases. Whereas the duty cycling reduces energy consumption in receivers, both the sender and receiver nodes must be synchronized during transmission phase. This is referred to side effect of using duty cycling power saving scheme.

## 2. SmartMAC protocol
The SmartMAC is an asynchronous communication protocol, which is derived  from  a modern Low Power Listening scheme <a href="https://www.cs.colorado.edu/~rhan/Papers/xmac_sensys06.pdf">X-MAC</a> [1]. Like X-MAC, the SmartMAC also performs multiple transmissions of short preamble packets (also called strobes) so as to remotely wake the receiver node of interest up. When the intended recipient receives the preamble packet, it shall reply with a SmartMAC-specific acknowledgement, indicating its readiness for exchanging data. Upon successful reception of the acknowledgment, the sender shall start transmitting actual data packets. Fig. 1 shows functional operation of the SmartMAC protocol.

<img src="https://github.com/hso-esk/_meta/blob/master/SmartMAC_functionalDiagram.png" height="450">
<br>_Fig. 1: Operation of SmartMAC protocol_ [1]

Nevertheless, SmartMAC was designed to tackle a fundermental drawback in X-MAC. That is the long and continuous idle listening periods [1]. The SmartMAC addressed the problem by introducing usage of hardware-accelerated <a href="https://github.com/hso-esk/emb6/wiki/Wake-On-Radio">Wake-On-Radio</a> (WOR) as well as an extension to IEEE802.15.4(g) in frame format, see Fig. 2.

<img src="https://github.com/hso-esk/_meta/blob/master/SmartMAC_FrameFormats.png" height="300">
<br>_Fig. 2: SmartMAC frame formats_

### 3.1. Passive channel scan and reception
A passive channel scan allows a SmartMAC-powered node to detect any devices transmitting wake-up strobe within its communication range. During the channel scan, the node shall configure its transceiver to operate in sniff mode, with WOR enabled and listen to the medium. It shall immediately return to sleep if the channel scanning timeout is expired and a valid strobe is not received. Otherwise, it shall reply with a strobe ACK, indicating that it is now awake and ready to receive incoming data packets. If a valid data packet has not arrived within a certain amount of time, the node shall immediately return to sleep. 

### 3.2. Transmission
A device that is desired to transmit data packet shall first perform the SmartMAC version of the CSMA-CA algorithm. If a free channel is detected, the sender shall start sending a series of wake-up strobes as shown in Fig. 1.

Sequence number field in the strobe frames is set to a predefined maximum value for the first strobe and then decreased by one upon successful transmission of strobe. In case of unicasting transmission request, a time gap inserted between successive strobe frames allows the sender to receive a corresponding strobe ACK from the intended recipient. 

If a valid strobe ACK is not arrived within this time gap, the sender shall transmit the next strobe frame. 

If a valid strobe ACK is not received upon successful transmission of the last strobe (i.e. one with sequence number of zero), the node shall terminate the wake-up process and signal the upper layer of a failed transmission due to unavailable receiver. 

Upon reception of the valid strobe ACK, the sender shall transmit the actual unicast data frame. If ACK required field in the actual data frame to send is set to 1, the sender shall wait for the corresponding ACK. Otherwise, it shall conclude that the transmission process has successfully finished and return to sleep. 

In case of broadcasting, the sender shall ignore any frames received within successive strobes. Upon successful transmission of the last strobe, it shall transmit the actual broadcast frame. 

### 3.3. Loosely-synchronous mode
In normal operation mode, a sender using SmartMAC is required to transmit strobes as soon as it detects the medium is free. This might lead to wasted energy in sender as connection has been established. The SmartMAC addresses this problem by introducing another working mode named Loosely-Synchronous Mode. 
The concept of the latter mode is quite simple. Each time a successful waking up process is done (i.e. the sender receives the valid strobe ACK frame in time), SmartMAC records information of the receiver. Upon such records, SmartMAC is then able to predict when a tracked receiver might wake up and then transmit just a few strobes in advance. As a result, the sender is able to save much energy per strobe transmisison.

## 3. SmartMAC timing parameters
### 3.1. Strobe ACK wait duration
This is a period of time inserted between successive strobes, see Fig. 3. The strobe ACK wait duration should be long enough for the intended receiver to process the strobe and reply with a valid strobe ACK. Depending on version of IEEE Std 802.15.4 being used, data rate, and preamble length, one can easily compute length of the strobe ACK and then derive the minimum strobe ACK wait duration. The parameter is declared in file emb6_conf.h under root/emb6 directory.
```cc
#define MAC_ULE_PORT_STROBE_TX_GAP_TIME_IN_MS           (uint32_t)(  10u )
```

<img src="https://github.com/hso-esk/_meta/blob/master/SmartMAC_timingDiagram.png" height="300">
<br>_Fig. 3: Timing diagram of SmartMAC protocol_ [1]


### 3.2. Channel scan duration
The scan duration shall be long enough so that the preamble transmission always overlap at least one sniff period of the channel scan, as illustrated in Fig. 3. Therefore the minimum applicable value for the scan duration must meet following requirement:
```
t_scan >= t_gap + t_sniff + t_tx_strobe_payload + t_tx_sync 
```
where _t_scan_ is the channel scan duration; _t_gap_ is time gap between successive strobes or strobe ACK wait duration; _t_tx_strobe_data_ is the time needed to transmit strobe payload; and _t_tx_sync_ is the transmission time of strobe SYNC fields. Like for the strobe ACK wait duration, the minimum value for a channel scan period can be easily computed, given version of IEEE Std 802.15.4, preamble length, and data rate.
The parameter is declared as following in file emb6_conf.h under root/emb6 directory.
```cc
#define MAC_ULE_PORT_SCAN_DURATION_IN_MS                (uint32_t)(  25u )
```

### 3.3. Power-on period
The power-on period specifies the time duration beween 2 successive wake-up interval, as shown in Fig. 2. The longer the sleeping period of a node is, the less energy it spends in idle listening. Nevertheless, the transmitter is required to transmit the strobes longer.
The parameter is declared as following in file emb6_conf.h under root/emb6 directory.
```cc
#define MAC_ULE_CFG_POWERUP_INTERVAL_IN_MS              (uint32_t)( 500u )
```

### 3.3. Strobes transmision duration
The strobe transmission duration is the maximum time allowed for the sender to transmit the strobes. In order to increase reliability of SmartMAC protocol, the maxium transmission duration is set to 2 time the sleeping period.
```cc
#define MAC_ULE_CFG_STROBE_TX_INTERVAL_IN_MS           (MAC_ULE_CFG_POWERUP_INTERVAL_IN_MS * 2)
```

## 4. SmartMAC configuration
### 4.1. Selection of SmartMAC driver

Implementation of SmartMAC is done via a number of C files as following:
```
root
|-- emb6
    |-- inc
    |   |-- dll
    |       |-- mac
    |           |-- mac_ule.h
    |           |-- smartmac_framer.h
    |
    |-- src
        |-- dll
            |-- mac
                |-- mac_802154_ule.c
                |-- smartmac_framer.c
```
In order to use the SmartMAC in a demo application, one shall configure the emb6 stack to use SmartMAC driver _MACDrv802154ULE_ for MAC layer. This is done in the C file board_conf.c in following directory root/target/bsp/<platform_name>, for example:
```cc
/**
 * @brief   Configure Board Support Package module
 *
 * @param   ps_ns   Point to network stack structure
 * @return  1 if success; otherwise 0
 */
uint8_t board_conf(s_ns_t *p_netstk)
{
    uint8_t c_ret = 1;

    if (p_netstk != NULL) {
        p_netstk->dllc  = &DLLCDrv802154;
        p_netstk->mac   = &MACDrv802154ULE;
        p_netstk->phy   = &PHYDrv802154;
        p_netstk->rf    = &RFDrvCC112x;
    }
    else {
        LOG_ERR("Network stack pointer is NULL");
        c_ret = 0;
    }

    return c_ret;
}
```

### 4.2. Configure SmartMAC driver parameters

Performance of SmartMAC protocol can be altered via a number of parameters which are declared in emb6_conf.h and prefixed with MAC_ULE_CFG_. However, current implementation of SmartMAC allow configurations in power-on period and loosely-synchronous mode.
```cc
#define MAC_ULE_CFG_LOOSE_SYNC_EN                      (TRUE)
#define MAC_ULE_CFG_POWERUP_INTERVAL_IN_MS             (uint32_t)(  500u )
#define MAC_ULE_CFG_STROBE_TX_INTERVAL_IN_MS           (MAC_ULE_CFG_POWERUP_INTERVAL_IN_MS * 2)

#if (MAC_ULE_CFG_LOOSE_SYNC_EN == TRUE)
#define MAC_ULE_CFG_PWRON_TBL_SIZE                     (uint8_t )(   3u  )
#define MAC_ULE_CFG_QTY_STROBE_SENT_IN_ADVANCE         (uint8_t )(   3u  )      /*!< variable   */
#endif
```


## 5. References
[1] Michael Buettner, Gary V. Yee, Eric Anderson, Richard Han Department of Computer Science University of Colorado, Boulder, "X-MAC: A Short Preamble MAC Protocol for Duty-Cycled Wireless Sensor Networks", SenSys’06, November 1-3, 2006, Boulder, Colorado, USA.

[2] Texas Instruments, Application Report SWRA428A: "CC112x/CC120x RX Sniff Mode", October 2013