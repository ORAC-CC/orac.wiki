# **GOES-16/17 ABI**

The ABI aboard GOES-16/17 has a wide range of channels, and the ones you want to use depends strongly on the circumstances and the type of retrieval you want.

As a general rule, the following channels make a good start:

**ICE Cloud retrievals**

Channels 2, 3, 6, 7, 8, 9, 10, 13, 14, 16

Ctrl%Ind%Channel_Proc_Flag = 0,1,1,0,0,1,1,1,1,1,0,0,1,1,0,1

**WAT Cloud retrievals**

Channels 2, 3, 5, 6, 7, 13, 14, 16

For your driver file: Ctrl%Ind%Channel_Proc_Flag = 0,1,1,0,1,1,1,0,0,0,0,0,1,1,0,1


# **Terra/Aqua MODIS**

For a good MODIS retrieval use channels 1, 2, 3, 4, 5, 6, 7, 20, 28, 31, 32, 33, 34 and 35

You can also use 27 29 36 but not so good on AQUA

We currently don't use channels 8-19. (8-16 are predominantly for ocean colour)

We only use 1 km but channels 1 and 2 are provided at 250, 500 and 1000 m and 3-7 are provided at 500 and 1000 m.

You can find the destripe tool here,  https://cimss.ssec.wisc.edu/imapp/destripe.shtml

