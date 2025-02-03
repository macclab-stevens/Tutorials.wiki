** As of 2024-12-03 I have not gotten the bladeRF to work on a PI5. Running into FW issues and devices not being recognized. The required deviations from the vanilla install are pointing me to try a PI that is Ubuntu 22.04 compatible. I have a pi3 at home, I will try that shortly. I also have a Lenovo t450 laptop that has worked fairly consistently.

Trying to get things to work on ubuntu 24 is like jamming a round peg into a square hole, it might work, but you will be scouring forums and running into fringe issues that aren't 100% hashed out like the Ubuntu 22 version that is more openly supported. For the sake of progress I am re-writing this as of (01-2025) for ubuntu 22. 

# Setup:
![Test Setup](http://www.plantuml.com/plantuml/png/1S793K8n30N0Lg00uZi5K03B-Sj97YIIiyWBjC_CkSyYKH4gf-Q-xKga_4kVxYro6BIiwPYUoXeqk1JXV3775zFe6RwqinWftaODN8q6zqbPkE9-Eruu7l3OQSUGFm00)


# 1. Setting up the PI (PI5 !=  PI4)
Check which version of ubuntu you have installed. For my PI I installed ubuntu 24.04. (Ubuntu 22.04 isn't supported for the PI5. 👎 )
the differences are outlined in [THIS THREAD](https://github.com/srsran/srsRAN_4G/issues/1339). I'll add the install steps below. 
If you are using a pi 4 it is recommended to install ubuntu 22.04 instead and follow the tutorial outlined on their website. 
```bash
pi@pi-desktop:~$ lsb_release -a
Distributor ID:	Ubuntu
Description:	Ubuntu 24.04.1 LTS
Release:	24.04
Codename:	noble
```
Afterwards make sure things are up to date. 
```bash
apt update
apt upgrade 
```

# 2. instal BladeRF Software
install things from this repo
[https://github.com/Nuand/bladeRF](https://github.com/Nuand/bladeRF)

`git clone https://github.com/Nuand/bladeRF.git`
download FPGA images from their website. 
one-liner working as of Dec-2024
```bash
cd ./bladeRF;
mkdir ./bladeRF_fpga_fw_images;
cd ./bladeRF_fpga_images;
wget https://www.nuand.com/fpga/hostedxA4-latest.rbf;
wget https://www.nuand.com/fpga/hostedxA5-latest.rbf;
wget https://www.nuand.com/fpga/hostedxA9-latest.rbf;
wget https://www.nuand.com/fpga/hostedx40-latest.rbf;
wget https://www.nuand.com/fpga/hostedx115-latest.rbf;
echo "downloading fw_image"
wget https://www.nuand.com/fx3/bladeRF_fw_latest.img;
ls -lha;
```

`cd ./bladeRF/host/`

had to run away from the defaults a bit here:
```
#install These first
sudo apt install libusb-1.0-0-dev;
sudo apt-get install libncurses5-dev;

#then build
mkdir -p build
cd build
#run a different make line because libusb errors on make in ubuntu 24. I think for Ubuntu 22 that regular cmake is fine if you fix the lib curses and libusb dependencies install. 
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local -DINSTALL_UDEV_RULES=ON -DENABLE_BACKEND_LIBUSB=TRUE ../
make
sudo make install
sudo ldconfig
```

as a note this section takes a while, its not broken or hung just be patient!! I sure wasn't... it takes 5+ mins... 
``` 
-- Found Git: /usr/bin/git (found version "2.43.0") 
Submodule 'thirdparty/analogdevicesinc/no-OS' (https://github.com/analogdevicesinc/no-OS/) registered for path 'thirdparty/analogdevicesinc/no-OS'
Cloning into '/home/pi/bladeRF/thirdparty/analogdevicesinc/no-OS'...
``` 

if things went well you should be able to identify your device now!
```bash
pi@pi-desktop:~/bladeRF/host/build$ sudo bladeRF-cli -p

  Description:    Nuand bladeRF 2.0
  Backend:        libusb
  Serial:         cd4246b37ba340e49c510bbea6e80f1b
  USB Bus:        5
  USB Address:    2
```
Note* The bladeRF doesn't like it when the PI reboots. I've noticed that I need to reset the usb connection manually if the PI is rebooted. If there is no device detected run the command above to make sure it can be seen by the PI. 

# 3. install soapySDR
Note if you try to skip this srsRAN will not build srsUE. You won't be able to run srsUE from the command line. Best to follow these steps in order FYI. 
```bash
cd ~
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
git checkout tags/soapy-sdr-0.7.2
mkdir build && cd build
cmake ..
make -j4
sudo make install
sudo ldconfig
```


# 4. Install srsRAN_4G
[srsRAN_4G Installation](https://docs.srsran.com/projects/4g/en/latest/general/source/1_installation.html)
we're going to build from source and for the technically unsupported ubuntu 24.04 version. srsRAN_4G is meant for ubuntu 22.04. We are using ubuntu 24 due to ubuntu 22 is unsupported for the PI5. If you are using a pi4 that has ubuntu 22 support that is recommended. 
```bash
cd ~
sudo apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
sudo apt install gcc-11 g++-11

...
git clone https://github.com/srsRAN/srsRAN_4G.git
cd srsRAN_4G
#git checkout tags/release_19_12
mkdir build && cd build

export CC=$(which gcc-11)
export CXX=$(which g++-11)
cmake ../ -B build
cmake --build build -j$(nproc)

cmake ../
make
#make test
sudo make install
sudo ldconfig
sudo ./srsran_install_configs.sh user
```
you _should_ be able to run `sudo srsue` just note that it will throw errors because we haven't configured the config file for bladeRF just yet. 

# 5. Configure srsUE
from [THIS](https://docs.srsran.com/projects/4g/en/latest/app_notes/source/5g_sa_amari/source/index.html) guide. 
A big point to make about srsUE is the limitations for 15KHz SCS (Sub-Carrier Spacing)
* Limited to 15 kHz Sub-Carrier Spacing (SCS), which means only FDD bands can be used.
* Limited to 5, 10, 15 or 20 MHz Bandwidth (BW)

With this in mind we will need to be strategic for which bands we decide to use. I recommend using GQRX as a spectrum analyzer and try to find a piece of the spectrum that isn't being heavily used. 


# References:
[build guide for RaspberryPI](https://docs.srsran.com/projects/4g/en/latest/app_notes/source/pi4/source/index.html)

[5G SA Guide for srsUE](https://docs.srsran.com/projects/4g/en/latest/app_notes/source/5g_sa_amari/source/index.html)

[PI models supported for Ubuntu Releases](https://ubuntu.com/certified/iot?q=pi&limit=20&category=Ubuntu+Core&release=22.04+LTS)