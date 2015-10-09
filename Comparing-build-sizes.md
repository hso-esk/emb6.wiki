Since the emb6 Networking Stack was mainly developed for the usage with resource constrained embedded devices, benchmarks especially regarding to memory consumption in FLASH and RAM are key
points of the stack implementation. As the emb6 Networking Stack can be configured in many ways and
all changes within a configuration affect the resulting memory usage, it is nearly impossible to provide a
common number here. However the following table 2.1 gives a basic overview of the memory consump-
tion caused by the different configuration based on a sample implementation for different targets with
gnu-gcc compiler and activated code optimization level.

|Stack configuration|stk3600    |xpro_212b  |atany900   |atany900_rfd|
|-------------------|-----------|-----------|-----------|------------|
|                   |`Flash/RAM`|`Flash/RAM`|`Flash/RAM`|`Flash/RAM` |
|Complete Size      |45,7/3,4kB |46,9/3,4kB |46,6/2,8kB |21,4/1,0kB  |
|-------------------|-----------|-----------|-----------|------------|
|COAP               |11,6/1,3kB |11,9/1,3kB |12,5/1,1kB |            |
|RPL                |13,2/0,3kB |14,4/0,3kB |11,4/0,2kB |10,1/0,1kB  |
|IPV6               |16,4/1,5kB |15,5/1,5kB |14,7/1,2kB |10,5/0,7kB  |
|SICSLOWPAN         | 4,5/0,3kB | 5,1/0,3kB | 0,8/0,3kB | 0,8/0,2kB  |