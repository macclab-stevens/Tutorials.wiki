# Setting up the PI
Check which version of ubuntu you have installed. For my PI I installed ubuntu 24.04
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

# instal BladeRF Software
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
```
mkdir -p build
cd build
cmake [options] ../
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