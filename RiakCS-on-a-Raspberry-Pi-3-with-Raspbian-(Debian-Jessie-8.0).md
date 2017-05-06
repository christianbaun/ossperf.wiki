# Riak CS on a Raspberry Pi 3 with Raspbian (Debian Jessie 8.0)

The Raspberry Pi 3 single board computer from the [Raspberry Pi Foundation](https://www.raspberrypi.org) has a 1.2 GHz quad-core ARMv8 processor, 1 GByte main memory and a 10/100 Mbps Ethernet interface. 

![Front of the Raspberry Pi 3 single board computer](https://github.com/christianbaun/s3perf/wiki/images/RPi3_front.jpg)
![Back of the Raspberry Pi 3 single board computer](https://github.com/christianbaun/s3perf/wiki/images/RPi3_back.jpg)

This installation tutorial explains the installation of a Raspberry Pi 3 device from scratch and the configuration of [s3cmd](http://s3tools.org) on your computer. 

_This implies that you have already an installation of `s3cmd` on the system you want to use for the interaction with [Riak CS](link)._

## Fetch and decompress the operating system image

    $ wget https://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2017-03-03/2017-03-02-raspbian-jessie-lite.zip
    $ unzip 2017-03-02-raspbian-jessie-lite.zip 

## Write the image on a local micro SD card

Check which one is the correct device! If you use an internal card reader, it is often `/dev/mmcblk0`.

    # dd bs=1M if=2017-03-02-raspbian-jessie-lite.img of=/dev/sdb && sync

Default login of this image is `pi/raspberry`. To become user root, execute `sudo su`.

Older Raspian versions started the SSH server by default. Because of security reasons (as explained [here](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)), all Raspian versions since version 2016-11-25 (see the [release notes](http://downloads.raspberrypi.org/raspbian/release_notes.txt)) have the SSH server disabled by default. To get the SSH server automativally activated during boot time, create a file `ssh` with any content (or just an empty file) inside the boot partition (it is the first partition) of the micro SD card.

    # mount /dev/sdb1 /media/
    # touch /media/ssh
    # umount /media/

## Start the Raspberry Pi Computer

Insert the micro SD card into the Raspberry Pi computer, connect it with the ethernet cable and the micro USB cable for power suppy and switch on the power supply. The operating system will try to fetch network configuration by using DHCP on the Ethernet interface per default. If you activated the SSH server, you can now log in via SSH.

The system used with this tutorial had these characteristics

    $ lsb_release -a
    No LSB modules are available.
    Distributor ID:	Raspbian
    Description:	Raspbian GNU/Linux 8.0 (jessie)
    Release:	8.0
    Codename:	jessie
    $ uname -a
    Linux raspberrypi 4.4.50-v7+ #970 SMP Mon Feb 20 19:18:29 GMT 2017 armv7l GNU/Linux

## Expand the File System to make use of the entire Capacity of the micro SD Card

    $ sudo raspi-config

![Expand the file system with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_expand_FS1.png)
![Expand the file system with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_expand_FS2.png)

## Reduce the Amount of Memory for the GPU

_This is not required for running Riak CS, but the Raspberry Pi 3 has just 1 GB of main memory which is not much at all and there is no need to waste 48 MB._

A part of the main memory (just 1 GB) is assigned to the GPU. A pure server does not need a GPU at all. The share can me specified via the `raspi-config` tool. The minimum value is 16 MB, which is more useful compared with the dafault value (64 MB).

![Specify the memory split with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_memory_split1.png)
![Specify the memory split with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_memory_split2.png)

After the new value is specified and after a reboot, the new value should be visible:

    # vcgencmd get_mem gpu
    gpu=16M

## Configure the Time Zone

_This is not required for running Riak CS, but it is always useful to configure the operating system properly_

    $ sudo dpkg-reconfigure tzdata
    $ cat /etc/timezone
    Europe/Berlin

It is also possible to specify the time zone via the `raspi-config` tool.

## Configure NTP to have the correct Time on the Raspberry Pi Computer

_This is not required for running Riak CS, but it is always useful to have the correct time on a computer_

    $ sudo apt-get update && sudo apt-get install -y ntp ntpdate

Now the time sould be synchronized with several NTP servers.

    $ ntpq -p
         remote           refid      st t when poll reach   delay   offset  jitter
    ==============================================================================
    *time3.hs-augsbu 129.69.1.153     2 u    -  128  377   31.891    7.194   1.053
    -hotel.zq1.de    235.106.237.243  3 u  113  128  377   38.442    0.272   0.896
    +bandersnatch.ro 213.239.154.12   3 u   75  128  377   28.497    6.777   3.761
    -ntp.janetzki.eu 46.4.77.168      3 u   90  128  377   35.747   -0.316  27.235
    +fritz.box       194.25.134.196   3 u   62  128  377    0.368    4.667   0.674


Check the time and date:

    # date -R
    Sat, 01 Apr 2017 14:57:33 +0200

## Install some packages

Some of them are not required for the installation of Riak CS, but just nice to have.

    $ sudo apt-get install -y curl htop joe nmap git
    

    $ sudo apt-get install -y build-essential autoconf libncurses5-dev openssl \
    libssl-dev fop xsltproc unixodbc-dev libpam0g-dev oracle-java8-jdk maven
    
Install Erlang.

    $ mkdir ~/src && cd ~/src/
    $ wget http://s3.amazonaws.com/downloads.basho.com/erlang/otp_src_R16B02-basho10.tar.gz
    $ tar xvzf otp_src_R16B02-basho10.tar.gz 
    $ cd OTP_R16B02_basho10/
    ./otp_build autoconf
    $ ./configure
    $ make
    $ sudo make install
    
Test if Erlang has been installed.
    
    $ erl -eval "erlang:display(erlang:system_info(otp_release)), erlang:display(erlang:system_info(system_architecture)), halt()." -noshell
    "R16B02_basho10"
    "armv7l-unknown-linux-gnueabihf"

Install Riak KV

    $ cd ~/src
    $ git clone https://github.com/basho/riak.git
    
    $ cd riak
    $ make locked-deps

    $ cd deps/eleveldb/c_src/leveldb
    
    $ git checkout develop
Previous HEAD position was e6a2939... add (int) cast to fix compile errors on 10 of 16 platforms ... argh.
Switched to branch 'develop'
Your branch is up-to-date with 'origin/develop'.
$ cd ..

$ sed -i "221s/71/7/g" eleveldb.cc
$ cd ../../../
$ make rel


In case the compilation task fails with this error message


Compiling /home/pi/src/riak/deps/eleveldb/c_src/eleveldb.cc
/home/pi/src/riak/deps/eleveldb/c_src/eleveldb.cc:46:34: fatal error: leveldb_os/expiry_os.h: No such file or directory
 #include "leveldb_os/expiry_os.h"
                                  ^
compilation terminated.
ERROR: compile failed while processing /home/pi/src/riak/deps/eleveldb: rebar_abort
Makefile:23: recipe for target 'compile' failed
make: *** [compile] Error 1


the file eleveldb.cc needs to be modified

joe ~/src/riak/deps/eleveldb/c_src/eleveldb.cc

Replace this line:

#include "leveldb_os/expiry_os.h"

with this line:

#include "util/expiry_os.h"

cd ~/src/riak/
$ make rel

cd rel/riak/
$ echo "leveldb.limited_developer_mem = on" >> etc/riak.conf

Now, some entries inside the file riak.conf need to be modified

$ joe ~/src/riak/rel/riak/etc/riak.conf

nodename = riak@10.0.0.253
listener.http.internal = 10.0.0.253:8098
listener.protobuf.internal = 10.0.0.253:8087

Start Riak KV

$ bin/riak start

$ nmap localhost
...
PORT     STATE SERVICE
22/tcp   open  ssh
8099/tcp open  unknown

## Install Stanchion

$ cd ~/src/
$ wget s3.amazonaws.com/downloads.basho.com/stanchion/2.1/2.1.1/stanchion-2.1.1.tar.gz
$ tar xvzf stanchion-2.1.1.tar.gz
$ cd stanchion-2.1.1/
$ make rel

Now, some entries inside the file stanchion.conf need to be modified

$ joe ~/src/stanchion-2.1.1/rel/stanchion/etc/stanchion.conf

listener = 10.0.0.253:8080
riak_host = 10.0.0.253:8087 

## Install Riak CS

$ cd ~/src/
wget s3.amazonaws.com/downloads.basho.com/riak-cs/2.1/2.1.1/riak-cs-2.1.1.tar.gz
tar zxvf riak-cs-2.1.1.tar.gz
cd riak-cs-2.1.1/
make rel


The file advanced.config 

joe ~/src/riak/rel/riak/etc/advanced.config

requires this content:

[
 {riak_kv, [
              {add_paths, ["/home/pi/src/riak-cs-2.1.1/ebin/"]},
              {storage_backend, riak_cs_kv_multi_backend},
              {multi_backend_prefix_list, [{<<"0b:">>, be_blocks}]},
              {multi_backend_default, be_default},
              {multi_backend, [
                  {be_default, riak_kv_eleveldb_backend, [
                      {total_leveldb_mem_percent, 30},
                      {data_root, "/home/pi/src/riak/rel/riak/data/leveldb"}
                  ]},
                  {be_blocks, riak_kv_bitcask_backend, [
                      {data_root, "/home/pi/src/riak/rel/riak/data/bitcask"}
                  ]}
              ]}
  ]}
].

Insert this line:

into this file:

buckets.default.allow_mult = true

~/src/riak/rel/riak/etc/riak.conf



$ src/riak/rel/riak/bin/riak start
pi@raspberrypi:~ $ src/stanchion-2.1.1/ start
apps/      ebin/      priv/      rel/       src/       
deps/      include/   rebar      riak_test/ test/      
pi@raspberrypi:~ $ src/stanchion-2.1.1/rel/stanchion/bin/stanchion start
pi@raspberrypi:~ $ src/riak-cs-2.1.1/rel start
rel/          releasenotes/ 
pi@raspberrypi:~ $ src/riak-cs-2.1.1/rel/riak-cs/bin/riak-cs start
riak-cs failed to start within 15 seconds,
see the output of 'riak-cs console' for more information.
If you want to wait longer, set the environment variable
WAIT_FOR_ERLANG to the number of seconds to wait.
