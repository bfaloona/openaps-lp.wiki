### Instructions

If you build a DIY OpenAPS implementation, you might find these notes useful for day to day operation and troubleshooting.

**You can copy and modify this document** to reflect the details of your OpenAPS implementation (both hardware and software). 

Treat this document as a guide that helps you provide details for each of the topics below. The information and instructions should be as detailed or generalized as suits the T1D and those operating the OpenAPS implementation.

## Overview

| Role | Name | Phone |
| :---         |     :---:      |          :--- |
| T1D   |      |    |
| Primary Support     |        |      |
| Emergency Contact     |        |      |
| T1D Doctor     |        |      |
| APS Technical Support     |        |      |

## Monitoring
* [My Nightscout site]()

## Tools
|version|name of component|command to re-install|
| :-- | :-- | :-- |
| 0.1.5 |oref0 stable|sudo npm install -g oref0|
| - |oref0 development|sudo npm install -g git://github.com/openaps/oref0.git#dev|

## Network Access

## Remote Login
* [Dynamic network solution]() (Weaved, etc)
* [OpenAPS Docs]()
* [OpenAPS Community Discussion]()

## Setup and Maintenance

### Time and Timezones
* OpenAPS uses time from CGM data, pump

## Monitoring
* Is hardware running?
* Is system running?
* Does system have a network connection?
* Is My OpenAPS loop starting?
* Is My OpenAPS loop succeeding?
* Does system need a reboot?

## Power
* Turn off APS
* Reboot APS
* Charge APS
*  Low Battery

## Troubleshooting
* Login with ssh
* View recent logs
* View dmesg log
* Review Nightscout OpenAPS status
* Unknown system failure

## Maintenance
* Update Nightscout
* Update OpenAPS
* Update oref0
* Update Raspbian

## Development
* Make a change to the OpenAPS implementation repository
