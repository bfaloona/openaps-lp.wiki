## OpenAPS Project Log

### September 5
* Day 1 of building edison + TI stick rig
* Need to write a [PiZero-TI-Stick-OpenAPS-Summary](Raspberry Pi Zero + TI Stick Rig Summary)

### September 2
* Put nightscout get-ns-glucose step into its own loop
* temp targets and temp basals from care portal nightscout plugin are working
* openaps glucose forecast in nightscout is working
* set max_daily_safety_multiplier to 4 (default is 3)

### August 31
* Working to fix IOB and temp targets

### August 26
* New loop implemented using [Scott Leibrand setup script](https://github.com/scottleibrand/openaps-sh/blob/json-import/setup.sh)
  * Added NIGHTSCOUT_HOST & SECRET_API vars in crontab
  * Updated mmeowlink link path in script
  * Skipped mmeowlink/bin/mmeowlink-any-pump-comms.py test because it kept failing with `No comms found`
* sudo npm install -g git://github.com/openaps/oref0.git'#dev'
* Weaved experienced some sort of outage, where I could not login or even request a password reset. All's well now.

### August 23
* Testing [loop setup script](https://github.com/scottleibrand/openaps-sh/blob/json-import/setup.sh)
* Nightscout site returning 500 errors for UI requests. The entries API returns stale data.
  * `heroku logs` revealed [these logs](https://gist.github.com/bfaloona/05c887159357aac56f07900e03587fb6)
```
2016-08-23T20:05:20.996864+00:00 app[web.1]: RUNNING 0 failures 0
2016-08-23T20:05:21.229571+00:00 app[web.1]: 	 sgvs:457, treatments:17, profiles:1, devicestatus:11, tempbasalTreatments:6
2016-08-23T20:05:21.243220+00:00 app[web.1]: TypeError: Cannot read property 'time' of null
2016-08-23T20:05:20.997080+00:00 app[web.1]: First run, fetching 3
2016-08-23T20:05:21.243227+00:00 app[web.1]:     at fromDeviceStatus (/app/lib/plugins/iob.js:82:17)
...
2016-08-23T20:05:21.243228+00:00 app[web.1]:     at Function.map (/app/node_modules/lodash/lodash.js:8851:14)
2016-08-23T20:05:21.229568+00:00 app[web.1]: Load Complete:
2016-08-23T20:05:21.243229+00:00 app[web.1]:     at thru (/app/node_modules/lodash/lodash.js:8089:14)
2016-08-23T20:05:21.243231+00:00 app[web.1]:     at baseWrapperValue (/app/node_modules/lodash/lodash.js:3898:14)
...
2016-08-23T20:05:21.255732+00:00 app[web.1]: error: Forever detected script exited with code: 8
2016-08-23T20:05:21.258175+00:00 app[web.1]: error: Script restart attempt #546
...
```

### August 22
* LP started 5 day course of steroids
* Simplified logging restored STDERR to syslog

### August 21
* Configure Papertrail by adding this to /etc/rsyslog.conf
```
*.*     @logs4.papertrailapp.com:39632
```
* restart rsyslog service with: `sudo service rsyslog restart`
* POW! Logs are online at: https://papertrailapp.com/systems/openaps-lp/events

### August 11
  * Flash TI Stick
    * [TI Dongle hex file](https://github.com/ps2/subg_rfspy/releases/download/v0.8-1-g792242b-1-g88b4376/usb_ep0_TI_DONGLE_US_STDLOC.hex)
    * [TI CC Debugger User Guide](http://www.ti.com/lit/ug/swru197h/swru197h.pdf)
    * TI Flash Programmer [Download (windows)](http://www.ti.com/tool/flash-programmer) and [User Guide](http://www.ti.com/lit/ug/swru069g/swru069g.pdf)
  * Install mmeowlink - 
```
git clone https://github.com/oskarpearson/mmeowlink.git mmeowlink-source
cd mmeowlink-source
git checkout master
sudo pip install -e .

cd ~/openaps-lp2
openaps vendor add --path . mmeowlink.vendors.mmeowlink
openaps device remove pump

openaps device add pump mmeowlink subg_rfspy /dev/ttyACM0 <serial_number>

lsusb
    Bus 001 Device 004: ID 1d50:8001 OpenMoko, Inc.
sudo touch /etc/udev/rules.d/90-mmeowlink.rules
sudo nano /etc/udev/rules.d/90-mmeowlink.rules

openaps use pump mmtune
    openaps-use pump: error: argument USAGE: invalid choice: 'mmtune'

```
  * 

### August 10
  * Next Prototype!
    * Raspberry Pi Zero
    * TI Stick
    * BLE Dongle
    * Zero LiPo
    * OLED 128x64 screen for status messages
    * Button to trigger status message scrolling, and system shutdown

### August 9 
  * iPhone 6 WiFi Personal hotspot not working

### August 5
  * Installing weaved to enable ssh access from anywhere
    * https://github.com/weaved/installer/tree/master/Raspbian%20deb/1.3-07
  * Improved loop significantly
  * Still need to pipe STDERR to logger
  * Validated rig running on iPhone6 personal hotspot
  * implemented scripts/git-reclone.sh
  * kernel panic overnight
```
pi@openaps-lp:~ $ 
Message from syslogd@openaps-lp at Aug  5 01:15:58 ...
 kernel:[51370.010482] Internal error: Oops - BUG: 0 [#1] SMP ARM

Message from syslogd@openaps-lp at Aug  5 01:15:58 ...
 kernel:[51370.192636] Process swapper/0 (pid: 0, stack limit = 0x80804210)
packet_write_wait: Connection to 2606:6000:6902:fff0:3284:dbe5:2aaf:d839: Broken pipe
```

### July 28
  * Configure remote control
  * Alarms
    * Dexcom Receiver
      * Low: 55
    * Dexcom Share

### July 27
* Creating backup SD Cards
  * https://wiki.archlinux.org/index.php/full_system_backup_with_rsync
  * http://raspberrypi.stackexchange.com/questions/5427/can-a-raspberry-pi-be-used-to-create-a-backup-of-itself/28087#28087
  * Full rsync backup to local sdcard
    * rsync succeeds, but sdcard copy Won't boot. running `fsck` did not help.
* Second overnight loop
  * git corruption (~2am) prevented looping

### July 26
* report errors can cause stale data to be used in temp basal changes
  * 15+ min enact delay
* First overnight loop
  * Basically in range first half
  * Slow to recover in afternoon
  * Several anomalous glucose reading periods. ??
  * IOB displayed in nightscout was very wrong several times
  * Increase max basal rate from 2.8 to 3.2U
    * Want to enable more aggressive intervention
    * Low Target moved from 120 to 130. High target remains at 130.
    * Increased max daily basal rate to 1.1
      * Added 1/2 hour 2 1.1U and 1/2 hour @ 0.02U basal rates

### July 25
* Running closed loop!

### July 5
* Openaps is not enacting suggestions.

### June 30
* Need to add this to loop: if corrupt/stuck, clone new from github and reboot. `git clone --depth 1000 <remote-url>`

### June 24
* Cleaned repo and made public

### June 23
* Tested monitor and settings reports

### June 16
* Added nightscount/preflight.json
```
pi@openaps-lp:~/openaps-lp-01 $ openaps report add nightscout/preflight.json JSON ns shell  preflight 
added ns://JSON/shell/nightscout/preflight.json
```

* KeyError with 'units' w/ alias gather-pump-data
```
pi@openaps-lp:~/openaps-lp-01 $ openaps gather-pump-data
pump://JSON/read_temp_basal/monitor/temp-basal-status.json
reporting monitor/temp-basal-status.json
pump://JSON/reservoir/monitor/reservoir.json
reporting monitor/reservoir.json
pump://JSON/read_status/monitor/status.json
reporting monitor/status.json
pump://JSON/read_battery_status/monitor/battery.json
reporting monitor/battery.json
pump://JSON/iter_pump_hours/raw-pump/pump-history-raw.json
reporting raw-pump/pump-history-raw.json
tz://JSON/rezone/monitor/pump-history.json
reporting monitor/pump-history.json
pump://JSON/read_bg_targets/raw-pump/bg-targets-raw.json
reporting raw-pump/bg-targets-raw.json
Traceback (most recent call last):
  File "/usr/local/bin/openaps-report", line 4, in <module>
    __import__('pkg_resources').run_script('openaps==0.1.5', 'openaps-report')
  File "/usr/local/lib/python2.7/dist-packages/setuptools-23.0.0-py2.7.egg/pkg_resources/__init__.py", line 719, in run_script
  File "/usr/local/lib/python2.7/dist-packages/setuptools-23.0.0-py2.7.egg/pkg_resources/__init__.py", line 1504, in run_script
  File "/usr/local/lib/python2.7/dist-packages/openaps-0.1.5-py2.7.egg/EGG-INFO/scripts/openaps-report", line 82, in <module>
    app( )
  File "/usr/local/lib/python2.7/dist-packages/openaps-0.1.5-py2.7.egg/openaps/cli/__init__.py", line 51, in __call__
    self.run(self.args)
  File "/usr/local/lib/python2.7/dist-packages/openaps-0.1.5-py2.7.egg/EGG-INFO/scripts/openaps-report", line 75, in run
    output = app(args, self)
  File "/usr/local/lib/python2.7/dist-packages/openaps-0.1.5-py2.7.egg/openaps/cli/subcommand.py", line 52, in __call__
    return self.method.main(args, app)
  File "/usr/local/lib/python2.7/dist-packages/openaps-0.1.5-py2.7.egg/openaps/reports/invoke.py", line 23, in main
    device = app.devices[report.fields['device']]
KeyError: 'units'
```
* configured with templates per Issue #132 https://github.com/openaps/docs/issues/132
```
pi@openaps-lp:~/openaps-lp-01 $ openaps device show
medtronic://pump
process://ns/nightscout/ns https://nightscout-lp.herokuapp.com f636661431500db568bfae7fe937ebec7d0c4a0e
timezones://tz
process://oref0/oref0/
process://detect-sensitivity/oref0/detect-sensitivity
process://get-profile/oref0/get-profile
process://calculate-iob/oref0/calculate-iob
process://determine-basal/oref0/determine-basal
        
pi@openaps-lp:~/openaps-lp-01 $ openaps report show
pump://JSON/iter_pump_hours/last_four_pump_hours.json
tz://JSON/clock/monitor/clock-zoned.json
tz://JSON/clock/monitor/clock.json
pump://JSON/read_clock/raw-pump/clock-raw.json
pump://JSON/model/model.json
pump://JSON/read_bg_targets/raw-pump/bg-targets-raw.json
units://JSON/bg_targets/settings/bg-targets.json
pump://JSON/read_insulin_sensitivities/raw-pump/insulin-sensitivities-raw.json
units://JSON/insulin_sensitivities/settings/insulin-sensitivities.json
pump://JSON/read_temp_basal/monitor/temp-basal-status.json
determine-basal://text/shell/oref0-predict/oref0.json
pump://JSON/iter_pump_hours/raw-pump/pump-history-raw.json
tz://JSON/rezone/monitor/pump-history.json
pump://JSON/reservoir/monitor/reservoir.json
pump://JSON/read_status/monitor/status.json
pump://JSON/read_battery_status/monitor/battery.json
pump://JSON/set_temp_basal/oref0-enacted/enacted-temp-basal.json
oref0://JSON/shell/settings/settings.json
pump://JSON/read_settings/raw-pump/settings.json
oref0://JSON/shell/settings/selected-basal-profile.json
pump://JSON/read_selected_basal_profile/raw-pump/selected-basal-profile.json
pump://JSON/read_temp_basal/raw-pump/temp-basal-status.json
pump://JSON/reservoir/raw-pump/reservoir.json
pump://JSON/read_status/raw-pump/status.json
pump://JSON/read_battery_status/raw-pump/battery.json
get-profile://text/shell/oref0-monitor/profile.json
calculate-iob://text/shell/oref0-monitor/iob.json
```

* get bwest aliases
```
pi@openaps-lp:~/openaps-lp-01 $ curl -sg https://gist.githubusercontent.com/bewest/d3db9ca1c144b845382c885138a8f66e/raw/181c5d6f29cd6489ecc9630786cf2c4937ddde79/bewest-aliases.json | openaps import
rm-warmup ! bash -c "rm -f model.json monitor/clock.json > /dev/null"
warmup report invoke model.json raw-pump/clock-raw.json monitor/clock.json
fail-warmup ! bash -c "echo PREFLIGHT FAIL; exit 1"
preflight ! bash -c "(echo PREFLIGHT ) && openaps warmup 2>&1 >/dev/null && grep -q T monitor/clock.json && echo PREFLIGHT OK || openaps fail-warmup"
monitor-cgm report invoke raw-cgm/glucose-raw.json monitor/glucose.json
monitor-pump-history report invoke raw-pump/pump-history-raw.json monitor/pump-history.json
get-basal-status report invoke monitor/temp-basal-status.json
get-pump-details report invoke monitor/reservoir.json monitor/status.json monitor/battery.json
get-settings report invoke raw-pump/bg-targets-raw.json settings/bg-targets.json raw-pump/insulin-sensitivities-raw.json settings/insulin-sensitivities.json raw-pump/selected-basal-profile.json raw-pump/settings.json settings/selected-basal-profile.json settings/settings.json
gather-pump-data ! bash -c "openaps get-basal-status; openaps get-pump-details; openaps monitor-pump-history;  openaps get-settings"
gather-clean-data ! bash -c "openaps monitor-cgm && openaps gather-pump-data"
do-oref0 report invoke oref0-monitor/profile.json oref0-monitor/iob.json oref0-predict/oref0.json
enact-oref0 report invoke oref0-enacted/enacted-temp-basal.json
do-everything ! bash -c "(openaps preflight && openaps gather-clean-data && openaps do-oref0 && openaps enact-oref0);  openaps report-nightscout"
ping ! bash -c "echo PONG! $*" --
pong ! echo PONG
hello ! echo hello
okbar ! bash -c "echo $1" --
report-nightscout report invoke nightscout/preflight.json nightscout/recent-treatments.json nightscout/uploaded.json nightscout/recent-missing-entries.json nightscout/uploaded-entries.json

```
* setup clock, clock-zoned and raw-pump/clock-raw
* force push nightscout dev branch to heroku
```
git checkout dev
git push -f heroku dev:master
```

* pump device responding to read_clock, reservoir, bolus. e.g.: `openaps use pump reservoir`
* nightscout device added
```
pi@openaps-lp:~/openaps-lp-01 $ nightscout autoconfigure-device-crud https://nightscout-lp.herokuapp.com <api-secret>
added process://ns/nightscout/ns NIGHTSCOUT_HOST API_SECRET
process://ns/nightscout/ns https://nightscout-lp.herokuapp.com <hashed-api-secret>

pi@openaps-lp:~/openaps-lp-01 $ openaps use ns shell get
(same as)
pi@openaps-lp:~/openaps-lp-01 $ nightscout get
[
  {
    "_id": "57631ccb7741fa6c36baa9cc",
    "sgv": 171,
    "date": 1466113128000,
    "dateString": "2016-06-16T21:38:48.000Z",
    "trend": 4,
    "direction": "Flat",
    "device": "share2",
    "type": "sgv"
  },
  {
    "_id": "57631b9f7741fa6c36baa9cb",
    ...

```
----
* starting config over in branch templates
* following http://openaps.readthedocs.io/en/wip-understand-before-doing/docs/openaps-guide/overview.html
* will update https://github.com/openaps/docs/issues/132

### June 15

* Paradigm pump info
```
pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm settings
{
  "low_reservoir_warn_point": 30, 
  "keypad_lock_status": 0, 
  "maxBasal": 1.5, 
  "temp_basal": {
    "percent": 100, 
    "type": "Percent"
  }, 
  "low_reservoir_warn_type": 0, 
  "insulinConcentration": 50, 
  "audio_bolus_enable": true, 
  "variable_bolus_enable": true, 
  "alarm": {
    "volume": -1, 
    "mode": 1
  }, 
  "rf_enable": false, 
  "auto_off_duration_hrs": 24, 
  "block_enable": false, 
  "timeformat": 60, 
  "insulin_action_curve": 4, 
  "audio_bolus_size": 0.1, 
  "selected_pattern": 0, 
  "patterns_enabled": false, 
  "maxBolus": 8.0, 
  "paradigm_enabled": 1
}
```

* CareLink info
```
pi@openaps-lp:~/openaps-lp-01 $ mm-stick udev-info
P: /devices/platform/soc/3f980000.usb/usb1/1-1/1-1.2/1-1.2:1.0/ttyUSB0/tty/ttyUSB0
N: ttyUSB0
S: serial/by-id/usb-0a21_8001-if00-port0
S: serial/by-path/platform-3f980000.usb-usb-0:1.2:1.0-port0
S: ttyUSB.Carelink0
E: DEVLINKS=/dev/serial/by-id/usb-0a21_8001-if00-port0 /dev/serial/by-path/platform-3f980000.usb-usb-0:1.2:1.0-port0 /dev/ttyUSB.Carelink0
E: DEVNAME=/dev/ttyUSB0
E: DEVPATH=/devices/platform/soc/3f980000.usb/usb1/1-1/1-1.2/1-1.2:1.0/ttyUSB0/tty/ttyUSB0
E: ID_BUS=usb
E: ID_MM_DEVICE_IGNORE=1
E: ID_MODEL=8001
E: ID_MODEL_ENC=8001
E: ID_MODEL_FROM_DATABASE=MMT-7305WW [Medtronic Minimed CareLink]
E: ID_MODEL_ID=8001
E: ID_MTP_DEVICE_IGNORE=1
E: ID_PATH=platform-3f980000.usb-usb-0:1.2:1.0
E: ID_PATH_TAG=platform-3f980000_usb-usb-0_1_2_1_0
E: ID_REVISION=0110
E: ID_SERIAL=0a21_8001
E: ID_TYPE=generic
E: ID_USB_DRIVER=usbserial_generic
E: ID_USB_INTERFACES=:ffffff:
E: ID_USB_INTERFACE_NUM=00
E: ID_VENDOR=0a21
E: ID_VENDOR_ENC=0a21
E: ID_VENDOR_FROM_DATABASE=Medtronic Physio Control Corp.
E: ID_VENDOR_ID=0a21
E: MAJOR=188
E: MINOR=0
E: SUBSYSTEM=tty
E: TAGS=:systemd:
E: USEC_INITIALIZED=25783
```
* Need to document system so other family members can operate it.

* Discuss with LP: Open Loop Testing Phase: Tips & Lessons Learned
https://github.com/openaps/docs/blob/master/docs/docs/walkthrough/phase-3/Open%20Loop%20Testing%20Phase:%20Tips%20&%20Lessons%20Learned



* System date was incorrect
```
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get install ntpdate
... reboot ...
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get remove ntpdate
pi@openaps-lp:~/openaps-lp-01 $ sudo apt-get autoremove
pi@openaps-lp:~/openaps-lp-01 $ sudo dpkg-reconfigure ntp
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
... reboot ...
pi@openaps-lp:~ $ date
Wed 15 Jun 12:26:53 PDT 2016
```

* add report
```
pi@openaps-lp:~/openaps-lp-01 $ openaps report add last_four_pump_hours.json JSON paradigm iter_pump_hours 4
added paradigm://JSON/iter_pump_hours/last_four_pump_hours.json
```
### June 14

#### To Do
* The reports required to generate upload-status.json should look familiar.
* [script](https://github.com/openaps/oref0/commit/d9951683cef1fd6aefc38d2c76ce9e5a177b9aa2) to setup infrastructure for upload to nightscout 

#### add pump device and pull model number, battery info, etc
```
openaps device add paradigm medtronic 123456

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm model
"523"

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm read_battery_status
{
  "status": "normal", 
  "voltage": 1.42
}

pi@openaps-lp:~/openaps-lp-01 $ openaps use paradigm scan
"/dev/serial/by-id/usb-0a21_8001-if00-port0"
```

#### add nightscout device
```
pi@openaps-lp:~/openaps-lp-01 $ openaps device add ns-status process --require "clock iob suggested enacted battery reservoir status" ns-status
added process://ns-status/ns-status/

pi@openaps-lp:~/openaps-lp-01 $ openaps report add monitor/upload-status.json JSON ns-status shell monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json
added ns-status://JSON/shell/monitor/upload-status.json
```

#### initialize openaps
```
pi@openaps-lp:~$ openaps init openaps-lp-01
Initialized empty Git repository in /home/pi/openaps-lp-01/.git/
[master (root-commit) a1de3ec] initializing openaps 0.1.5
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 openaps.ini

pi@openaps-lp:~$ openaps --help
usage: openaps [-h] [-c C C] [-C CONFIG] [--version] [command] ...

  openaps - openaps: a toolkit for DIY artificial pancreas system

positional arguments:
  command
  args

optional arguments:
  -h, --help            show this help message and exit
  -c C C
  -C CONFIG, --config CONFIG
  --version             show program's version number and exit

  Utilities for developing an artificial pancreas system.
  openaps helps you manage and structure reports for various devices.

       .-. .,-.  .-. .--. .-.  .,-. .--.
      (   )|   )(.-' |  |(   ) |   )`--.
       `-' |`-'  `--''  `-`-'`-|`-' `--'
           |                   |        
           '                   '        
Common workflows:

Getting started:

openaps init <name>    - create a new instance of openaps
openaps init myopenaps - this creates an instance of openaps in a new
                         directory, called myopenaps

cd myopenaps - change directory to root of new repo

A valid instance of openaps is a git repo with a file called
openaps.ini present.

openaps will track configuration and some status information inside of
openaps.ini.  If you already have a git repo which you would like to
become a valid openaps environent, in the root of your repo, run:

    touch openaps.ini
    git add openaps.ini
    git commit -avm 'init openaps'

Now, wth a valid openaps environment, you can register devices for
use.  A device is implemented by a vendor.  openaps [will] provide a
modular, language and process independent environment for creating
vendors and devices, but for now the only two are dexcom and
medtronic.

To register devices for use, see:
  openaps device -h
  openaps device add <name> <vendor> [opts...]
  eg:
  # register a medtronic device named pump
  openaps device add pump medtronic 665455
  # register a dexcom device named cgm
  openaps device add cgm dexcom

Now that devices are known, and we have a variety of commands
available.  We can explore how to produce reports by using devices
with the openaps use command:

    openaps use <device-name> <use-name> [opts]

openaps use commands can only be used after devices have been added to
the openaps.ini config using openaps device add.
Eg:
    openaps use pump -h        - show available commands for the
                                 device known as "pump"
    openaps use pump iter_pump - get last 100 pump history records
                                 from the device called pump
    openaps use cgm -h         - show available commands for the
                                 device known as "cgm"
    openaps use cgm glucose

After experimenting with openaps use commands, users can save reports
using the openaps report commands.
openaps report commands map openaps use commands to filenames:

    openaps report add <report-name> <report-formatter> <device> <use> [opts]

    # add a report, saved in a file called pump-history.json, which is
    # JSON format, from device pump using use iter_pump.
    openaps report add pump-history.json JSON pump iter_pump

    # add a report, saved in a file called glucose.json, which is
    # JSON format, from device cgm using use glucose.
    openaps report add glucose.json JSON cgm glucose

    # invoke the report to create glucose.json
    openaps report invoke glucose.json

    # invoke the report to create pump-history.json
    openaps report invoke pump-history.json

  All commands support tab completion, and -h help options to help
  explore the live help system.
```

#### added nightscout env
ENABLE ++ openaps pump
DEVICESTATUS_ADVANCED
PUMP_FIELDS
NIGHTSCOUT_HOST=https://nightscout-lp.herokuapp.com; export NIGHTSCOUT_HOST
API_SECRET=<...>; export API_SECRET

#### openaps !!!
```
curl -s https://raw.githubusercontent.com/openaps/docs/master/scripts/quick-packages.sh | bash -
...
openaps installed
openaps 0.1.5
```

#### update raspbian
```
sudo apt-get update && sudo apt-get -y upgrade
...
E: Unable to fetch some archives, maybe run apt-get update or try with --fix-missing?
```
second attempt did not return any errors.
```
sudo apt-get update && sudo apt-get -y upgrade
```

#### configured and installed watchdog
```
pi@openaps-lp:~ $ sudo modprobe bcm2708_wdog
pi@openaps-lp:~ $ sudo bash -c 'echo "bcm2708_wdog" >> /etc/modules'
pi@openaps-lp:~ $ cat /etc/modules
# /etc/modules: kernel modules to load at boot time.
#
# This file contains the names of kernel modules that should be loaded
# at boot time, one per line. Lines beginning with "#" are ignored.

i2c-dev
bcm2708_wdog
pi@openaps-lp:~ $ sudo apt-get install watchdog
Reading package lists... Done
Building dependency tree       
Reading state information... Done
The following NEW packages will be installed:
  watchdog
0 upgraded, 1 newly installed, 0 to remove and 117 not upgraded.
Need to get 78.1 kB of archives.
After this operation, 179 kB of additional disk space will be used.
Get:1 http://mirrordirector.raspbian.org/raspbian/ jessie/main watchdog armhf 5.14-3 [78.1 kB]
Fetched 78.1 kB in 1s (57.5 kB/s)
Preconfiguring packages ...
Selecting previously unselected package watchdog.
(Reading database ... 130005 files and directories currently installed.)
Preparing to unpack .../watchdog_5.14-3_armhf.deb ...
Unpacking watchdog (5.14-3) ...
Processing triggers for systemd (215-17+deb8u3) ...
Processing triggers for man-db (2.7.0.2-5) ...
Setting up watchdog (5.14-3) ...
/run/udev or .udevdb or .udev presence implies active udev.  Aborting MAKEDEV invocation.
update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults
Processing triggers for systemd (215-17+deb8u3) ...
pi@openaps-lp:~ $ sudo update-rc.d watchdog defaults
pi@openaps-lp:~ $ sudo nano /etc/watchdog.conf
pi@openaps-lp:~ $ sudo service watchdog start
```

#### device configuration
* updated RPi password for user pi
* RPi device hostname: openaps-lp
* Raspbian Jessie 8.0
* `ssh pi@openaps-lp.local`
* wifi ssids configured: home, coworking, & nexus 5
* bluetooth low energy. Connection attempted with nexus 5. Need to test again.
```
pi@openaps-lp:~ $ sudo bluetoothctl
[bluetooth]# power on
No default controller available
[bluetooth]# discoverable on
No default controller available
[bluetooth]# agent on
Agent registered
[bluetooth]# default-agent
Default agent request successful
[bluetooth]# 
[bluetooth]# exit
Agent unregistered
```


* Need to pull data from nightscout
https://github.com/openaps/docs/blob/master/docs/docs/walkthrough/phase-2/using-openaps-tools.md#pulling-blood-glucose-levels-from-nightscout

* Received pump and carelink
* Created project log (this page)

### June 13 and before
Implemented:
* NightScout on Heroku
* IfThisThenThat SMS messages
* Uptimerobot nightscout ping
* Project goals doc and planning site