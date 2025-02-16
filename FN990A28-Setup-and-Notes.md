the Telit FN990A28 is a M.2 based 5G modem that can interface with a raspberry pi. 

# References:

M.2 Pi HAT: https://www.waveshare.com/wiki/PCIe_TO_4G/5G_M.2_USB3.2_HAT+#FAQ

Telit FN990A28 Modem: https://www.telit.com/devices/fn990axx/

<img width="1621" alt="image" src="https://github.com/user-attachments/assets/10b05b9e-a45d-411a-8b9a-80633cf58dfe" />

and from Open-Cells:
```bash
Telit FN990A28

M.2	all	41, 78	001/01	OAI/develop	open5GS	
open cells

work well with ModemManager. AT commands are not needed for establishing PDU sessions
```

modem manager: https://ubuntu.com/core/docs/modemmanager/gathering-modem-information

***

# Setup 

Power via USB-C to Computer. (You can bypass the HAT -> PI All together if you want. 
Wait about 1 min for the Modem to boot
Check that the modem is recognized on you linux machine:
```bash
eric@M70q:~$ lsusb
Bus 002 Device 004: ID 2500:0020 Ettus Research LLC USRP B210
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 013: ID 1dd2:2443 Leo Bodnar Electronics Ltd LBE-1420 GPS Locked Clock Source
Bus 001 Device 017: ID 1bc7:1070 Telit Wireless Solutions FN990         #<<<<< THIS GUY RIGHT HERE
Bus 001 Device 006: ID 8087:0aaa Intel Corp. Bluetooth 9460/9560 Jefferson Peak (JfP)
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```


## Setting Up Serial

Not sure why but running as sudo is required for either method.

With Minicom:

<img width="314" alt="image" src="https://github.com/user-attachments/assets/30439c28-bd1e-4b3c-b190-df058740dbda" />

```bash
sudo minicom -D /dev/ttyUSB2
```

With Tio
```bash
eric@M70q:~$ sudo tio /dev/ttyUSB2
[tio 09:53:19] tio v1.32
[tio 09:53:19] Press ctrl-t q to quit
[tio 09:53:19] Connected
at
OK
```

## AT Commands

I don't think CAPITOL commands matter. e.g. `AT` is interpreted the same as `at`

* When no display text of what you are typing. Blindly put in: `ATE1#` and you should be able to `AT` -> `OK` again. 
* Repeat Last command: `a/`
* Read IMSI: `at+cimi` , if no sim is detect returns error: `+CME ERROR: 10`
* Query Sim: `at#qss?` returns `#QSS: 0,0,1` 


## Modem Manager

`sudo apt install modemmanager`

```bash
eric@M70q:~$ mmcli -L
    /org/freedesktop/ModemManager1/Modem/7 [Telit] FN990A28
```
The sim here is in 7 so... 
```bash
eric@M70q:~$ mmcli -m 7
  -----------------------------
  General  |              path: /org/freedesktop/ModemManager1/Modem/7
           |         device id: e2ba8a4d1fbb9ef05a702bd862431f1a04203dd3
  -----------------------------
  Hardware |      manufacturer: Telit
           |             model: FN990A28
           | firmware revision: M0R.000002
           |    carrier config: default
           |      h/w revision: 1.00
           |         supported: gsm-umts, lte, 5gnr
           |           current: gsm-umts, lte, 5gnr
           |      equipment id: 359918921163028
  -----------------------------
  Status   |             state: failed
           |     failed reason: sim-missing
           |       power state: on
  -----------------------------
```
The SIM card slot isn't being read... hmmm...


set `SIMINCFG` to read SIM card as `HIGH` like srsRAN says in their notes: (Page ~522 in AT command guide)

From 4.5.17 AT#SIMINCFG - SIMIN Pin Configuration
```bash
AT#SIMINCFG=1,1
OK
AT#SIMINCFG=2,1
OK
AT#REBOOT
```

SIM card being read now:
```bash
eric@M70q:~$ mmcli -m 10
  ----------------------------------
  General  |                   path: /org/freedesktop/ModemManager1/Modem/10
           |              device id: e2ba8a4d1fbb9ef05a702bd862431f1a04203dd3
  ----------------------------------
  Hardware |           manufacturer: Telit
           |                  model: FN990A28
           |      firmware revision: M0R.000002
           |         carrier config: default
           |           h/w revision: 1.00
           |              supported: gsm-umts, lte, 5gnr
           |                current: gsm-umts, lte, 5gnr
           |           equipment id: 359918921163028
  ----------------------------------
  Status   |                   lock: sim-pin2
           |         unlock retries: sim-pin (3), sim-puk (10), sim-pin2 (3), sim-puk2 (10)
           |                  state: enabled
           |            power state: on
           |         signal quality: 0% (recent)
  ----------------------------------
```

## Band Configuration

```bash
at#bnd?
#BND: 0,22,A7E2BB0F38DF,42,1A0290800D7,7042,81A0290800D7,7442
#<GSM_band>,<UMTS_band>,    <LTE_band>,<LTE_band_ext>,<NSA_NR5G_band_1_64>,<NSA_NR5G_band_65_128>,<SA_NR5G_band_1_64>,<SA_NR5G_band_65_128>      
#         0,         22,  A7E2BB0F38DF,            42,         1A0290800D7,                  7042,       81A0290800D7,          7442
```
where the return is of:

