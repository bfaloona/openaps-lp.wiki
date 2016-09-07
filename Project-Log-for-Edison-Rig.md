## September 7
* Updated `/etc/network/interfaces`, `/etc/hostname`, and `/etc/hosts`
* Connections available:
  * `sudo screen /dev/tty.usbserial-DN018S8D 115200` Using Mac OS X via console cable
  * `ssh edison@openaps-lp-edison.local` Using local internet connection

## September 6
* Attempting to connect Mac OS X to edison console
  * `sudo screen /dev/tty.usbserial-DN018S8D` returns a blank console without a prompt. Pressing enter a few times, as suggested, does not display login prompt. 
  * Installed http://www.ftdichip.com/Drivers/VCP.htm but no luck
  * SOLVED: [This discussion](https://communities.intel.com/thread/55881) said to use 115200 for the baud rate. This worked: `sudo screen /dev/tty.usbserial-DN018S8D 115200`
* From PiZero, attempting to run `toFlash/flashall.sh`
  * https://software.intel.com/en-us/flashing-firmware-on-your-intel-edison-board-mac-os-x
  * Success!
