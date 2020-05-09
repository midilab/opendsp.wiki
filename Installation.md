## Installation

### Download
OpenDSP are currently avaliable only for raspberry pi2 and pi3.  
  
**[OpenDSP 0.10](https://github.com/midilab/opendsp/releases/download/v0.10.0/opendsp_0.10.0-raspberry_pi2_3.zip)**
    
If you get the error `Illegal Instruction` when it boots or if it just boots into the terminal, you picked the wrong SD image or the image was corrupted on download or extraction.

### Extract

Once you have downloaded your SD card image you need to extract it using a program such as [7-Zip](http://www.7-zip.org/). You will extract the downloaded **.zip** file and the extracted file will be a **.img** file.

To extract from the command line, you can type the following into a Terminal window, placing X with version you downloaded:

`gunzip opendsp_0.10.0-raspberry_pi2_3.zip`

### Install

To install the OpenDSP SD image on your MicroSD card. (You may need a MicroSD card reader to plug it into your computer) 

1. For Windows you can use a [Etcher](https://etcher.io/) or [Win32DiskImager](http://sourceforge.net/projects/win32diskimager/) 
2. For macOS you can use [Etcher](https://etcher.io/) or [Apple Pi Baker](https://www.tweaking4all.com/hardware/raspberry-pi/applepi-baker-v2/) 
3. For Linux you can use `dd` command or [Etcher](https://etcher.io/)

See [the official Raspberry Pi "WRITING AN IMAGE TO THE SD CARD" instructions](https://www.raspberrypi.org/documentation/installation/installing-images/).

**Note** OpenDSP is built on top of Archlinux and as such the partition on the SD card is EXT4 (a linux filesystem) which is not visible on windows systems, so the card will show up as a smaller size than usual and you won't be able to see everything on the card, but it is all there. You will be able to access the filesystem over the network as described in the transferring roms section below.