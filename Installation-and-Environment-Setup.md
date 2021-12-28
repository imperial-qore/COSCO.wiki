## Gitpod Setup
You can use our prebaked Gitpod workspace using using the below link

   <a href="https://gitpod.io/#https://github.com/imperial-qore/COSCO/">
    <img src="https://gitpod.io/button/open-in-gitpod.svg" alt="Open in gitpod">
  </a>

## Prerequisites
The broker should have python-3.7 or higher with pip. To install python use the following commands in Ubuntu.
```bash
$ sudo apt update
$ sudo apt install python3.7 python3.7-pip
```
In Windows download and install python from [here](https://www.python.org/downloads/release/python-379/).

## Clone the GitHub repository
```bash
$ git clone https://github.com/imperial-qore/COSCO
$ cd COSCO/
```
To setup the COSCO framework on the fog broker there are two methods.

## Automated Setup
Ubuntu
```bash
$ sudo python3 install.py
```
Windows (in powershell as admin)
```bash
$ python3 install.py
```

## Manual Setup
Ubuntu
```bash
$ sudo apt update
$ sudo apt install influxdb virtualbox vagrant ansible do2unix
$ export VAGRANT_EXPERIMENTAL=disks
$ sudo cp framework/install_scripts/ssh_keys/* ~/.ssh/
```

Windows (execute in powershell as admin).
Enable WSL and restart system.
```powershell
powershell.exe -ExecutionPolicy Bypass ‘framework/install_scripts/install_wsl.ps1’
```
Install InfluxDB from [here](https://dl.influxdata.com/influxdb/releases/influxdb-1.8.3_windows_amd64.zip) to the directory *C:/Program Files/InfluxDB/* and copy *framework/install_scripts/influxdb.conf* to the installation path of InfluxDB. <br>
Install Vagrant from [here](https://releases.hashicorp.com/vagrant/2.2.10/vagrant_2.2.10_x86_64.msi). <br>
Install VirtualBox from [here](https://download.virtualbox.org/virtualbox/6.0.24/VirtualBox-6.0.24-139119-Win.exe). <br>
```powershell
copy framework/install_scripts/ssh_keys/id_rsa %HOMEPATH%/.ssh/
copy framework/install_scripts/ssh_keys/id_rsa.pub %HOMEPATH%/.ssh/
```
## Install packages
Ubuntu and windows
```console
python3 -m pip install matplotlib scikit-learn
python3 -m pip install -r requirements.txt
python3 -m pip install torch==1.7.1+cpu torchvision==0.8.2+cpu -f https://download.pytorch.org/whl/torch_stable.html
```

## Setup used to generate results in paper

The experiments in the paper were conducted using the following setup.

**Software details**: <br>
Operating System: Windows 10 /Linux(Tested in Ubuntu 18.20 LTS) <br>
Runtime or programming environment: Python 3.7. <br>
Infrastructure Management softwares: Ansible 2.0, Influxdb, Grafana, Vagrant, VirtualBox <br>
Container engine and Migration: Docker 19.2 or higher and CRIU 3.6  <br>
PIP Packages: Refer requirements.txt

**Hardware details of fog broker**: <br>
CPU: Intel i7 10700k <br>
RAM: 64 GB 3200 MHz RAM <br>
Disk: PCI Gen4 SSD <br>
GPU: NVidia GeForce RTX 3080. 

