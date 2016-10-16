This document is for private use.

===
===

## Overview

This wiki page contains information about LP APS hardware, software, processes, and development. PLEASE UPDATE regularly. :smile:

## Rigs


| Hostname | Name | Hardware | Wiki Page |
| --- | --- | --- | --- |
|openaps-lp|Pi Zero|TI Stick, Zendure 10Ah| [OpenAPS LP Pi Zero Operation Guide](OpenAPS LP Pi Zero Operation Guide) |
|openaps-lp-edison|Edison Black|Sparkfun Base + Battery, TI Stick, 4.4Ah batttery| [OpenAPS LP Edison Operation Guide](OpenAPS LP Edison Operation Guide) |


### Key Wiki Pages
* [Project-Log-for-Edison-Rig](Project-Log-for-Edison-Rig)

## Monitoring
* [My Nightscout site](https://nightscout-lp.herokuapp.com/) (hosted at Heroku)
* [My APS logging online](https://papertrailapp.com/events) (Papertrail logging service)

## Hardware
|item|model|backup items|purchase link|specification / documentation|
|---|---|---|---|---|
| System | Raspberry Pi Zero | 1 |  |  |
| Radio | TI Stick | 0 |  |  |
| Battery | Zendure 10k | 0 |  |  |
| WiFi dongle| ? | 1 |  | |

## Software
|version|name of component|command to re-install|
| :-- | :-- | :-- |
|  | python setuptools | `sudo apt-get install python-pip python-setuptools` |
|  | openaps stable | `sudo pip install -U openaps` |
| 0.1.5 |oref0 stable| `sudo npm install -g oref0` |
|  | openaps development | `sudo pip install -U git+git://github.com/openaps/openaps.git@dev` |
| - |oref0 development| `sudo npm install -g git://github.com/openaps/oref0.git#dev` |

## Hardware / Console Access
* Plug HDMI Mini to monitor
* Plug USB mini to keyboard
* Reboot and then log in directly (without network)
* password: 

## Network Access
* Dynamic network solution: [Weaved](https://developer.weaved.com/portal/members/home.php)
* From local network
  * Find local device with ssh port open: `sudo nmap -p22 -sV 192.168.0.0/24`
  * Connect to device hostname: `ssh pi@raspberrypi.local`

## Documentation and Community Support
* [OpenAPS Docs](http://openaps.readthedocs.io/en/latest/)
* [OpenAPS Community Discussion](https://gitter.im/nightscout/intend-to-bolus)


## Monitoring
* Is APS device powered on?
* Is APS system running?
* Is APS system on a network?
* Is my APS loop starting?
* Is my APS loop succeeding?
* Does system need a reboot?

## WiFi
* Known Access Points
  * Fredlinksys (Home)
  * Freddi (Hot Spot)
  * FreddiPhone (iPhone)
* IF OFFLINE
  1. Toggle hotspot (wait 5m)
  1. Turn off all hotspots (wait 5m)
  1. Toggle home wifi (wait 5m)
  1. Remove/Replace WiFi dongle in rig
  1. Reboot rig

## Power
* Turn off APS
* Reboot APS
* Charge APS
* Low APS Battery
* Pump Battery specification
* Pump Battery replacement frequency 

## Radio communication
* Safe range: 2 meters
* Max range: 10 meters
* Additional APS recievers

## Troubleshooting
* Login with ssh
* View recent logs
* View dmesg log
* Review Nightscout OpenAPS status
* Unknown system failure

## Maintenance

### Time and Timezones
* Set clock on boot
* Traveling to different timezones
* System Overview: OpenAPS sees timestamps from 
  * CGM device data
  * Nightscout CGM data
  * Pump
  * Linux system time

### Raspberry Pi Configuration
* [Headless Pi config](https://davidmaitland.me/2015/12/raspberry-pi-zero-headless-setup/)

### Software updates
* Update Nightscout
* Update OpenAPS
* Update oref0
* Update Raspbian

## Development
* Make a change to the OpenAPS implementation repository
