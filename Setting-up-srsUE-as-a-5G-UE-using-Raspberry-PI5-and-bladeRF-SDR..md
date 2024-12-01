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
mkdir ./bladeRF_fpga_images;
cd ./bladeRF_fpga_images;
wget https://www.nuand.com/fpga/hostedxA4-latest.rbf;
wget https://www.nuand.com/fpga/hostedxA5-latest.rbf;
wget https://www.nuand.com/fpga/hostedxA9-latest.rbf;
wget https://www.nuand.com/fpga/hostedx40-latest.rbf;
wget https://www.nuand.com/fpga/hostedx115-latest.rbf;
cd ../;
```