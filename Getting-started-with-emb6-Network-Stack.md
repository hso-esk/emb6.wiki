## SCons configuration system
To configure the software for specific application SCons is used [ß]. With the configuration file SconsTargets the general and initial setup is done. Here are the application, the board and the main parameters were set. The complete
setup procedure is summarized in the flow chart in figure 3.2: 
 
![stack_init](https://raw.github.com/hso-esk/_meta/master/stack_init.png)

##Main initialization
The initialization of mandatory parameters is done in the demo_main.c file and is ordered as follows:
First in the loc_initialconfig() optional customer settings are set using the mac_phy configuration
struct. Without this initialization the default values are used. An example implementation of the
initialization can be found in the demo_main.c file. The used application set up the proper stack
pointers to the network stack structure in the loc_demoAppsConf() function. After that the emb6 stack
can be initialized with the emb6_init(). This function initializes the full network stack and the radio interface. Finally the selected applications are initialized with the loc_demoAppsInit() function, see
Figure 3.2.
```cc
// set initial stack parameters
loc_initialConfig();
// set up stack configuration
if (!loc_demoAppsConf(&st_netstack ) ) {
    return 0;
}
// initialize layers
if ( emb6_init(&st_netstack)) {
    // initialize demo apps
    if (!loc_demoAppsInit()) {
        return 0;
    }
}
```