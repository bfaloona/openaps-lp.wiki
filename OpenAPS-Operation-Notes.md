> **Insert Standard Liability Disclaimer Here** 

> Any information on this page is experimental and/or unsuitable for operating medical devices or documenting medical procedures. Any use of this document for any medical purposes is at your own risk.

This document can act as a guide to help you identify and document the details of day to day operation and maintenance for your APS hardware and software.  

Create **your own private version** of this document by copying the [markdown text](./OpenAPS-Operation-Notes.md) and then creating a GitHub [wiki page](https://help.github.com/articles/adding-wiki-pages-via-the-online-interface/) or [gist](https://help.github.com/articles/creating-gists/) that you will update and maintain. The information and instructions should be as detailed or high-level as suits the T1D and those operating the OpenAPS implementation.

> **Use all appropriate caution with how you record and share your information.** Please share what you learn, but never share access to your device or to data you consider private.



===
===

## Overview

| Role | Name | Contact Info |
| :---         |     :---:      |          :--- |
| T1D   |      |    |
| Emergency Contact     |        |      |
| T1D Doctor     |        |      |
| APS Operator     |        |      |
| APS Operator     |        |      |
| OpenAPS Community |   | [intend-to-bolus](https://gitter.im/nightscout/intend-to-bolus) gitter channel |

## Monitoring
* [My Nightscout site]() (your nightscout site)
* [My APS logging online]() (papertrail or other online logging service)

## Hardware
|item|model|backup items|purchase link|specification / documentation|
|---|---|---|---|---|
| System | Raspberry Pi Zero | 1 |  |  |
| Radio | TI Stick | 0 |  |  |
| Battery | Zendure 10k | 0 |  |  |
| WiFi | ? | 1 |  | |

## Software
|version|name of component|command to re-install|
| :-- | :-- | :-- |
|  | python setuptools | `sudo apt-get install python-pip python-setuptools` |
|  | openaps stable | `sudo pip install -U openaps` |
| 0.1.5 |oref0 stable| `sudo npm install -g oref0` |
|  | openaps development | `sudo pip install -U git+git://github.com/openaps/openaps.git@dev` |
| - |oref0 development| `sudo npm install -g git://github.com/openaps/oref0.git#dev` |

## Network Access
* Dynamic network solution: [Weaved](https://developer.weaved.com/portal/members/home.php), Dynamic DNS, other
* Fixed IP Address: 100.100.100.100 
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
