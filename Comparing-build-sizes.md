Since the emb6 Networking Stack was mainly developed for the usage with resource constrained em-
bedded devices, benchmarks especially regarding to memory consumption in FLASH and RAM are key
points of the stack implementation. As the emb6 Networking Stack can be configured in many ways and
all changes within a configuration affect the resulting memory usage, it is nearly impossible to provide a
common number here. However the following table 2.1 gives a basic overview of the memory consump-
tion caused by the different configuration based on a sample implementation for different targets with
gnu-gcc compiler and activated code optimization level.

|Stack configuration|stk3600   |xpro_212b |atany900  |atany900_rfd|
|-------------------|----------|----------|----------|------------|
|                   |Flash/RAM |Flash/RAM |Flash/RAM |Flash/RAM   |
|                   |45,7/3,4kB|46,9/3,4kB|46,6/2,8kB|21,4/1,0kB  |
|COAP               |          |          |          |            |