the Telit FN990A28 is a M.2 based 5G modem that can interface with a raspberry pi. 

M.2 Pi HAT: https://www.waveshare.com/wiki/PCIe_TO_4G/5G_M.2_USB3.2_HAT+#FAQ

Telit FN990A28 Modem: https://www.telit.com/devices/fn990axx/

#Setup 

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

# Setting Up Serial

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

#AT Commands

When no display text of what you are typing. Blindly put in: `ATE1#` and you should be able to `AT` -> `OK` again. 