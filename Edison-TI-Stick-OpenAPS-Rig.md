## Objectives
* Primary APS for T1D
* 1.5+ day battery life
* reuse openaps loop and config from [previous rig](Raspberry-Pi-Zero-TI-Stick-Rig-Summary)

## User specs
* USB charging cable or port
* WIFI connection required
* Indicator lights
  * Battery level
  * System On
  * Network connection
  * Application Error

## Hardware
* Edison 'Standard Power On Board Antenna'
* Sparkfun
  * Base block
  * Battery block
  * GPIO block
* TI Stick connected via USB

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
