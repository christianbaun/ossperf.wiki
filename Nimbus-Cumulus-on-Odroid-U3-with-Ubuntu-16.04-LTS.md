## Fetch the operating system image

    $ wget http://odroid.in/ubuntu_16.04lts/ubuntu-16.04-mate-odroid-u2u3-20160920.img.xz

## Decompress the Image

    $ xz -d ubuntu-16.04-mate-odroid-u2u3-20160920.img.xz

## Write the image on a local micro SD card

Check which one is the correct device! If you use an internal card reader, it is often `/dev/mmcblk0`.

    # dd bs=4M if=ubuntu-16.04-mate-odroid-u2u3-20160920.img of=/dev/sdb && sync

Default login of this image is `odroid/odroid` and `root/odroid`.

## Start the Odroid Computer

Insert the micro SD card into the Odroid computer, connect it with the ethernet cable and the micro USB cable for power suppy and switch on the power supply. The operating system will try to fetch network configuration by using DHCP on the Ethernet interface per default. You can now log in via SSH. A SSH server is running on the Odroid per default and the SSH port 22 is also open per default.

## Configure your Time Zone

_This is not required for running Nimbus Cumulus, but it is always useful to configure the operating system properly_

    $ sudo dpkg-reconfigure tzdata
    $ cat /etc/timezone
    Europe/Berlin

## Configure NTP to have the correct Time on your Odroid Computer

_This is not required for running Nimbus Cumulus, but it is always useful to have the correct time on a computer_

    $ sudo apt-get update && sudo apt-get install -y ntp ntpdate

Now the time sould be synchronized with several NTP servers.

    $ ntpq -p
         remote           refid      st t when poll reach   delay   offset  jitter
    ==============================================================================
     0.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.001
     1.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.001
     2.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.001
     3.ubuntu.pool.n .POOL.          16 p    -   64    0    0.000    0.000   0.001
     ntp.ubuntu.com  .POOL.          16 p    -   64    0    0.000    0.000   0.001
    *ns1.blazing.de  213.172.96.14    2 u  152  256  377   21.667    3.032   0.715
    +intrepid2.memor 192.53.103.103   2 u  132  256  377   21.471    3.013   0.783
    +ntp2.ig-haase.d 192.53.103.108   2 u  102  256  377   35.454   -1.956   0.825
    -isis.uni-paderb 192.53.103.108   2 u   88  256  377   31.780    6.063   4.887
    -business-90-187 192.168.100.15   2 u  126  256  377   43.762    0.557  17.025

Check the time and date:

    $ date -R
    Sat, 01 Apr 2017 10:17:12 +0200

## Install Nimbus Cumulus

Because we don't need the entire Nimbus IaaS functionality, we will only install, configure and start the Cumulus storage service

1.  **Install some packages**

Some of them are required for the installation of cumulus. Some are just nice to have.

    $ sudo apt-get install -y curl htop joe nmap virtualenv sqlite3 git curl
    $ sudo apt-get install -y python-dateutil python-pysqlite2 build-essential 
    $ sudo apt-get install -y libssl-dev ant-optional python-dev python-pip openjdk-8-jdk    

**Important !!!** With this version of Ubuntu, you need to create a missing link manually. Otherwise you will get an error `No module named _sysconfigdata_nd`. This is because of [a bug in the Ubuntu package for Python 2.7](https://bugs.launchpad.net/ubuntu/+source/python2.7/+bug/1115466).

    $ sudo ln -s /usr/lib/python2.7/plat-*/_sysconfigdata_nd.py /usr/lib/python2.7/

2.  **Create a user nimbus**

    $ sudo adduser nimbus

3.  **Become user nimbus and jump the its home directory**

    $ su nimbus
    $ cd

4.  **Fetch the nimbus source code and decompress it**

    $ curl -O http://www.nimbusproject.org/downloads/nimbus-iaas-2.10.1-src.tar.gz
    $ tar xvzf nimbus-iaas-2.10.1-src.tar.gz

5.  **Create a new folder for cumulus and install the storage service into it**

    $ mkdir ~/cumulus
