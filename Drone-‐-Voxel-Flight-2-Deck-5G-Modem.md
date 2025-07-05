# Overview

#Usefull commands:
```
#Enable /dev/ttyUSB0 and /dev/ttyUSB1
echo 1199 90e3 > /sys/bus/usb-serial/drivers/option1/new_id

#Password check:
at!usbcomp?
ERROR
at!entercnd="A710"
OK
at!usbcomp?
Config Index: 1

```


# Documentation 


https://www.modalai.com/products/voxl-2-flight-deck?variant=40503626006579

HW Documentation: This one seems like a good start. 
https://beta-docs.modalai.com/voxl2-flight-deck-userguide/

# Part 1 Hacking In.

These are my setup steps I'll write them as I go through things. 

## Power

There is a 120VAC adapater to Yellow 12V. it looks like it's a drop in replacement for a battery! Looks great. I don't want to play with batteries to setup the 5G modem. Let's plug it in!

.. Waiting... waiting... 

oo0o0o after about 10s the system lights up! 
<img width="900" alt="image" src="https://github.com/user-attachments/assets/573a8d03-3efd-4e79-88ea-738f522787e1" />
green lights and Blinky blues. 
Okay!

# software

it says to run `adb shell` I guess the hat runs android OS. 

```bash
eric@M70q:~$ adb devices
* daemon not running; starting now at tcp:5037
* daemon started successfully
List of devices attached
573b50ef	no permissions (user in plugdev group; are your udev rules wrong?); see [http://developer.android.com/tools/device.html]


# and ...
eric@M70q:~$ adb shell
error: insufficient permissions for device: user in plugdev group; are your udev rules wrong?
See [http://developer.android.com/tools/device.html] for more information
```

hmmmm

some google-fu  https://askubuntu.com/questions/1033017/adbcommandrejectedexception-insufficient-permissions-for-device-user-in-plugde
says to do this:
```
Adding a file /etc/udev/rules.d/51-android.rules

SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="d002", MODE="0660", 
GROUP="plugdev", SYMLINK+="android%n"
(lsusb → 18d1:d002)

And plugging in and out did the work for me. Now, the device is in the plugdev group.
```

so lets do that:
```
eric@M70q:~$ lsusb 
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 004: ID 2500:0020 Ettus Research LLC USRP B210
Bus 001 Device 003: ID 1dd2:2443 Leo Bodnar Electronics Ltd LBE-1420 GPS Locked Clock Source
Bus 001 Device 007: ID 05c6:901d Qualcomm, Inc. KONA-QRD _SN:5DE1F722
Bus 001 Device 002: ID 2500:0021 Ettus Research LLC USRP B200-mini
Bus 001 Device 005: ID 8087:0aaa Intel Corp. Bluetooth 9460/9560 Jefferson Peak (JfP)
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
so our device is this Qualcomm, Inc. 

`sudo vi /etc/udev/rules.d/51-android.rules`
```
eric@M70q:~$ cat /etc/udev/rules.d/51-android.rules 
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", ATTR{idProduct}=="901d", MODE="0660",
GROUP="plugdev", SYMLINK+="android%n"
```
and we made that `901d` due to the device id from the `lsusb`

and unplug and replug in the device?

```
eric@M70q:~$ adb devices
List of devices attached
573b50ef	device


# .... oh ???


eric@M70q:~$ adb shell

                                                         ▂▂▂▂▂▂▂▂▂▂▂▂▂            
                                                    ▂▄▆▆██▛▀▀▀▀▀▀▀▀▜████▆▆▄▂      
 ███╗   ███╗ ██████╗ ██████╗  █████╗ ██╗         ▗▆████▀▔             ▔▔▀▀▀▀▚▄    
 ████╗ ████║██╔═══██╗██╔══██╗██╔══██╗██║       ▗▟████▀     ▗██▖    ▐█   ▝▀▆▄▄▄    
 ██╔████╔██║██║   ██║██║  ██║███████║██║      ▟████▀      ▗█▘▝█▖   ▐█       ▜█▀█▄ 
 ██║╚██╔╝██║██║   ██║██║  ██║██╔══██║██║      █▌ ▐█▌     ▗█▘  ▝█▖  ▐█       ▐▄ ▄█ 
 ██║ ╚═╝ ██║╚██████╔╝██████╔╝██║  ██║███████╗  ▀████    ▗█▘    ▝█▖ ▐█     ▂▄███▀  
 ╚═╝     ╚═╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝    ▀▀██▄▄                ▂▆███▀     
                                                     ▀▀██▄▄ ▀▀▆▄▄▄▄▆██▀▀▀▘        


--------------------------------------------------------------------------------
system-image: 1.7.4-M0054-14.1a-perf
kernel:       #1 SMP PREEMPT Fri Feb 9 21:59:24 UTC 2024 4.19.125
--------------------------------------------------------------------------------
hw platform:  M0054
mach.var:     1.0
--------------------------------------------------------------------------------
voxl-suite:   1.1.3-1
--------------------------------------------------------------------------------
no current network connection
--------------------------------------------------------------------------------


```

HUZZAH!

# Part 2 WE'RE IN.

okay.. there wasn't a SIM card in there... lets put in a SIM card we know works.  

Follow the HW instructions. Take the top hat off. the SIM card goes under. There are 4 corner screws that need to come off to get under the 5G modem and plug in the SIM card. Put the SIM card in there. 

realize there no antenna connected. struggle for 10 mins trying to put an antenna on. Be VERY gentle firm. It's a use your nail sorta thing to get the MH4 style connector on. 

SIM card. Check. 
1 antenna connected.  Check. 

Insert 12V plug. Fire it back on. 


Turn on 5G.... 

``` 
voxl2:/$ voxl-configure-modem 
Starting interactive mode
 
What type of modem are you using?

1) v2	      3) dtc	    5) quectel
2) microhard  4) doodle	    6) em9191
#? 6
 
Are you attempting to connect to ModalLink? (not common)
1) yes
2) no
#? 2
 
Which APN is correct for your SIM card?

AT&T - IoT device - APN: m2m.com.attz
AT&T - Laptop or Tablet - APN: broadband
AT&T - Smartphone - APN: phone
T-Mobile - APN: fast.t-mobile.com
Verizon - APN: vzwinternet
Google Fi - APN: h2g2

1) m2m.com.attz	      4) fast.t-mobile.com  7) Custom
2) broadband	      5) vzwinternet
3) phone	      6) googlefi
#? 7
Please enter a custom APN
internet
 
Select modem region:
1) Americas
2) Europe/Middle-East/Asia
#? 1

qrb5165 based device detected
reloading systemd services
enabling voxl-modem systemd service
Created symlink /etc/systemd/system/multi-user.target.wants/voxl-modem.service → /etc/systemd/system/voxl-modem.service.
starting voxl-modem systemd service
DONE configuring voxl-modem
```

wait for 1 min.. nothing.. power cycle....

nothing... 

notice that there are connections on the bottom of the board. maybe the screw need to be on ignorer to seat those connections. 
power on board while pushing down to seat the connection. 

``` 
eric@M70q:~$ adb shell

                                                         ▂▂▂▂▂▂▂▂▂▂▂▂▂            
                                                    ▂▄▆▆██▛▀▀▀▀▀▀▀▀▜████▆▆▄▂      
 ███╗   ███╗ ██████╗ ██████╗  █████╗ ██╗         ▗▆████▀▔             ▔▔▀▀▀▀▚▄    
 ████╗ ████║██╔═══██╗██╔══██╗██╔══██╗██║       ▗▟████▀     ▗██▖    ▐█   ▝▀▆▄▄▄    
 ██╔████╔██║██║   ██║██║  ██║███████║██║      ▟████▀      ▗█▘▝█▖   ▐█       ▜█▀█▄ 
 ██║╚██╔╝██║██║   ██║██║  ██║██╔══██║██║      █▌ ▐█▌     ▗█▘  ▝█▖  ▐█       ▐▄ ▄█ 
 ██║ ╚═╝ ██║╚██████╔╝██████╔╝██║  ██║███████╗  ▀████    ▗█▘    ▝█▖ ▐█     ▂▄███▀  
 ╚═╝     ╚═╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝    ▀▀██▄▄                ▂▆███▀     
                                                     ▀▀██▄▄ ▀▀▆▄▄▄▄▆██▀▀▀▘        


--------------------------------------------------------------------------------
system-image: 1.7.4-M0054-14.1a-perf
kernel:       #1 SMP PREEMPT Fri Feb 9 21:59:24 UTC 2024 4.19.125
--------------------------------------------------------------------------------
hw platform:  M0054
mach.var:     1.0
--------------------------------------------------------------------------------
voxl-suite:   1.1.3-1
--------------------------------------------------------------------------------
current IP:   wlan0: 192.168.8.1
--------------------------------------------------------------------------------

```
oh snap. wlan0 is now up... okay. so the screws need to be on... welp.. there are no threads for the screws... 

let me dig around and see if I have something.... 
found me some pi hat stand offs... seems to be pretty okay  

Okay so the wlan0 is getting there... and its reading the Sierra wireless modem... 

reading the side `vol-configure-modem` is what we want... and v2 is the EM9291 which is the Sierra wireless card we have...

```
voxl2:/$ voxl-configure-modem 
Starting interactive mode
 
What type of modem are you using?

1) v2	      3) dtc	    5) quectel
2) microhard  4) doodle	    6) em9191
#? 1
 
Are you attempting to connect to ModalLink? (not common)
1) yes
2) no
#? 2
 
Which APN is correct for your SIM card?

AT&T - IoT device - APN: m2m.com.attz
AT&T - Laptop or Tablet - APN: broadband
AT&T - Smartphone - APN: phone
T-Mobile - APN: fast.t-mobile.com
Verizon - APN: vzwinternet
Google Fi - APN: h2g2

1) m2m.com.attz	      4) fast.t-mobile.com  7) Custom
2) broadband	      5) vzwinternet
3) phone	      6) googlefi
#? 7
Please enter a custom APN
internet
 
Select modem region:
1) Americas
2) Europe/Middle-East/Asia
#? 2

Waiting for ttyUSB2...
```
and it gets stuck here... hmmmm
missing a HW connection? 

# 2025-06-24

was able to press things down... the voxl-modem-start didn't work. 
more reading on their website... go nowhere... 
more reading... 

updated the SDK from 1.1.x to 1.8 and SDK from 1.3 to 1.45 so something... 
```
Last login: Tue Jun 24 23:41:11 2025 from 10.1.0.5
eric@M70q:~$ adb shell

                                                         ▂▂▂▂▂▂▂▂▂▂▂▂▂          
                                                    ▂▄▆▆██▛▀▀▀▀▀▀▀▀▜████▆▆▄▂    
 ███╗   ███╗ ██████╗ ██████╗  █████╗ ██╗         ▗▆████▀▔             ▔▔▀▀▀▀▚▄  
 ████╗ ████║██╔═══██╗██╔══██╗██╔══██╗██║       ▗▟████▀     ▗██▖    ▐█   ▝▀▆▄▄▄  
 ██╔████╔██║██║   ██║██║  ██║███████║██║      ▟████▀      ▗█▘▝█▖   ▐█       ▜█▀█
 ██║╚██╔╝██║██║   ██║██║  ██║██╔══██║██║      █▌ ▐█▌     ▗█▘  ▝█▖  ▐█       ▐▄ ▄
 ██║ ╚═╝ ██║╚██████╔╝██████╔╝██║  ██║███████╗  ▀████    ▗█▘    ▝█▖ ▐█     ▂▄███▀
 ╚═╝     ╚═╝ ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝    ▀▀██▄▄                ▂▆███▀   
                                                     ▀▀██▄▄ ▀▀▆▄▄▄▄▆██▀▀▀▘      


────────────────────────────────────────────────────────────────────────────────
system-image: 1.8.04-M0054-14.1a-perf
kernel:       #1 SMP PREEMPT Mon Mar 24 21:47:11 UTC 2025 4.19.125
────────────────────────────────────────────────────────────────────────────────
hw platform:  M0054
mach.var:     1.0.0
SKU:          MRB-D0006-4-V2-C11
────────────────────────────────────────────────────────────────────────────────
voxl-suite:   1.4.5
────────────────────────────────────────────────────────────────────────────────
current IP:   wlan0: 192.168.0.113
────────────────────────────────────────────────────────────────────────────────
```


reading this we finally get into the modem... so now have to figure out what the modem is or isn't doing. 
https://forum.modalai.com/topic/3738/monitor-sierra-wireless-5g-signal/3?lang=en-US
                                                                                         

```
OK
AT!IMAGE?
TYPE SLOT STATUS LRU FAILURES UNIQUE_ID   BUILD_ID
FW   1    GOOD   1   0 0      ?_?         02.13.08.00_?
FW   2    EMPTY  0   0 0                  
FW   3    EMPTY  0   0 0                  
Max FW images: 3
Active FW image is at slot 1

TYPE SLOT STATUS LRU FAILURES UNIQUE_ID   BUILD_ID
PRI  FF   GOOD   0   0 0      030.047_000 02.13.08.00_GENERIC
Max PRI images: 50
```
LOVE LOVE LOVE to see generic here. 
this means we can use test networks...hopefully.... 

# 20250627

ew... passwords:
https://forum.sierrawireless.com/t/em9191-at-password-not-working/27219

```
voxl2:/$ echo 1199 90e3 > /sys/bus/usb-serial/drivers/option1/new_id  
voxl2:/$ tio /dev/ttyUSB0
[tio 16:47:20] tio v1.29
[tio 16:47:20] Press ctrl-t q to quit
[tio 16:47:20] Connected
at
OK
aat
OK
at!usbcomp?
ERROR
at!entercnd="A710"
OK
at!usbcomp?
Config Index: 1
Config Type:  4 (MBIM V2)
Interface bitmask: 00001009 (diag,modem,mbim) 

OK
```

okay... so maybe this will fix things. 

so the Sierra wireless kinda assumes you know the "generic" at commands that apply to all sims...
Well I DONT, so thanks. these are commands that don't start with "AT!" SO...

Let's read this, at least there is documentation on the generic stuff here that we should be able to use. 
https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC25EC21_AT_Commands_Manual_V1.2.pdf

```
AT+CIMI
001010123456789
```
OH?! This is good. The sim imsi is being read!
```
AT+CCID
+CCID: 8949440000001380813
```
this might be a problem because... 
```
AT!IMSIM?
!IMSIM: 

configuration: GENERIC_030.047_000, Firmware: 02.13.08.00, count: 6
  Type    Key    Rank    SubPri    Source
  IIN   89*****    0       0        PRI 
  IIN   89****     0       0        PRI 
  IIN   89***      0       0        PRI 
  IIN   89**       0       0        PRI 
  PLMN  ***:**     0       0        PRI 
  PLMN  ***:***    0       0        PRI 
```
^^^ Prob need to fix this. Or fix the CCID.  

<img width="2161" alt="image" src="https://github.com/user-attachments/assets/dbcbf318-0c6e-4f65-9724-9d3fd969e572" />

okay its attaching now... but not staying "on" need to investigate more. but getting closer! this is a big step. 

might be IMS?


#2025-07-05

lets look at the pcaps of the NGAP. ...
<img width="1448" alt="image" src="https://github.com/user-attachments/assets/63fbaa35-4348-403d-91e6-315add373d24" />

green is UL and red is DL. so the UEConectectRelease Request is on the UL. Therefore it is coming from the UE... the UE is unhappy about something and not trying to stay connected.... 

When this happens its looking for a service some way or another... 
sometimes this is IMS.. or the APN... or something similar. 

Its prob the APN... but might be IMS... IMS is usually something AFTER the initial APN is applied. 

for IMS... 
<img width="573" alt="image" src="https://github.com/user-attachments/assets/d1eb1bff-543c-4a89-9a26-2be2dfe05e8d" />

for APN
<img width="913" alt="image" src="https://github.com/user-attachments/assets/fc10949c-4392-4a06-a9b5-5d8a3e012d6f" />
```
OK
AT!GPSLBSAPN?
ERROR
at!entercnd="A710"
OK
AT!GPSLBSAPN?
Empty

OK
```
oh... empty APN... tisk tisk tisk... rookie over here... 

```AT!GPSLBSAPN=?
!GPSLBSAPN: <operation>[,<ratmask>[,<IP Type>,<APN>]]
<operation>: 1 - Add, all parameters must be present
             2 - Delete, only <rat> is required
             3 - Delete All, no other parameters required
<ratmask>: 0x01 - CDMA
           0x02 - HDR
           0x04 - GSM
           0x08 - WCDMA
           0x10 - LTE
<IP Type>: IPV4, IPV6, IPV4V6
<APN>: Quoted APN String

OK
AT!GPSLBSAPN=1,0x10,IPV4,internet
ERROR
at!entercnd="A710"
OK
AT!GPSLBSAPN=1,0x10,IPV4,internet
ERROR
AT!GPSLBSAPN=1,0x10,"IPV4","internet"
OK
AT!GPSLBSAPN?
 0x10,   IPV4, "internet" 

OK
AT!GPSLBSAPN=?
!GPSLBSAPN: <operation>[,<ratmask>[,<IP Type>,<APN>]]
<operation>: 1 - Add, all parameters must be present
             2 - Delete, only <rat> is required
             3 - Delete All, no other parameters required
<ratmask>: 0x01 - CDMA
           0x02 - HDR
           0x04 - GSM
           0x08 - WCDMA
           0x10 - LTE
<IP Type>: IPV4, IPV6, IPV4V6
<APN>: Quoted APN String

OK
AT!GPSLBSAPN=1,0x10,IPV4,internet
ERROR
at!entercnd="A710"
OK
AT!GPSLBSAPN=1,0x10,IPV4,internet
ERROR
AT!GPSLBSAPN=1,0x10,"IPV4","internet"
OK
AT!GPSLBSAPN?
 0x10,   IPV4, "internet" 

OKAT!GPSLBSAPN=?
!GPSLBSAPN: <operation>[,<ratmask>[,<IP Type>,<APN>]]
<operation>: 1 - Add, all parameters must be present
             2 - Delete, only <rat> is required
             3 - Delete All, no other parameters required
<ratmask>: 0x01 - CDMA
           0x02 - HDR
           0x04 - GSM
           0x08 - WCDMA
           0x10 - LTE
<IP Type>: IPV4, IPV6, IPV4V6
<APN>: Quoted APN String

OK
AT!GPSLBSAPN=1,0x10,IPV4,internet
ERROR
at!entercnd="A710"
OK
AT!GPSLBSAPN=1,0x10,"IPV4","internet"
OK
AT!GPSLBSAPN?
 0x10,   IPV4, "internet" 

OK
```
hmmm promising...hopefully 0x10 LTE is the same for NR. 
<img width="980" alt="image" src="https://github.com/user-attachments/assets/9842d50a-9cf7-4ff3-8cc4-8e5138cdbb5e" />

BAH!
<img width="880" alt="image" src="https://github.com/user-attachments/assets/f22c6628-6ea7-4a4a-9448-f763940e0dcd" />

GAH! `APN=srsRAN`?! ugh.. 

<img width="251" alt="image" src="https://github.com/user-attachments/assets/e92567d9-31df-4586-a7a3-e625513d5036" />

`APN=internet` ??

check if it was the IPV4 vs IPV4V6 that in the open5gs webgui
```
AT!GPSLBSAPN=3
OK
AT!GPSLBSAPN=?
!GPSLBSAPN: <operation>[,<ratmask>[,<IP Type>,<APN>]]
<operation>: 1 - Add, all parameters must be present
             2 - Delete, only <rat> is required
             3 - Delete All, no other parameters required
<ratmask>: 0x01 - CDMA
           0x02 - HDR
           0x04 - GSM
           0x08 - WCDMA
           0x10 - LTE
<IP Type>: IPV4, IPV6, IPV4V6
<APN>: Quoted APN String

OK
AT!GPSLBSAPN=1,0x10,"IPV4V6","internet"
OK
AT!GPSLBSAPN?
 0x10, IPV4V6, "internet" 

OK
```

`=3` deletes all the APNs..

<img width="879" alt="image" src="https://github.com/user-attachments/assets/0643ef0b-7c11-4276-913d-81cb5b510918" />

![image](https://github.com/user-attachments/assets/94c28eac-52c2-4a40-99fe-d7c5855d028a)

... 
<img width="619" alt="image" src="https://github.com/user-attachments/assets/025e4171-1552-42c1-a18f-4115d639d897" />
??
```
at+cgdcont?
+CGDCONT: 1,"IPV4V6","","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0
+CGDCONT: 2,"IPV4V6","ims","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0

OK
```
so... the APN isn't set? ya that GPS thing is weird... 

so more "generic" apn commands. 
```
AT+CGDCONT=1,"IPV4V6","internet"
OK
at+cgdcont?
+CGDCONT: 1,"IPV4V6","internet","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0
+CGDCONT: 2,"IPV4V6","ims","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0

OK
```
<img width="857" alt="image" src="https://github.com/user-attachments/assets/c474068c-5870-4dad-88b0-5899ce293018" />

... -__-

back to this:
https://sixfab.com/wp-content/uploads/2018/09/Quectel_EC25EC21_AT_Commands_Manual_V1.2.pdf

what is `AT+CGATT`?

<img width="812" alt="image" src="https://github.com/user-attachments/assets/76707045-27cf-4eb5-b866-3cb0d1fd5254" />

```
OK
AT+CGATT=1
OK
AT+CGATT=0
OK
AT+CGATT=1
OK
```
<img width="977" alt="image" src="https://github.com/user-attachments/assets/eda52ca7-f545-4f5f-be8a-22da563955c2" />


that made it RACH again? okay... 
something....

<img width="1005" alt="image" src="https://github.com/user-attachments/assets/30e871dc-520c-4c58-afdf-5960bcce2303" />

was this it the whole time?
so how do we make the PDU session?


wait what? 
<img width="1024" alt="image" src="https://github.com/user-attachments/assets/82693e0c-6232-4633-8966-5cc28322245d" />

... idk what I did!?

???
<img width="668" alt="image" src="https://github.com/user-attachments/assets/5f4bfcf4-b2d6-44b7-b76b-c8c1d70eaa6f" />

```
at
OK
AT+CGDCONT?
+CGDCONT: 1,"IPV4V6","internet","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0
+CGDCONT: 2,"IPV4V6","ims","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0

OK
AT+CGACT=1,1
+CME ERROR: unknown
AT+CGPADDR=1
+CGPADDR: 1,"0.0.0.0","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0"

OK
AT+CGDCONT=1,"IP","internet"
OK
AT+CGACT=1,1
+CME ERROR: unknown
AT+CGREG?
+CGREG: 0,0

OK
AT+CGATT=1
OK
AT+CGREG?
+CGREG: 0,0

OK
AT+CGEREP?
+CGEREP: 0,0

OK
AT+CMGL=?
+CMGL: (0-4)

OK
AT+CGDATA=?
+CGDATA: ("PPP")

OK
AT+CGDCONT?
+CGDCONT: 1,"IP","internet","0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0
+CGDCONT: 2,"IPV4V6","ims","0.0.0.0.0.0.0.0.0.0.0.0.0.0.0.0",0,0,0,0,,,,,,,,,"",,,,0

OK
AT+CGREG?
+CGREG: 0,0

OK
```
???

but I can't ping... 
hmmm
so something is happening or needed time... 
its still attached, but there isn't an ip address 10.45.0.5 ?
which is the SIM card. 

so the packets here are the UL measurements reports I had setup.. its keeping the UE attached I think?
<img width="820" alt="image" src="https://github.com/user-attachments/assets/68a3b98a-0eb4-4671-82d0-599c29a3762a" />

at least there is a SRB (Signaling Radio Bearer) being used. 

now to fix the DRB (Data Radio Bearer)
                                                                                                                                                                                                                                                                                                    
```

OK
AT+CGPADDR=1
+CGPADDR: 1,"0.0.0.0"

OK
AT+CGACT=1,1
OK
AT+CGPADDR=1
+CGPADDR: 1,"10.45.0.5"

OK
```
<img width="1619" alt="image" src="https://github.com/user-attachments/assets/47760f76-ce05-423b-b211-938c274361dc" />

AND BOOM WE GOT A PING!!?!?!?!


HUZZAHHHH!
                                                                                                                                                                  