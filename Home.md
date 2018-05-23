### Overview

Logic analyzers are widely available, yet they are seldom the tool of choice when it comes to debugging 6502-based computer systems. There are a number of reasons for this:

1. To follow what the 6502 is doing, it's typically necessary to monitor the data bus (8 signals), the address bus (16 signals) plus a set of miscellaneous control lines (7 signals). This means a 32-channel logic analyzer must be used. These are out of the price range of many hobbyists.

1. It can be quite involved to work backwards from the values of externally visible bus signals to get an understanding of instruction stream being executed.

1. Often the point of interest (a system malfunction), can be buried in many millions of correctly executed instructions, and conventional logic analyzers interfaces become unwieldy with this amount of data.

This project enables a cheap (<£10) 16-channel USB logic analyzer to be used as an effective diagnostic tool for 6502-based computer systems, overcoming each of the above issues:

1. Minimally just Phi2 (the system clock) and the data bus (D7..D0) need to be connected. Adding just a couple more control lines (Sync, RnW) can improve the results in certain cases, but these are optional.

1. The values on the data bus are used to reconstruct the full 6502 machine state, including the internal processor registers, the external memory state, and the stream of instructions being executed.

1. Configurable triggers allow the user to set the conditions required for decoding to commence.

### Background

The motivation for this project came from the author's experiences trying to use a variety of "classic" HP logic analyzers to fix broken 1980's vintage Acorn microcomputers.

The HP 1650A is quite limited by modern standards, and only has a capture depth of 1024 samples. Optional software, called by HP an Inverse Assembler, does allow some understanding of the instruction stream. But the user interface is very poor.

The HP 16702B is a much more capable device (being based on a 150MHz PA-RISC Processor and running HP-UX internally). Yet the Inverse Assembler also extremely difficult to use effectively.

I then stumbled across Sigrok, an Open-Source signal analysis software suite that works with many different USB logic analyzers. It allows custom protocol decoders to be developed in python, and ships with one for the [Z80](https://sigrok.org/wiki/Protocol_decoder_HOWTO).

Inspired by this, I started work on the [6502 Protocol Decoder](https://github.com/hoglet67/libsigrokdecode/tree/master/decoders/mos6502
) for sigrok. At the same time, I started blogging my experiences in a series of posts on stardot:
[Open Source Logic Analyzer Experiments](http://www.stardot.org.uk/forums/viewtopic.php?f=3&t=13882)

Quite quickly is became apparent that Sigrok and it's python protocol decoders were painfully slow for this type of application. To decode 1-seconds worth of 6502 bus data was taking 1-2 minutes.

Hence the current version of this tool is a standalone C program, which runs about 2x real time on my 2009 vintage Linux workstation.

### Blog Posts (on Stardot)

I've written up the adventures as a set of posts over on stardot, entitled Open Source Logic Analyzer Experiments:
- [Part 1: An Introduction to Sigrok and Logic Sniffer](http://stardot.org.uk/forums/viewtopic.php?p=182740#p182740)
- [Part 2: Probing the 6502 with Sigrok](http://stardot.org.uk/forums/viewtopic.php?p=182741#p182741)
- [Part 3: Writing a 6502 Protocol Decoder](http://stardot.org.uk/forums/viewtopic.php?p=182742#p182742)
- [Part 4: Synchronous capture, triggers and sigrok-cli](http://stardot.org.uk/forums/viewtopic.php?p=182743#p182743)
- [Part 5: Using an uber-cheap FX2LP development board](http://stardot.org.uk/forums/viewtopic.php?p=182748#p182748)
- [Part 6: Simplifying capture on the Beeb Model B](url=http://stardot.org.uk/forums/viewtopic.php?p=182757#p182757)
- [Part 7: Using Sigrok-cli / FX2 Logic Analyzer / 6502 Decoder on Windows](http://stardot.org.uk/forums/viewtopic.php?p=182769#p182769)

### Example of the current decoder (taken from Part 6)

```
$ decode6502 -h -s --sync= <data.bin >data.txt
```
results in:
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
