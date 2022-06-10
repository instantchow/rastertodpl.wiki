Welcome to the rastertodpl wiki!

## Issues

Setup: Datamax Allegro2 (Similar to E4202 series but older, only three buttons no LCD, dip switches in back, rs232 25 pin sub D)

![image](https://user-images.githubusercontent.com/31690/170798103-4de3f466-7206-483c-81dd-43302695c1a4.png)

Seem to have an issue with errors after sending bitmap image data to the printer. Reading the RS232 data out from the printer I get three 0x07's in quick succession. 0x07 is the ASCII "Bell" which means there was an error. The label does print, but only once. After this one print, no other labels can print until the unit is power cycled OR 0x01 0x23 is sent (<SOH>#) which is a software master reset. 

There must be something realted to the 3 bells causing the printer to stay in a state of inop.

![image](https://user-images.githubusercontent.com/31690/170798267-e6853116-b4a0-427b-9860-5b089c056353.png)

From DPL user programming manual 
[http://www.scaleservice.net/manuals/DataMax/CDPL.pdf](http://www.scaleservice.net/manuals/DataMax/CDPL.pdf)

### Items to check that may be casuing error on Allegro2

`line 350`
    `/* Setting ejection / tear off */`
    `printf("%c%ct1", STX, ESC);`


## Helpful Hex

`01 23`
Total Reset of printer, needs to be sent multiple times sometimes (most of the time)

`02 71`
"reprint last format" reprint the last label

