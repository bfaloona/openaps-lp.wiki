## October 16
* Continuing install instructions: https://github.com/oskarpearson/mmeowlink/wiki/Prepare-the-Edison-for-OpenAPS
* Setup baseline config
  * Fixed `/etc/network/interfaces` , caused by serial/screen issues corrupting files in nano.
  * Finished [setup](https://github.com/oskarpearson/mmeowlink/wiki/Prepare-the-Edison-for-OpenAPS#install-packages-ssh-keys-and-other-settings)
* Install OpenAPS
  * http://openaps.readthedocs.io/en/latest/docs/walkthrough/phase-2/oref0-setup.html
```
oref0@0.2.0 /usr/local/lib/node_modules/oref0
├── timezone@0.0.47
├── yargs@4.3.2 (decamelize@1.2.0, camelcase@2.1.1, y18n@3.2.1, window-size@0.2.0, require-main-filename@1.0.1, lodash.assign@4.2.0, yargs-parser@2.4.1, cliui@3.2.0, string-width@1.0.2, os-locale@1.4.0, pkg-conf@1.1.3, read-pkg-up@1.0.1)
└── share2nightscout-bridge@0.1.5 (request@2.53.0)
openaps installed
openaps 0.1.5
```

* Run oref0-setup.sh
```
What would you like to call your loop directory? [myopenaps] openaps-lp-ed
Ok, openaps-lp-ed it is.
What is your pump serial number? 123456
Ok, 123456 it is.
What kind of CGM are you using? (i.e. G4, shareble, G5, MDT) shareable
Ok, shareable it is.
Are you using mmeowlink? If not, press enter. If so, what TTY port (i.e. /dev/ttySOMETHING)? /dev/ttyACM0
Ok, TTY /dev/ttyACM0 it is.
Are you using Nightscout? If not, press enter.
If so, what is your Nightscout host? (i.e. https://mynightscout.azurewebsites.net)? https://nightscout-lp.herokuapp.com/
Ok, https://nightscout-lp.herokuapp.com/ it is.
And what is your Nightscout api secret (i.e. myplaintextsecret)? ABC123
Ok, ABC123 it is.
Do you need any advanced features? y/[N] y
Enable automatic sensitivity adjustment? y/[N] y
Enable advanced meal assist? y/[N] y
Setting up oref0 in /home/edison/openaps-lp-ed for pump 762459 with shareable CGM, 
NS host https://nightscout-lp.herokuapp.com/, TTY /dev/ttyACM0, advanced features  autosens  meal 
Continue? y/[N] y
Checking /home/edison/openaps-lp-ed: Initialized empty Git repository in /home/edison/openaps-lp-ed/.git/
[master (root-commit) b198bb0] initializing openaps 0.1.5
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 openaps.ini
/home/edison/openaps-lp-ed initialized
/home/edison/src/oref0/ already exists; pulling latest
Already up-to-date.
Checking oref0 installation
Installing latest oref0 dev

> oref0@0.2.0 global-install /home/edison/src/oref0
> npm install && sudo npm install -g && sudo npm link && sudo npm link oref0

```

* Backup Edison
```
mkdir -p /media/usbdrive
mount /dev/sda1 /media/usbdrive
dd bs=4M if=/dev/mmcblk0 | gzip > /media/usbdrive/2016Oct16-openaps-lp-edison.gz
```

* Review startup messages
```
[FAILED] Failed to start Hostname Service.
See 'systemctl status systemd-hostnamed.service' for details.
```
* Flash 3 edisons
* Improve screen on Mac with this addition to `~/.screenrc`
```
# Enable mouse scrolling and scroll bar history scrolling
termcapinfo xterm* ti@:te@
```

## October 15 - Edison Rebuild
> Edison was bricked (?) in Sept by some unknown event

* Install instructions: https://github.com/oskarpearson/mmeowlink/wiki/Prepare-the-Edison-for-OpenAPS
  * https://software.intel.com/en-us/node/637974#manual-flash-process
  * Solution:
    * Mac to Edison console
    * Pi3 console GPIO to Mac USB
    * Edison OTG to Pi3 USB
* jubilinux installed!

## September 20
* Reboot daily at 6pm: `0 18 * * * /sbin/shutdown -r +5`
* Several issues occurring that render the edison useless
  * `openaps pump-loop` now waits a minute after an error. It was erroring out 3 times a minute.
  * network constantly dropping `avahi-daemon:  Withdrawing address record for ...`
  * TI Stick device disappears!
    * workaround is to reboot 😦 
    * pump-loop fails (slilently 😠) with: `serial.serialutil.SerialException: [Errno 2] could not open port /dev/ttyACM0: [Errno 2] No such file or directory: '/dev/ttyACM0'`

## September 11
* Remote access
  * Weaved beta installer fails because `systemd` init software is not installed. https://developer.weaved.com/portal/members/edison.php
  * SSH Tunneling
    * On edison: https://yaler.net/intel-edison
    * On client: https://yaler.net/ssh
  * BLOCKED 😦 

* Battery level
  * Compiled voltage binary to `bin/voltage` (https://github.com/cjo20/EdisonVoltage)
  * Add a `sudo crontab -e` of `*/3 * * * * /home/edison/openaps-lp3/bin/voltage json batteryVoltage battery > /home/edison/openaps-lp3/monitor/uploader.json`
  * Add `--uploader uploader.json` to `ns-status` command.
```
edison@openaps-lp-edison:~/openaps-lp3$ openaps alias show format-ns-status
format-ns-status ! bash -c "ns-status monitor/clock-zoned.json monitor/iob.json enact/suggested.json enact/enacted.json monitor/battery.json monitor/reservoir.json monitor/status.json --uploader monitor/uploader.json > upload/ns-status.json"
```

*  Pebble
```
edison@openaps-lp-edison:~/openaps-lp3$ oref0 pebble monitor/glucose.json monitor/iob.json settings/basal_profile.json monitor/temp_basal.json enact/suggested.json enact/enacted.json monitor/meal.json 
{"content":"137+14 16:07\n0.3U->190-190\nTmp: 29m@2.0 at 16:08\nReq: 30m@2.5U\nCOB: 0, Dev: 79, BGI: -4, ISF: 80, Target: 120; Eventual BG 190 >= 120, temp 2.025<2.5U/hr\nSched: 0.75U/hr\nmealCOB: 0g\nopenaps-lp-edison\n","refresh_frequency":1}
```
## September 10
* DHCP missing from /etc/network/interfaces.
  * Device accepted ssh connections but could not ping dns or ip addresses at boot!
```
# temporary solution:
sudo dhclient -r wlan0
sudo dhclient wlan0
# root cause: this was missing from /etc/network/interfaces
iface default inet dhcp
```

* Flash backup TI Stick
  * https://github.com/oskarpearson/mmeowlink/wiki/TI-USB-stick
  * Got stuck because I had not powered the TI Stick via USB. Once I did that the CC Debugger went green and could see the TI Stick. However, the erase step failed. SUCCESS when I switched TI Stick to new USB port power source.

* Expanded battery
  * Wired a [Tenergy Li-Ion 2600mAh Flat Top](https://www.amazon.com/Tenergy-Cylindrical-2600mAh-Rechargeable-Battery/product-reviews/B001JDRPXM/ref=pd_lpo_23_lp_cr_1?ie=UTF8&refRID=RY0ZWZYYM56TH6ZH7S48) to the Sparkfun Battery Block

* SSH Tunneling

## September 9
```
edison@openaps-lp-edison:~$ df -h
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        1.4G  1.1G  287M  79% /
devtmpfs         480M     0  480M   0% /dev
tmpfs             97M  320K   96M   1% /run
tmpfs            5.0M     0  5.0M   0% /run/lock
tmpfs            193M     0  193M   0% /run/shm
tmpfs            481M     0  481M   0% /tmp
/dev/mmcblk0p7    32M  5.3M   27M  17% /boot
/dev/mmcblk0p10  1.3G   23M  1.3G   2% /home
```
* Backup - https://github.com/oskarpearson/mmeowlink/wiki/Backing-up-and-cloning-your-OpenAPS-Edison
  * SUCCESS! `dd bs=4M if=/dev/mmcblk0 | gzip > /media/usbdrive/IMAGE_NAME.gz`
  * Need to test Flash / Restore
* Installed watchdog
* Install OLED block and drivers
  * Ug, looks tedious

## September 8
* Weaved won't work on the edison. :cry:
* Plugging the battery board to the base board, ACTUAL 🔌 😨 🔥 SPARKS flew into the air. I gather the electrical tape protecting the known short risk (described on the sparkfun base block product page) was not sufficient. Edison now working fine.
* Install papertrail log file monitoring
  * Don't watch syslog, just /var/log/openaps/loop.log
  * download and `dpkg` install https://github.com/papertrail/remote_syslog2/releases/download/v0.18/remote-syslog2_0.18_i386.deb
  * configure `log_files.yml` per https://github.com/papertrail/remote_syslog2/blob/master/examples/log_files.yml.example
```
edison@openaps-lp-edison:~$ sudo mkdir /var/log/openaps
edison@openaps-lp-edison:~$ sudo nano /etc/log_files.yml 
edison@openaps-lp-edison:~$ cat /etc/log_files.yml 
files:
  - /var/log/openaps/loop.log
destination:
  host: logs4.papertrailapp.com:39632
  port: 39632
  protocol: tls
exclude_patterns:
  - don't log on me
```
  * add line: `*.*          @logs4.papertrailapp.com:39632` to `/etc/rsyslog.conf`
  * RESULTS: 
    * 👍 syslog messages are being sent to papertrail site, but
    * 👎 `/var/log/openaps/loop.log` are not being sent
* Configure WIFI networks
  * http://www.algissalys.com/how-to/how-to-raspberry-pi-multiple-wifi-setup-through-the-command-line
* Reinstall (was missing openaps-contrib)
```
sudo pip install -U openaps openaps-contrib
sudo npm install -g git://github.com/openaps/oref0.git'#dev'
sudo pip install -U git+git://github.com/oskarpearson/mmeowlink.git 
sudo apt-get install nodejs-legacy npm
```
### Success!
* Loop started working as soon as I enabled cron jobs!! :joy:


## September 7
* Updated `/etc/network/interfaces`, `/etc/hostname`, and `/etc/hosts`
* Connections available:
  * `sudo screen /dev/tty.usbserial-DN018S8D 115200` Using Mac OS X via console cable
  * `ssh edison@openaps-lp-edison.local` Using local internet connection
* Setup continues:
```
dpkg -P nodejs nodejs-dev
apt-get update && apt-get -y dist-upgrade && apt-get -y autoremove
apt-get install -y sudo strace tcpdump screen acpid
adduser edison sudo
adduser edison dialout
```
* `reboot` and continue:
```
sudo -i
sed -i 's/wheezy/jessie/g' /etc/apt/sources.list
rm -f /etc/apt/sources.list.d/nodesource.list

sudo apt-get update
sudo apt-get -y install apt dpkg aptitude
  - Yes to restart services if it asks you
sudo apt-get -y upgrade
  # ERROR I was prompted to run: sudo apt-get update --fix-missing
  # then I reran: sudo apt-get -y upgrade
  # SUCCESS
sudo apt-get -y autoremove
sudo apt-get clean   # equivalent to 'rm -f /var/cache/apt/archives/*.deb'
sudo dpkg-reconfigure tzdata
sudo reboot
```
* Install openaps, etc
```
sudo apt-get install python-pip python-setuptools
sudo apt-get install npm
sudo npm install -g git://github.com/openaps/oref0.git#dev
git clone https://github.com/bfaloona/openaps-lp3.git
```
  * https://github.com/oskarpearson/mmeowlink/wiki/Installing-MMeowlink
```
cd ~/src
git clone https://github.com/oskarpearson/mmeowlink.git
cd mmeowlink && git checkout master
sudo pip install -e .
```
## September 6
* Attempting to connect Mac OS X to edison console
  * Installed Mac OS X 10.9+ version of FTDI drivers from http://www.ftdichip.com/Drivers/VCP.htm
  * `sudo screen /dev/tty.usbserial-DN018S8D` returns a blank console without a prompt. Pressing enter a few times, as suggested, does not display login prompt. 
  * SOLVED: [This discussion](https://communities.intel.com/thread/55881) said to use 115200 for the baud rate. This worked: `sudo screen /dev/tty.usbserial-DN018S8D 115200`
* From PiZero, attempting to run `toFlash/flashall.sh`
  * https://software.intel.com/en-us/flashing-firmware-on-your-intel-edison-board-mac-os-x
  * Success!
```
pi@openaps-lp:~/toFlash $ sudo ./flashall.sh
Using U-Boot target: edison-blankcdc
Now waiting for dfu device 8087:0a99
Please plug and reboot the board
Flashing IFWI
Download	[=========================] 100%      4194304 bytes
Download	[=========================] 100%      4194304 bytes
Flashing U-Boot
Download	[=========================] 100%       245760 bytes
Flashing U-Boot Environment
Download	[=========================] 100%        65536 bytes
Flashing U-Boot Environment Backup
Download	[=========================] 100%        65536 bytes
Rebooting to apply partition changes
Now waiting for dfu device 8087:0a99
Flashing boot partition (kernel)
Download	[=========================] 100%      5980160 bytes
Flashing rootfs, (it can take up to 10 minutes... Please be patient)
Download	[=========================] 100%   1610612736 bytes
Rebooting
U-boot & Kernel System Flash Success...
Your board needs to reboot to complete the flashing procedure, please do not unplug it for 2 minutes.
```
