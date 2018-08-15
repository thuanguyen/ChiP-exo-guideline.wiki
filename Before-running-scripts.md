# Guideline for required installations
***

## 1. The requirement for running ChiP-exo analysis
## 1.1. Linux operation system on Windows
* Install Oracle VM VirtualBox (Version 5.2.12 r122591).
* Make a image: Linux Ubuntu(64x) version.
Procedure: memory size 2048 MB --> "Create a virtual hard disc" --> VDI (VirtualBox Disk Image) --> Allocated size --> 100 GB
* Download [Ubuntu 16.04.5](https://mirror.umd.edu/ubuntu-iso/16.04/).
* Go to system to choose the RAM (2048 MB), processor (2), etc.
* Go to storage --> IDL --> add ubuntu .iso image --> start Ubuntu installation

## 1.2. Required packages
### 1.2.1. Linux packages
* Prerequisites:

`sudo apt-get update`

`sudo apt-get -y upgrade`

* samtools:
`sudo apt-get install samtools=0.1.19-1ubuntu1`

* bowtie:
`sudo apt-get install bowtie=1.1.2-3`

* libgsl:
`sudo apt-get install libgsl-dev=2.1+dfsg-2`

* zlib1g:
`sudo apt-get install zlib1g-dev=1:1.2.8.dfsg-2ubuntu4.1`

* wigtobigwig: down load from [here](http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/).

or can run `rsync -aP rsync://hgdownload.soe.ucsc.edu/genome/admin/exe/linux.x86_64/wigToBigWig ./`

### 1.2.2. Python and python packages
* Python (may not be necessary in this case):

Prerequisites (follow this [guideline](https://tecadmin.net/install-python-2-7-on-ubuntu-and-linuxmint/)):

`sudo apt-get update`

`sudo apt-get install build-essential checkinstall`

`sudo apt-get install libreadline-gplv2-dev libncursesw5-dev libssl-dev libsqlite3-dev tk-dev libgdbm-dev libc6-dev libbz2-dev`

`cd /usr/src`

`sudo wget https://www.python.org/ftp/python/2.7.14/Python-2.7.14.tgz`

`sudo tar xzf Python-2.7.14.tgz`

`cd Python-2.7.14`

`sudo ./configure --enable-optimizations`

`sudo make altinstall`



Install python:


`cd Python-2.7.14`

`sudo ./configure --enable-optimizations`

`sudo make altinstall`

`python2.7 -V`

* pip:

`sudo apt-get update`

`sudo apt-get -y upgrade`

`sudo apt-get install python-pip`

`sudo pip install --upgrade pip`

* numpy:
`sudo pip install numpy==1.14.3`

* pandas:
`sudo pip install pandas==0.23.4`

* setuptools:
`sudo pip install setuptools==0.6rc11`

* cython:
`sudo pip install cython==0.12`

* nose:
`sudo pip install nose==1.0.0`

* MACE==1.0: go to MACE folder containing setup.py file (requires pasting the file distribute-0.6.10.tar.gz in the same folder)

Run `sudo python setup.py install`

* pysam:
`sudo pip install pysam==0.14.1`

* scipy:
`sudo pip install scipy==1.0.0`

* java:
`sudo apt install default-jre`
