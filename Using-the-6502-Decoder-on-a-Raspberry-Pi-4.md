## Introduction

This guide covers installing and running the 6502Decoder and capture software on a Raspberry Pi 4.

We have not tested other Pi Models, but it's very likely only the Raspberry Pi 4 will have suffient horse power to stream continuously from USB-2 to SD card without dropping packets.

This guide specifically covers capturing using based on the Cyress FX2 (CY7C68013A) device. The developer board for this chipset is widely available for abour £10. The most common type seen is called the LCSoft CY7C68013A Mini Board:
https://sigrok.org/wiki/Lcsoft_Mini_Board

Although the FX2 device is supported in sigrok, the ability to capture using an external clock is not. This requires the use of a seperate program, called fx2pipe, which uses libusb to talk to the FX2 hardware directlry. The sources for fx2pipe are included in the 6502Decoder repository, and this guide covers building this program for the Raspberry pi.

The original source of the fx2pipe software is:
* http://www.triplespark.net/elec/periph/USB-FX2/software/fx2pipe.html

The fx2pipe capture software allows this board to make 16-bit captures using an external clock of upto 12MHz. Using an external clock is critical for two reasons:
- it ensures the bus sample is taken at exactly the right point in the bus cycle
- it minimises the amount of data captured, to just one sample per bus cycle

## Configuring the FX2 board

The FX2 developer boards typically have a jumper that configures the USB PID/VID of the board:
* with the jumper off, the board will use: 04b4:8613 (Cypress FX2)
* with the jumper on, the board will use the VID/PID programmed into the EEPROM, which can vary:
   *  1D50:608D (Sigrok 16-bit capable FX2)
   *  0925:3881 (Salea Logic 8-bit capabile FX2)

It's recommended you leave the jumper off.

Initially leave the FX2 board unplugged from the Pi.

## Installing Raspberry Pi OS Lite

This guide assumes you are starting with a blank SD Card.

Install the latest version of Raspberry Pi OS Lite (32-bit) from here:
* https://www.raspberrypi.com/software/operating-systems/

During first boot you will be prompted to create a new user (the default pi user no longer exists). You might also for convenience want to enable remote SSH access.

Login to the console as the user you have created.

Run the following commands:
```
echo "blacklist usbtest" | sudo tee /etc/modprobe.d/blacklist-usbtest
```
The last command prevents the Kernel's usbtest model from loading when the fx2 device is plugged in.

** Building the 6502 Decoder and fx2pipe

Start by installing the dependencies:
```
sudo apt-get update
sudo apt-get install git sdcc libusb-dev
```

Then clone the 6502Decoder repository:
```
git clone https://github.com/hoglet67/6502Decoder.git
cd 6502Decoder
```

To build the fx2pipe program:
```
cd 6502Decoder/fx2pipe
./build.sh
sudo cp fx2pipe/fx2pipe /usr/local/bin
cd -
```

To build the decode6502 program:
```
cd 6502Decoder
./build.sh
sudo cp decode6502 /usr/local/bin
cd -
```

## Connecting the FX2 device to the 6502

There are various ways this can be done:
* Using a 40-pin DIP clip (e.g. 3M) and DuPont cables (any machine)
* Using KenLowe's 40-pin DIP breakout board (any machine)
* Using DuPont cables on the Acorn Tube port (Model B only)
* Using Myelin's FX2 Cartridge (Master, Electron or Model B)

It's not recommened to do this using individual grabbers, as they will invariably fall off.

This guide assumes you have a 40-pin DIP clip.

Connect up the FX2 device to the 40-pin DIP clip:
```
* 6502 pin  1 (GND)  => GND
* 6502 pin 33 (D0)   => PB0
* 6502 pin 32 (D1)   => PB1
* 6502 pin 31 (D2)   => PB2
* 6502 pin 30 (D3)   => PB3
* 6502 pin 29 (D4)   => PB4
* 6502 pin 28 (D5)   => PB5
* 6502 pin 27 (D6)   => PB6
* 6502 pin 26 (D7)   => PB7
* 6502 pin 34 (Rnw)  => PD0
* 6502 pin  7 (Sync) => PD1
* 6502 pin  2 (Rdy)  => PD2
* 6502 pin 40 (nRST) => PD6
* 6502 pin 37 (Phi0) => RDY1 (sometime labelled SLWR)
```

You calso need to make one connection on the FX2 board itself to enable the external clock mode:
* GND -> PA4

## Capturing data

Start with the target machine powered off and the FX2 board unplugged from the Pi.

Connect the 40-pin DIP clip (plus attached FX2 board) to the target machine.

Plug the FX2 board in to one of the USB-2 ports on the Pi.

Make sure the power switch on the FX board is depressed.

Run the following command:
```
fx2pipe -a -n=4M > capture1.bin
```
You should see fx2pipe start, but then hang waiting for the external clock to start.

Finally, switch on the target machine.

You should see fx2pipe continue, run for 2 seconds, then exit.

To test the capture file, try processing it through the 6502 Decoder:
```
6502decode --machine=beeb --clk= -ahiys capture1.bin > capture1.log
```
(the --machine option picks appropriate defaults for the specified machine) 

If everything has worked, capture1.log should contain 6502 instructions:
```
???? :          : RESET !!      A=?? X=?? Y=?? SP=?? N=? V=? D=? I=1 Z=? C=?
D9CD : A9 40    : LDA #40       A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
D9CF : 8D 00 0D : STA 0D00      A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
D9D2 : 78       : SEI           A=40 X=?? Y=?? SP=?? N=0 V=? D=? I=1 Z=0 C=?
D9D3 : D8       : CLD           A=40 X=?? Y=?? SP=?? N=0 V=? D=0 I=1 Z=0 C=?
D9D4 : A2 FF    : LDX #FF       A=40 X=FF Y=?? SP=?? N=1 V=? D=0 I=1 Z=0 C=?
D9D6 : 9A       : TXS           A=40 X=FF Y=?? SP=FF N=1 V=? D=0 I=1 Z=0 C=?
D9D7 : AD 4E FE : LDA FE4E      A=80 X=FF Y=?? SP=FF N=1 V=? D=0 I=1 Z=0 C=?
D9DA : 0A       : ASL A         A=00 X=FF Y=?? SP=FF N=0 V=? D=0 I=1 Z=1 C=1
D9DB : 48       : PHA           A=00 X=FF Y=?? SP=FE N=0 V=? D=0 I=1 Z=1 C=1
D9DC : F0 09    : BEQ D9E7      A=00 X=FF Y=?? SP=FE N=0 V=? D=0 I=1 Z=1 C=1
D9E7 : A2 04    : LDX #04       A=00 X=04 Y=?? SP=FE N=0 V=? D=0 I=1 Z=0 C=1
D9E9 : 86 01    : STX 01        A=00 X=04 Y=?? SP=FE N=0 V=? D=0 I=1 Z=0 C=1
D9EB : 85 00    : STA 00        A=00 X=04 Y=?? SP=FE N=0 V=? D=0 I=1 Z=0 C=1
D9ED : A8       : TAY           A=00 X=04 Y=00 SP=FE N=0 V=? D=0 I=1 Z=1 C=1
D9EE : 91 00    : STA (00),Y    A=00 X=04 Y=00 SP=FE N=0 V=? D=0 I=1 Z=1 C=1
D9F0 : C5 01    : CMP 01        A=00 X=04 Y=00 SP=FE N=1 V=? D=0 I=1 Z=0 C=0
D9F2 : F0 09    : BEQ D9FD      A=00 X=04 Y=00 SP=FE N=1 V=? D=0 I=1 Z=0 C=0
D9F4 : C8       : INY           A=00 X=04 Y=01 SP=FE N=0 V=? D=0 I=1 Z=0 C=0
D9F5 : D0 F7    : BNE D9EE      A=00 X=04 Y=01 SP=FE N=0 V=? D=0 I=1 Z=0 C=0
```



To captur


