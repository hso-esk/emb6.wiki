## Overview
Adaptation of emb6 to its working environment is done via a number of ports. A simple one of which is to interface with applications. More complicated might be ports to platforms, including MCU and radio transceiver, which require additional testing, validation and optimization. Therefore, it is **recommended** for developers to begin with having a good insights into structure of emb6 building system, which is automated based on SCons and described in detail <a href="https://github.com/hso-esk/emb6/wiki/Building-emb6-with-SCons">here</a>. 

The following sections describe requirements and give tips for developers.

## Ports to applications
Implementers shall first check some example ports that are included in the emb6 repository in the following directory root/demo.
- Create new applications under root/demo directory
- Implementation of the applications shall provide following API functions:
```cc
/**
 * @brief   Initialize demo application
 *
 * @retval  0 when successful, otherwise -1 
 */
int8_t demo_<app_name>_init (void);

/**
 * @brief  Configure demo application
 *
 * @param[in]  p_netstack  Pointer to a variable holidng netstack structure 
 * @retval  0 when successful, otherwise -1 
 */
int8_t demo_<app_name>_config (s_ns_t *p_netstack);
```
- Add the application to the common main implementation under root/demo where its API functions are placed as following:

```cc
/**
 * @brief  Local demo appliction configuration function
 *
 * @param[in]  p_netstack  Point to a variable holidng netstack structure 
 * @param[out] p_err       Point to variable holding return error code
 * @retval  none
 */
static void loc_demoAppsConf (s_ns_t *p_netstack, e_nsErr_t *p_err)
{
  /* set return error code to default */
  *p_err = NETSTK_ERR_NONE;

  /* configure demo application */
  if (demo_<app_name>_config (p_netstack) != 0) {
    *p_err = NETSTK_ERR_FATAL;
  }
}

/**
 * @brief  Local demo appliction initialization function
 *
 * @retval     0 when successful, otherwise 1
 */
static uint8_t loc_demoAppsInit (void)
{
  if(demo_<app_name>_init() == 0) {
    return 0;
  }

  return 1;
}
```
- Create SConsript in accordance with the application. The SConscript shall specify 



- Define a new variable indicating the application in targets.scons using this format `<app_name> = ('path', 'to', 'the', 'application')`. For example following code defines a variable named coap_srv, which indicates CoAP server demo application, and its value specifies where implementation of the demo application and its SConscript file can be found i.e. root/demo/coap/server.
```
coap_srv = ('coap', 'server')
```
- When the application is desired to use, one shall create a new target description whose assign application configuration attribute is set to the variable indicating the application. For instance, target description below indicates that the demo application named <app_name> is desired to run on platform using MCU efm32lg990f256 with radio transceiver TI cc112x.
```
trg += [{
    'id'        : '<app_name>_efm32lg990f256_cc112x',
    'apps_conf' : [ <app_name> ],
    'bsp'       : get_descr(bsp, 'efm32lg990f256_cc112x')
}]
```


## Ports to targets