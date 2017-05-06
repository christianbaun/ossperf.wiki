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
    
$ sudo apt-get install -y curl gcc build-essential autoconf libncurses5-dev openssl libssl-dev fop xsltproc unixodbc-dev git openjdk-7-jdk libxml2-utils libwxbase2.8 libwxgtk2.8-dev libqt4-opengl-dev libpam0g-dev




Insert these lines into the file `/etc/security/limits.conf`

  # ulimit settings for Riak CS
  root soft nofile 65536
  root hard nofile 65536
  riak soft nofile 65536
  riak hard nofile 65536
      
## Download and Install Erlang
      
    $ cd ~ 
    $ wget http://s3.amazonaws.com/downloads.basho.com/erlang/otp_src_R16B02-basho8.tar.gz
    $ tar zxvf otp_src_R16B02-basho8.tar.gz
    $ cd OTP_R16B02_basho8 
    $ ./otp_build autoconf
    $ ./configure
    $ make
    $ sudo make install

## Download and Install Riak KV
      
    $ cd ~ 
    $ wget http://s3.amazonaws.com/downloads.basho.com/riak/2.1/2.1.4/riak-2.1.4.tar.gz
    $ tar zxvf riak-2.1.4.tar.gz
    $ cd riak-2.1.4
    
    
In the File `deps/eleveldb/c_src/eleveldb.cc` replace the string `size_t memory_sz` two times with the string `unsigned long memory_sz`. One time in line number 235 and another time in 333 (the line numbers are state May 5th 2017).
    
    $ make rel
    
While installing, ignore this warning, which appears often:
    WARN:  Missing plugins: [rebar_lock_deps_plugin]
    
## Download and Install Riak CS

    $ cd ~ 
    $ wget http://downloads.basho.com.s3-website-us-east-1.amazonaws.com/riak-cs/2.1/2.1.1/riak-cs-2.1.1.tar.gz
    $ tar zxvf riak-cs-2.1.1.tar.gz
    $ cd riak-cs-2.1.1
    $ make rel
    
## Download and Install Stanchion

    $ cd ~ 
    $ wget http://downloads.basho.com.s3-website-us-east-1.amazonaws.com/stanchion/2.1/2.1.1/stanchion-2.1.1.tar.gz
    $ tar zxvf stanchion-2.1.1.tar.gz
    $ cd stanchion-2.1.1
    $ make rel

## Download and Install Riak CS Control

ÜBEL !!!!
    $ cd ~ 
    $ git clone https://github.com/basho/riak_cs_control.git
    $ cd riak_cs_control
    
Modify these files:

~/riak_cs_control/deps/mochiweb/src/mochifmt_records.erl
~/riak_cs_control/deps/mochiweb/src/mochifmt_std.erl

ÜBEL !!!!
    
    $ make rel

    
## Configure Riak

$ joe ~/riak-2.1.4/rel/riak/etc/riak.conf

Location of the configuration file: riak-2.1.4/rel/riak/etc/riak.conf


    listener.http.internal = 10.0.0.253.103:8098
    listener.protobuf.internal = 10.0.0.253:8087
    nodename = riak@10.0.0.253

Comment out the line below

    #storage_backend = . . .

Append this line at the end of the file

    buckets.default.allow_mult = true

If Riak CS Control is avaibale, modify this entry:

    riak_control = off
    

    
    
joe ~/riak-2.1.4/rel/riak/etc/advanced.config

[
 {riak_kv, [
              {add_paths, ["/home/pi/riak-cs-2.1.1/ebin/"]},
              {storage_backend, riak_cs_kv_multi_backend},
              {multi_backend_prefix_list, [{<<"0b:">>, be_blocks}]},
              {multi_backend_default, be_default},
              {multi_backend, [
                  {be_default, riak_kv_eleveldb_backend, [
                      {total_leveldb_mem_percent, 30},
                      {data_root, "/home/pi/riak-2.1.4/rel/riak/data/leveldb"}
                  ]},
                  {be_blocks, riak_kv_bitcask_backend, [
                      {data_root, "/home/pi/riak-2.1.4/rel/riak/data/bitcask"}
                  ]}
              ]}
  ]}
].



## Configure Riak CS

In this file `~/riak-cs-2.1.1/rel/riak-cs/etc/riak-cs.conf`, modify theses lines:

    listener = 10.0.0.253:8080 
    riak_host = 10.0.0.253:8087
    stanchion_host = 10.0.0.253:8085
    nodename = riak-cs@10.0.0.253
    
    
## Configure Stanchion

In this file `~/stanchion-2.1.1/rel/stanchion/etc/stanchion.conf`, modify theses lines:

    listener = 10.0.0.253:8085
    riak_host = 10.0.0.253:8087
    nodename = stanchion@10.0.0.253
    
    
## Start the Services

It is important to start the services in right order:

    $ ~/riak-2.1.4/rel/riak/bin/riak start
    $ ~/stanchion-2.1.1/rel/stanchion/bin/stanchion start
    $ ~/riak-cs- 2.1.1/rel/riak-cs/bin/riak-cs start