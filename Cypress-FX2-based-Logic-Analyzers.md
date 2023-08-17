# Introduction

Development boards based on the Cypress (now Infineon) FX2 chipset (the CY7C68013A) are widely available for ~£10-£20. These boards can be used as cheap 8-bit/16 bit USB logic analyzers.

One use of such a logic analyer is in debugging 8-bit microprocessor based computer systems. The logic analyzer is setup to capture the microprocessor data bus, and optionally a small number of control signals. Open source software (the 6502/6809/Z80 Decoder) can then be used to post-process the binary data into a human readable form, showing the instruction executed. 

```
???? :          : RESET !!       : A=?? X=?? Y=?? SP=?? N=? V=? D=? I=1 Z=? C=?
Rd:   D9CD = A9
Rd:   D9CE = 40
D9CD : A9 40    : LDA #40        : A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
Rd:   D9CF = 8D
Rd:   D9D0 = 00
Rd:   D9D1 = 0D
Wr:   0D00 = 40
D9CF : 8D 00 0D : STA 0D00       : A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
Rd:   D9D2 = 78
D9D2 : 78       : SEI            : A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
Rd:   D9D3 = D8
D9D3 : D8       : CLD            : A=40 X=?? Y=?? SP=?? N=0 V=? D=0 I=1 Z=0 C=?
Rd:   D9D4 = A2
Rd:   D9D5 = FF
D9D4 : A2 FF    : LDX #FF        : A=40 X=FF Y=?? SP=?? N=1 V=? D=0 I=1 Z=0 C=?
Rd:   D9D6 = 9A
D9D6 : 9A       : TXS            : A=40 X=FF Y=?? SP=FF N=1 V=? D=0 I=1 Z=0 C=?
Rd:   D9D7 = AD
Rd:   D9D8 = 4E
Rd:   D9D9 = FE
Rd:   FE4E = 80
D9D7 : AD 4E FE : LDA FE4E       : A=80 X=FF Y=?? SP=FF N=1 V=? D=0 I=1 Z=0 C=?
Rd:   D9DA = 0A
D9DA : 0A       : ASL A          : A=00 X=FF Y=?? SP=FF N=0 V=? D=0 I=1 Z=1 C=1
Rd:   D9DB = 48
Wr:   01FF = 00
D9DB : 48       : PHA            : A=00 X=FF Y=?? SP=FE N=0 V=? D=0 I=1 Z=1 C=1
Rd:   D9DC = F0
Rd:   D9DD = 09
D9DC : F0 09    : BEQ D9E7       : A=00 X=FF Y=?? SP=FE N=0 V=? D=0 I=1 Z=1 C=1
```

## Capturing Traces

There are two ways to capture such a trace:
* using the open source Sigrok software (specifically the sigrok-cli tool)
* using the open source f2xpipe software

When capturing with Sigrok, the FX2 analyzer always samples data using it's own internal clock. So data bus samples are asynchronous to the microprocessor data bus. Consequently, it's necessary to sample at a much higher frequency than the microprocessor clock. For example, with a 2MHz 6502 it's typically necessary to sample at 12MHz to get an error-free trace.

When capturing with fx2pipe there is more flexibility in how the FX2 analyzer is configured. It's possible to configure the FX2 analyzer to capture data using an external clock. Capturing on either the positive or negative edge is possible.

More specifically, there are two modes that allow the use of an external clock. 

## Slave FIFO asynchronous write

The external clock is connected to the RDY1 input of the FX2 (please note, on the Geeetech board the RDY0 and RDY1 labels are swapped).

The following command line is used:
```
fx2pipe -a > data.bin
```
With the (modified) version of fx2pipe in this repository, this will capture on the falling edge of the clock. To capture on the rising edge, you need to add --ifclk=i to invert the sense of the clock.

To use this mode, the PA4 input of the FX2 analyzer must be connected to GND, and the external clock must be less than about 7MHz.

## Slave FIFO synchronous write

The external clock is connected to the IFCLK input of the FX2.

The following command line is used:
```
fx2pipe -s -ifclk=x > data.bin
```
With the (modified) version of fx2pipe in this repository, this will capture on the falling edge of the clock. To capture on the rising edge, you need to use --ifclk=xi to invert the sense of the clock.

To use this mode, the PA4 input of the FX2 analyzer must be connected to GND, and the external clock must be between 5Mhz and 48MHz.

Note. in practice the maxiumum clock speed is limited by the USB-2 transfer rate, and the data width. In 16-bit mode the limit appears to be 20MHz. In 8-bit mode the limit is 40MHz. This value is also likely to depend on the speed of the host.









 In addition to sampling using an internal clock, there are two modes available


This page described two such

# References

* [6502 Decoder](https://github.com/hoglet67/6502Decoder)
* [6809 Decoder](https://github.com/hoglet67/6809Decoder)
* [Z80 Decoder](https://github.com/hoglet67/Z80Decoder)
* [CY7C68013A datasheet](https://www.infineon.com/dgdl/Infineon-CY7C68013A_CY7C68014A_CY7C68015A_CY7C68016A_EZ-USB_FX2LP_USB_Microcontroller_High-Speed_USB_Peripheral_Controller-DataSheet-v31_00-EN.pdf?fileId=8ac78c8c7d0d8da4017d0ec9f7974252)
* [Geeetech Wiki](https://www.geeetech.com/wiki/index.php/CY7C68013)

# LCSoft Version

[[ images/fx2/lcsoft.png ]]

# Geeetech Version


[[ images/fx2/geeetech.jpf ]]
