## New Network Stack Architecture
In order to support diverse protocols on different layers and ease configuration process a generic interface is employed among submodules of network stack of emb6. Architecture of the emb6 network stack as well as functionalities on different layers are shown in Fig. 1.

<img src="https://github.com/hso-esk/_meta/blob/master/stackInterface.png" height="600">
<br>_Fig. 1: emb6 New Network Stack interface_

The advantage of using generic interface can be demonstrated by sample configurations for 2 different platform, one using Atmel transceiver and the other using TI transceiver, in Fig. 1. The Atmel transceiver features Auto-Acknowledging, Retransmission as well as frame format for IEEE Std. 802.15.4, and therefore requires neither MAC nor PHY driver i.e. using MAC_NULL and PHY_NULL driver. Whereas, TI transceiver does not support such features, and hence requires a proper driver for MAC layer i.e. MAC_802154 and PHY_802154 drivers.
From the Logical Link Layer up, both platform shares similar set of drivers.

## Network Stack Layer Description
#### Logical Link Security (LLS)
This module is responsible for proving security services on specified incoming and outgoing frames. However current version of emb::6 does not support security on data link layer, and therefore a null driver of the logical link security shall be chosen at configuration.

#### Logical Link Control (LLC)
The LLC 802154 module is responsible for following tasks:
- Constructing outgoing MAC frames
- Parsing and verifying incoming MAC frames
- Handling frame sequence number

#### Medium Access Control (MAC)
The MAC 802154 module provides a reliable link between two peer MAC entities via following tasks:
- Handling auto-acknowledging if not available on radio transceivers
- Performing retransmission
- Employing Carrier Sense Multiple Access with Collision Avoidance (CSMA-CA) mechanism for channel access

The MAC 802154 Ultra-Low-Energy (ULE) also provides common services like MAC 802154, but in lower-power manner. This module in fact implements a protocol named SmartMAC which allows devices to stay in sleep longer and offers good trade-offs between energy consumption and network latency. Functional operation of the SmartMAC protocol is described in more detail in <a href="https://github.com/hso-esk/emb6/wiki/SmartMAC">here</a>.

#### Physical Layer (PHY)
The PHY is responsible for the following tasks:
- Constructing outgoing PHY frames
- Parsing and verifying (i.e. CRC) incoming PHY frames
- Proving clear channel assessment for CSMA-CA
- Channel frequency selection
- Activation and deactivation of the radio transceiver


## Generic network stack API
The following structure declares a generic interface for network submodule drivers, including Logicall Link Control (LLC), Medium Access Control (MAC), Physical Layer (PHY), and Radio Frequency (RF).
```cc
/**
 * @brief   Netstack submodule driver structure declaration
 */
struct netstk_module_api
{
    char     *name;                                                      /* name of the driver        */
    void    (*init  )(void *p_netstk, e_nsErr_t *p_err);                 /* initializes the driver    */
    void    (*on    )(e_nsErr_t *p_err);                                 /* turns the driver on       */
    void    (*off   )(e_nsErr_t *p_err);                                 /* turns the driver off      */
    void    (*send  )(uint8_t *p_data, uint16_t len, e_nsErr_t *p_err);  /* data transmission request */
    void    (*recv  )(uint8_t *p_data, uint16_t len, e_nsErr_t *p_err);  /* data reception indication */
    void    (*ioctrl)(e_nsIocCmd_t cmd, void *p_val, e_nsErr_t *p_err);  /* Input/Output Control      */
};
```
#### init()
This function initializes the driver

#### on()
This function turns the driver of a submodule and lower submodule on. By default, all submodules are set to state off after initializations and turned on just before the emb6 process is about to start i.e. `emb_process()` function is called.

#### off()
This function the driver off. 

#### send()
This function issues the driver to handle a transmission request, and therefore is only called by upper module.

#### recv()
This function issues the driver to process an incoming frame, and therefore is only called by lower module.

#### ioctrl()
This function is used to request other services from the driver i.e. changing operation frequency band. Each layer supports different set of IO Control commands.
When not supported by a layer, the command is passed to the next lower layer. This mechanism provides a transparent cross-layer function calls while keeping layer driver interface consistent for different protocols.
List of commands supported by different layers are shown as following:
```cc
/**
 * @brief   Netstack I/O Control command enumeration declaration
 */
typedef enum netstk_ioc_cmd
{
    /*
     * Common command codes
     */
    NETSTK_CMD_NONE = 0,            /*!< Reserved command code          */
    NETSTK_CMD_TX_CBFNCT_SET,       /*!< Set TX Callback function       */
    NETSTK_CMD_TX_CBARG_SET,        /*!< Set TX Callback argument       */
    NETSTK_CMD_RX_CBFNT_SET,        /*!< Set RX Callback function       */
    NETSTK_CMD_RX_BUF_READ,

    /*
     * DLLC command codes
     */
    NETSTK_CMD_DLLC_RSVD = 100U,

    /*
     * MAC command codes
     */
    NETSTK_CMD_MAC_RSVD = 200U,

    /*
     * PHY command codes
     */
    NETSTK_CMD_PHY_RSVD = 300U,
    NETSTK_CMD_PHY_LAST_PKT_TX,
    NETSTK_CMD_PHY_CRC_LEN_SET,

    /*
     * LPR command codes
     */
    NETSTK_CMD_LPR_RSVD = 400U,

    /*
     * RF command codes
     */
    NETSTK_CMD_RF_RSVD = 500U,      /*!< RF reserved command code       */
    NETSTK_CMD_RF_TXPOWER_SET,      /*!< Set TX Power                   */
    NETSTK_CMD_RF_TXPOWER_GET,      /*!< Get TX Power                   */
    NETSTK_CMD_RF_SENS_SET,         /*!< Set Sensitivity                */
    NETSTK_CMD_RF_SENS_GET,         /*!< Get Sensitivity                */
    NETSTK_CMD_RF_RSSI_GET,         /*!< Get RSSI                       */
    NETSTK_CMD_RF_CCA_GET,          /*!< Get CCA                        */
    NETSTK_CMD_RF_ANT_DIV_SET,      /*!< Set Antenna Div.               */
    NETSTK_CMD_RF_RF_SWITCH_SET,    /*!< */
    NETSTK_CMD_RF_IS_RX_BUSY,       /*!< Indicate if RF is in RX state  */
    NETSTK_CMD_RF_IS_TX_BUSY,       /*!< Indicate if RF is in TX state  */
    NETSTK_CMD_RF_SYNC_SET,         /*!< Set SYNC words                 */
    NETSTK_CMD_RF_SYNC_GET,         /*!< Get SYNC words                 */
    NETSTK_CMD_RF_PROMISC_SET,      /*!< Set promisc mode                */

    NETSTK_CMD_RF_802154G_EU_CHAN,  /*!< Channel center for IEEE802.15.4 in Europe  */
    NETSTK_CMD_RF_CHAN_NUM_SET,     /*!< Set operation channel number */
    NETSTK_CMD_RF_OP_MODE_SET,      /*!< Set operation mode */

    NETSTK_CMD_RF_WOR_EN,           /*!< Enable/Disable WOR mode */

}e_nsIocCmd_t;
```


#### Error handling
Every function of submodule API shares a common parameter with data type `e_nsErr_t`. This parameter is used to store error code in accordance to operation to request. The function caller is recommended to pass a valid variable as parameter and check returned error code after any function calls. Based on the error status the function caller shall perform proper actions. When a fatal error occurs a general error handling function is invoked, where developers can investigate problems via pointer to the last error code in function parameter.
```cc
/**
 * @brief   Error handling function
 */
void emb6_errorHandler(e_nsErr_t *p_err)
{
    /* turns LEDs on to indicate error */
    bsp_led(E_BSP_LED_0, E_BSP_LED_ON);

    /* endless loop */
    while (1) {
    }
}
```

Supported error codes are enumerated and grouped for different layers. Troubleshooting process is therefore easier and quicker.
```cc
/**
 * @brief   Netstack error code enumeration declaration
 */
typedef enum netstk_err
{
    /*
     * Common error codes
     */
    NETSTK_ERR_NONE = 0U,
    NETSTK_ERR_INIT,
    NETSTK_ERR_BUSY,
    NETSTK_ERR_BUF_OVERFLOW,
    NETSTK_ERR_INVALID_ARGUMENT,
    NETSTK_ERR_INVALID_FRAME,
    NETSTK_ERR_TX_TIMEOUT,
    NETSTK_ERR_TX_NOACK,
    NETSTK_ERR_CMD_UNSUPPORTED,
    NETSTK_ERR_CHANNEL_ACESS_FAILURE,
    NETSTK_ERR_CRC,
    NETSTK_ERR_BAD_FORMAT,
    NETSTK_ERR_FATAL,

    /*
     * LLC error codes
     */
    NETSTK_ERR_LLC_XXX                      = 100U,

    /*
     * MAC error codes
     */
    NETSTK_ERR_MAC_XXX                      = 200U,
    NETSTK_ERR_MAC_ULE_XXX                  = 250U,
    NETSTK_ERR_MAC_ULE_UNSUPPORTED_FRAME,
    NETSTK_ERR_MAC_ULE_LAST_STROBE,
    NETSTK_ERR_MAC_ULE_BROADCAST_NOACK,
    NETSTK_ERR_MAC_ULE_INVALID_ADDR,
    NETSTK_ERR_MAC_ULE_TX_COLLISION_SAME_DEST,
    NETSTK_ERR_MAC_ULE_TX_COLLISION_DIFF_DEST,
    NETSTK_ERR_MAC_ULE_INVALID_ACK,
    NETSTK_ERR_MAC_ULE_NO_STROBE,

    /*
     * PHY error codes
     */
    NETSTK_ERR_PHY_XXX                      = 300U,

    /*
     * RF error codes
     */
    NETSTK_ERR_RF_XXX                       = 400U,
    NETSTK_ERR_RF_SEND                      = 401U,

}e_nsErr_t;
```

