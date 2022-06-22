** Introduction

This guide covers installing and running the 6502Decoder and capture software on a Raspberry Pi 4.

We have not tested other Pi Models, but it's very likely only the Raspberry Pi 4 will have suffient horse power to stream continuously from USB-2 to SD card without dropping packets.

This guide specifically covers capturing using based on the Cyress FX2 (CY7C68013A) device. The developer board for this chipset is widely available for abour £10. The most common type seen is called the LCSoft Mini:
https://sigrok.org/wiki/Lcsoft_Mini_Board

Although the FX2 device is supported in sigrok, the ability to capture using an external clock is not. This requires the use of a seperate program, called fx2pipe, which uses libusb to talk to the FX2 hardware directlry. The sources for fx2pipe are included in the 6502Decoder repository, and this guide covers building this program for the Raspberry pi.

The original source of the fx2pipe software is:
* http://www.triplespark.net/elec/periph/USB-FX2/software/fx2pipe.html

The fx2pipe capture software allows this board to make 16-bit captures using an external clock of upto 12MHz. Using an external clock is critical for two reasons:
- it ensures the bus sample is taken at exactly the right point in the bus cycle
- it minimises the amount of data captured, to just one sample per bus cycle

** Configuring the FX2 board

The FX2 developer boards typically have a jumper that configures the USB PID/VID of the board:
* with the jumper off, the board will use: 04b4:8613 (Cypress FX2)
* with the jumper on, the board will use the VID/PID programmed into the EEPROM, which can vary:
   *  1D50:608D (Sigrok 16-bit capable FX2)
   *  0925:3881 (Salea Logic 8-bit capabile FX2)

It's recommended you leave the jumper off.

Initially leave the FX2 board unplugged from the Pi.

** Installing Raspberry Pi OS Lite

This guide assumes you are starting with a blank SD Card.

Install the latest version of Raspberry Pi OS Lite (32-bit) from here:
* https://www.raspberrypi.com/software/operating-systems/

During first boot you will be prompted to create a new user (the default pi user no longer exists).

You might also for convenience want to enable remote SSH access.

Login to the console as the user you have created.

Run the following commands:
```
sudo apt-get update
sudo apt-get install git sdcc libusb-dev
echo "blacklist usbtest" | sudo tee /etc/modprobe.d/blacklist-usbtest
```
The last command prevents the Kernel's usbtest model from loading when the fx2 device is plugged in.

** Building 6502Decoder and fx2pipe

Run the following commands:
```
git clone https://github.com/hoglet67/6502Decoder.git
cd 6502Decoder
./build.sh
sudo cp decode6502 /usr/local/bin
cd fx2pipe
./build.sh
sudo cp fx2pipe/fx2pipe /usr/local/bin
```

** Connecting the FX2 device to the 6502

There are various ways this can be done:
* Using a 40-pin DIP clip (e.g. 3M) and DuPont cables (any machine)
* Using KenLowe's 40-pin DIP breakout board (any machine)
* Using DuPont cables on the Acorn Tube port (Model B only)
* Using Myelin's FX2 Cartridge (Master, Electron or Model B)

It's not recommened to do this using individual grabbers, as they will invariably fall off.

This guide assumes you have a 40-pin DIP clip.

Connect up the FX2 device to the 40-pin DIP clip:
* 6502 pin 1 (GND) => GND
* 6502 pin 33 (D0) => PB0
* 6502 pin 32 (D1) => PB1
* 6502 pin 31 (D2) => PB2
* 6502 pin 30 (D3) => PB3
* 6502 pin 29 (D4) => PB4
* 6502 pin 28 (D5) => PB5
* 6502 pin 27 (D6) => PB6
* 6502 pin 26 (D7) => PB7
* 6502 pin 34 (Rnw) => PD0
* 6502 pin 7 (Sync) => PD1
* 6502 pin 40 (nRST) => PD6
* 6502 pin 39 (Phi2) => PD
* 6502 pin  () => PD
* 6502 pin  () => PD

You calso need to make one connection on the FX2 board itself to enable synchronous capture:
* GND -> PA4


```
cd 






