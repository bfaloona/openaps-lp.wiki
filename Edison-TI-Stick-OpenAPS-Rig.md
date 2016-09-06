## Objectives
* Primary APS for T1D
* 1.5+ day battery life
* reuse openaps loop and any relevant config from [previous rig](Raspberry-Pi-Zero-TI-Stick-Rig-Summary)

## User specs
* USB charging cable or port
* OS Shutdown button
* WIFI connection required
* Indicators
  * Battery level
  * System on
  * Network connection ok
  * Error occurred
* Simple text display

## Hardware
* Edison Compute Module 'Standard Power On Board Antenna'
* Base block
  * Cable: OTG USB to Micro USB
    * TI Stick
  * Cable: 5v power Micro USB
    * 3,500mAh power bank with pass through charging
* [Battery block](https://www.sparkfun.com/products/13037)
  * Use included 400mAh battery as battery backup while swapping power banks
  * Rewire with larger battery to remove need for external power bank
* GPIO block
  * Various LED indicator lights
* [fasteners](https://www.sparkfun.com/products/13187)

## Documentation / Guides links
* https://github.com/oskarpearson/mmeowlink/wiki/TI-USB-stick
  * https://learn.sparkfun.com/tutorials/loading-debian-ubilinux-on-the-edison
  * https://github.com/oskarpearson/mmeowlink/wiki/Prepare-the-Edison-for-OpenAPS

## Software
* Ubilinux
* cgm-remote-monitor (nightscout)
* OpenAPS / Oref0
* mmeowlink (TI Stick)

## Services
* Weaved - ssh connections
* Papertrail - online logs
* Github - source code
* mLab - mongo database
* heroku - deployment
