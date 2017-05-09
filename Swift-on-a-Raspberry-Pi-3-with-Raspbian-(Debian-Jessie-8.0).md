# Swift on a Raspberry Pi 3 with Raspbian (Debian Jessie 8.0)

The Raspberry Pi 3 single board computer from the [Raspberry Pi Foundation](https://www.raspberrypi.org) has a 1.2 GHz quad-core ARMv8 processor, 1 GByte main memory and a 10/100 Mbps Ethernet interface. 

![Front of the Raspberry Pi 3 single board computer](https://github.com/christianbaun/s3perf/wiki/images/RPi3_front.jpg)
![Back of the Raspberry Pi 3 single board computer](https://github.com/christianbaun/s3perf/wiki/images/RPi3_back.jpg)

This installation tutorial explains the installation of a Raspberry Pi 3 device from scratch and the configuration of [Swift](https://github.com/openstack/swift) on your computer. 

Many stepts in this tutorial are taken from the script [Swift on Pi](https://github.com/notmyname/swift_on_pi), which is a bit outdated now (May 2017), but still very helpful.

## Fetch and decompress the operating system image

    $ wget https://downloads.raspberrypi.org/raspbian_lite/images/raspbian_lite-2017-03-03/2017-03-02-raspbian-jessie-lite.zip
    $ unzip 2017-03-02-raspbian-jessie-lite.zip 

## Write the image on a local micro SD card

Check which one is the correct device! If you use an internal card reader, it is often `/dev/mmcblk0`, when using an external card reader, it is often `/dev/sdX` (replace `X` with the correct character).

    # dd bs=1M if=2017-03-02-raspbian-jessie-lite.img of=/dev/mmcblk0 && sync 

Default login of this image is `pi/raspberry`. To become user root, execute `sudo su`.

Older Raspian versions started the SSH server by default. Because of security reasons (as explained [here](https://www.raspberrypi.org/blog/a-security-update-for-raspbian-pixel/)), all Raspian versions since version 2016-11-25 (see the [release notes](http://downloads.raspberrypi.org/raspbian/release_notes.txt)) have the SSH server disabled by default. To get the SSH server automativally activated during boot time, create a file `ssh` with any content (or just an empty file) inside the boot partition (it is the first partition) of the micro SD card.

    # mount /dev/mmcblk0p1 /media/
    # touch /media/ssh
    # umount /media/

## Start the Raspberry Pi Computer

Insert the micro SD card into the Raspberry Pi computer, connect it with the ethernet cable and the micro USB cable for power suppy and switch on the power supply. The operating system will try to fetch network configuration by using DHCP on the Ethernet interface per default. If you activated the SSH server, you can now log in via SSH.

The system used with this tutorial had these characteristics:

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

_This is not required for running Swift, but the Raspberry Pi 3 has just 1 GB of main memory which is not much at all and there is no need to waste 48 MB._

A part of the main memory (just 1 GB) is assigned to the GPU. A pure server does not need a GPU at all. The share can me specified via the `raspi-config` tool. The minimum value is 16 MB, which is more useful compared with the dafault value (64 MB).

![Specify the memory split with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_memory_split1.png)
![Specify the memory split with raspi-config](https://github.com/christianbaun/s3perf/wiki/images/Raspbian_Jessie_memory_split2.png)

After the new value is specified and after a reboot, the new value should be visible:

    # vcgencmd get_mem gpu
    gpu=16M

## Configure the Time Zone

_This is not required for running Swift, but it is always useful to configure the operating system properly_

    $ sudo dpkg-reconfigure tzdata
    $ cat /etc/timezone
    Europe/Berlin

## Configure NTP to have the correct Time on the Raspberry Pi Computer

_This is not required for running Swift, but it is always useful to have the correct time on a computer_

    $ sudo apt-get update && sudo apt-get install -y ntp ntpdate

Now the time sould be synchronized with several NTP servers.

    $  ntpq -p
	remote           refid      st t when poll reach   delay   offset  jitter
    ==============================================================================
    *clint.blazing.d 213.172.96.14    2 u   41   64   77   21.926   -3.339   2.084
    -q.fu110.de      213.95.200.107   3 u   26   64  177   21.340    4.526   3.351
    +ns2.customer-re 192.53.103.108   2 u    3   64  177   25.944   -2.742   2.175
    -138.68.126.106  130.149.17.8     2 u    1   64  377   21.691   10.982   1.183
    +fritz.box       192.86.14.67     3 u   65   64  177    0.443   -2.598   2.169

Check the time and date:

    # date -R
    Tue, 02 May 2017 14:49:07 +0200

## Install some Packages


Some of them are not required for the installation of Swift, but just nice to have.

    $ sudo apt-get install -y curl htop joe nmap git python build-essential     
    
    $ sudo apt-get install -y python-software-properties curl gcc git memcached \
    python-coverage python-dev python-nose python-setuptools \
    python-simplejson python-xattr sqlite3 xfsprogs python-eventlet \
    python-greenlet python-pastedeploy python-netifaces python-pip \
    python-sphinx
    
    $ sudo pip install mock tox dnspython

## Create a loopback Drive
    
    $ sudo mkdir -p /srv
    $ sudo truncate -s 1GB /srv/swift-disk
    $ sudo mkfs.xfs -f -i size=512 /srv/swift-disk
    meta-data=/srv/swift-disk        isize=512    agcount=4, agsize=61035 blks
	    =                       sectsz=512   attr=2, projid32bit=1
	    =                       crc=0        finobt=0
    data     =                       bsize=4096   blocks=244140, imaxpct=25
	    =                       sunit=0      swidth=0 blks
    naming   =version 2              bsize=4096   ascii-ci=0 ftype=0
    log      =internal log           bsize=4096   blocks=855, version=2
	    =                       sectsz=512   sunit=0 blks, lazy-count=1
    realtime =none                   extsz=4096   blocks=0, rtextents=0

## Update the /etc/fstab

    $ grep '/srv/swift-disk' /etc/fstab
    $ if [ $? = 1 ]; then
    sudo tee -a /etc/fstab >/dev/null <<EOF
    /srv/swift-disk /mnt/sdb1 xfs loop,noatime,nodiratime,nobarrier,inode64,logbufs=8 0 0
    EOF
    fi
    
    
## Create some Folders and specify the User Privileges

    $     sudo mkdir -p /mnt/sdb1/1
    $     sudo chown -R pi:pi /mnt/sdb1/1
    $     sudo ln -fs /mnt/sdb1/1 /srv/1
    $     sudo chown -R pi:pi  /srv/1/



## Update the /etc/rc.local

    $ grep 'su - pi /home/pi/bin/startmain' /etc/rc.local
    $ if [ $? = 1 ]; then
    sudo tee -a /etc/rc.local >/dev/null <<EOF
    mkdir -p /var/cache/swift
    chown pi:pi /var/cache/swift*
    mkdir -p /var/run/swift
    chown pi:pi /var/run/swift
    su - pi /home/pi/bin/startmain
    EOF
    fi

## Update the /etc/rsyncd.conf

    $ sudo tee /etc/rsyncd.conf >/dev/null <<EOF
    uid = pi
    gid = pi
    log file = /var/log/rsyncd.log
    pid file = /var/run/rsyncd.pid
    address = 127.0.0.1
    [account6012]
    max connections = 25
    path = /srv/1/node/
    read only = false
    lock file = /var/lock/account6012.lock
    [container6011]
    max connections = 25
    path = /srv/1/node/
    read only = false
    lock file = /var/lock/container6011.lock
    [object6010]
    max connections = 25
    path = /srv/1/node/
    read only = false
    lock file = /var/lock/object6010.lock
    EOF


## Update the /etc/rsyncd.conf

    $ sudo tee /etc/rsyslog.d/10-swift.conf >/dev/null <<EOF
    # Uncomment the following to have a log containing all logs together
    local1,local2,local3,local4,local5.*   /var/log/swift/all.log
    # Uncomment the following to have hourly proxy logs for stats processing
    $template HourlyProxyLog,"/var/log/swift/hourly/%\$YEAR%%\$MONTH%%\$DAY%%\$HOUR%"
    local1.*;local1.!notice ?HourlyProxyLog
    local1.*;local1.!notice /var/log/swift/proxy.log
    local1.notice           /var/log/swift/proxy.error
    local1.*                ~
    local2.*;local2.!notice /var/log/swift/storage1.log
    local2.notice           /var/log/swift/storage1.error
    local2.*                ~
    EOF
    
    
    
## Create some Folders and specify the User Privileges

    $ sudo mkdir -p /var/log/swift/hourly
    $ sudo chmod -R g+w /var/log/swift


## Install the Swift Client

    $ cd ~ && git clone git://github.com/openstack/python-swiftclient.git
    $ cd ~/python-swiftclient; git pull origin master && sudo python ./setup.py develop

## Install the Swift Service
    
    $ cd ~ && git clone git://github.com/openstack/swift.git
    
    $ sudo apt-get install libffi5 libffi5-dbg libffi6 libffi6-dbg libffi-dev
    $ sudo apt-get install libssl-dev python-openssl python-dnspython

    $ cd ~
    $ wget http://ftp.us.debian.org/debian/pool/main/libe/liberasurecode/liberasurecode-dev_1.4.0-2_armhf.deb
    $ wget http://ftp.us.debian.org/debian/pool/main/libe/liberasurecode/liberasurecode1_1.4.0-2_armhf.deb
    $ sudo dpkg -i liberasurecode-dev_1.4.0-2_armhf.deb liberasurecode1_1.4.0-2_armhf.deb  
    
    $ sudo pip install -U pip setuptools
    
    $ cd ~/swift; git pull origin master && sudo python ./setup.py develop

    $ cd ~ && mkdir -p ~/bin

    $ sudo mkdir -p /etc/swift
    $ sudo chown pi:pi /etc/swift


## Create the proxy-server.conf

    $ cat >/etc/swift/proxy-server.conf <<EOF
    [DEFAULT]
    bind_port = 8080
    user = pi
    log_facility = LOG_LOCAL1
    log_level = DEBUG
    eventlet_debug = true
    [pipeline:main]
    pipeline = catch_errors healthcheck proxy-logging cache slo ratelimit tempurl formpost tempauth staticweb container-quotas account-quotas proxy-logging proxy-server
    [app:proxy-server]
    use = egg:swift#proxy
    allow_account_management = true
    account_autocreate = true
    [filter:tempauth]
    use = egg:swift#tempauth
    user_admin_admin = admin .admin .reseller_admin
    user_test_tester = testing .admin
    user_test2_tester2 = testing2 .admin
    user_test4_tester4 = testing4 .admin
    user_test_tester3 = testing3
    user_demo_demo = demo .admin
    [filter:catch_errors]
    use = egg:swift#catch_errors
    [filter:healthcheck]
    use = egg:swift#healthcheck
    [filter:cache]
    use = egg:swift#memcache
    [filter:proxy-logging]
    use = egg:swift#proxy_logging
    [filter:ratelimit]
    use = egg:swift#ratelimit
    [filter:domain_remap]
    use = egg:swift#domain_remap
    [filter:cname_lookup]
    # Note: this middleware requires python-dnspython
    use = egg:swift#cname_lookup
    [filter:staticweb]
    use = egg:swift#staticweb
    [filter:formpost]
    use = egg:swift#formpost
    [filter:list-endpoints]
    use = egg:swift#list_endpoints
    [filter:bulk]
    use = egg:swift#bulk
    [filter:container-quotas]
    use = egg:swift#container_quotas
    [filter:account-quotas]
    use = egg:swift#account_quotas
    [filter:slo]
    use = egg:swift#slo
    [filter:tempurl]
    use = egg:swift#tempurl
    [filter:formpost]
    use = egg:swift#formpost
    EOF
    

## Create the account-server.conf
    
    $ cat >/etc/swift/account-server.conf <<EOF
    [DEFAULT]
    devices = /srv/1/node/
    bind_port = 6012
    user = pi
    log_facility = LOG_LOCAL2
    recon_cache_path = /var/cache/swift
    eventlet_debug = true
    log_level = DEBUG
    mount_check = false
    disable_fallocate = true
    [pipeline:main]
    pipeline = recon account-server
    [app:account-server]
    use = egg:swift#account
    [filter:recon]
    use = egg:swift#recon
    [account-replicator]
    vm_test_mode = yes
    [account-auditor]
    [account-reaper]
    EOF


## Create the container-server.conf
    
    
    $ cat >/etc/swift/container-server.conf <<EOF
    [DEFAULT]
    devices = /srv/1/node/
    bind_port = 6011
    user = pi
    log_facility = LOG_LOCAL2
    recon_cache_path = /var/cache/swift
    eventlet_debug = true
    log_level = DEBUG
    mount_check = false
    disable_fallocate = true
    [pipeline:main]
    pipeline = recon container-server
    [app:container-server]
    use = egg:swift#container
    [filter:recon]
    use = egg:swift#recon
    [container-replicator]
    vm_test_mode = yes
    [container-updater]
    [container-auditor]
    [container-sync]
    EOF


## Create the object-server.conf

    $ cat >/etc/swift/object-server.conf <<EOF
    [DEFAULT]
    devices = /srv/1/node/
    bind_port = 6010
    user = pi
    log_facility = LOG_LOCAL2
    recon_cache_path = /var/cache/swift
    eventlet_debug = true
    log_level = DEBUG
    mount_check = false
    disable_fallocate = true
    [pipeline:main]
    pipeline = recon object-server
    [app:object-server]
    use = egg:swift#object
    [filter:recon]
    use = egg:swift#recon
    [object-replicator]
    vm_test_mode = yes
    [object-updater]
    [object-auditor]
    EOF


## Create the swift.conf

    # when setting up the hash_path_suffix, it is important to make it unique
    # and keep it a secret
    $ SUFF=`python -c 'import uuid; print uuid.uuid4().hex'`
    $ cat <<EOF >/etc/swift/swift.conf
    [swift-hash]
    swift_hash_path_suffix = $SUFF
    [swift-constraints]
    #max_file_size = 5368709122
    # Note: Since the Raspberry Pi has such limited storage space,
    # the maximum size of a single object has been set to 500MB.
    max_file_size = 524288000
    #max_meta_name_length = 128
    #max_meta_value_length = 256
    #max_meta_count = 90
    #max_meta_overall_size = 4096
    #max_object_name_length = 1024
    #container_listing_limit = 10000
    #account_listing_limit = 10000
    #max_account_name_length = 256
    #max_container_name_length = 256
    EOF


## Create a Shell Script remakerings

    $ cat <<EOF >/home/pi/bin/remakerings
    #!/bin/bash
    cd /etc/swift
    rm -f *.builder *.ring.gz backups/*.builder backups/*.ring.gz
    swift-ring-builder object.builder create 8 1 0
    swift-ring-builder object.builder add r1z1-127.0.0.1:6010/d1 1
    swift-ring-builder object.builder rebalance
    swift-ring-builder container.builder create 8 1 0
    swift-ring-builder container.builder add r1z1-127.0.0.1:6011/d1 1
    swift-ring-builder container.builder rebalance
    swift-ring-builder account.builder create 8 1 0
    swift-ring-builder account.builder add r1z1-127.0.0.1:6012/d1 1
    swift-ring-builder account.builder rebalance
    EOF


## Create a Shell Script resetswift

    $ cat <<EOF >/home/pi/bin/resetswift
    #!/bin/bash
    swift-init all stop
    sudo umount /srv/swift-disk
    sudo mkdir -p /srv
    sudo truncate -s 1GB /srv/swift-disk
    sudo mkfs.xfs -f -i size=512 /srv/swift-disk
    sudo mount -a
    sudo mkdir -p /mnt/sdb1/1
    sudo chown -R pi:pi /mnt/sdb1/*
    sudo rm -rf /var/log/swift
    sudo mkdir -p /var/log/swift/hourly
    sudo mkdir -p /var/cache/swift
    sudo chown -R pi:pi /var/cache/swift
    find /var/cache/swift* -type f -name *.recon -exec rm -f {} \;
    sudo service rsyslog restart
    sudo service memcached restart
    EOF	


## Create a Shell Script startmain

    $ cat <<EOF >/home/pi/bin/startmain
    #!/bin/bash
    if [ ! -d /var/run/swift ]; then
      sudo mkdir -p /var/run/swift
      sudo chown -R pi:pi /var/run/swift
    fi
    swift-init main start
    EOF


## Set the Permission to execut the Shell Scripts 

    $ chmod +x /home/pi/bin/*

## Clean everything and start the Service

    $ resetswift
    $ remakerings
    
 
$ mkdir -p /home/pi/egg_directory
$ export PYTHON_EGG_CACHE=~/egg_directory

 
    $ startmain
    
## Test the Service with Curl

    $ curl -i -H "X-Auth-User: test:tester" -H "X-Auth-Key: testing" http://10.0.0.253:8080/auth/v1.0/
    HTTP/1.1 200 OK
    X-Storage-Url: http://10.0.0.253:8080/v1/AUTH_test
    X-Auth-Token-Expires: 86399
    X-Auth-Token: AUTH_tka8fff6782f86486a84e3905daa60f308
    Content-Type: text/html; charset=UTF-8
    X-Storage-Token: AUTH_tka8fff6782f86486a84e3905daa60f308
    Content-Length: 0
    X-Trans-Id: tx07dadfffd08b4a30a32d8-005908ac2d
    X-Openstack-Request-Id: tx07dadfffd08b4a30a32d8-005908ac2d
    Date: Tue, 02 May 2017 15:56:29 GMT

## Test the Service with the Swift Client

    $ swift stat -v -A http://10.0.0.253:8080/auth/v1.0 -U test:tester -K testing
		StorageURL: http://10.0.0.253:8080/v1/AUTH_test
		Auth Token: AUTH_tka8fff6782f86486a84e3905daa60f308
		  Account: AUTH_test
		Containers: 0
		  Objects: 0
		    Bytes: 0
	  X-Put-Timestamp: 1493756137.71401
	      X-Timestamp: 1493756137.71401
		X-Trans-Id: tx72b8c07a702149e7bdb42-005908e8e9
	      Content-Type: text/plain; charset=utf-8
    X-Openstack-Request-Id: tx72b8c07a702149e7bdb42-005908e8e9

    

Fetching just the storage URL is possible via:
    
    $ curl -i -H "X-Auth-User: test:tester" -H "X-Auth-Key: testing" http://10.0.0.253:8080/auth/v1.0/ 2>&1 | grep X-Storage-Url | awk '{ print $2 }'
    http://10.0.0.253:8080/v1/AUTH_test
    
Fetching just the authentication token is possible via:

    $ curl -i -H "X-Auth-User: test:tester" -H "X-Auth-Key: testing" http://10.0.0.253:8080/auth/v1.0/ 2>&1 | grep X-Auth-Token: | awk '{ print $2 }'
    AUTH_tk2bbce2a765914e06b06708a7c1b0b308

It is possible to set the environment variables `ST_AUTH`, `ST_USER` and `ST_KEY` to simplify using the Swift client. 
    
    $ export ST_AUTH=http://<IP_or_URL>/auth/v1.0
    $ export ST_USER=<username>
    $ export ST_KEY=<password>
    
In this case...

    $ export ST_AUTH=http://10.0.0.253:8080/auth/v1.0
    $ export ST_USER=test:tester
    $ export ST_KEY=testing
    $ swift stat
                   Account: AUTH_test
                Containers: 0
                   Objects: 0
                     Bytes: 0
           X-Put-Timestamp: 1494320571.75229
                Connection: keep-alive
               X-Timestamp: 1494320571.75229
                X-Trans-Id: tx4594e2574ffb4068910c8-00591185bb
              Content-Type: text/plain; charset=utf-8
    X-Openstack-Request-Id: tx4594e2574ffb4068910c8-00591185bb



## Some important Stuff

The Swift project includes two systems for authentication. [Keystone Auth](https://github.com/openstack/keystone) and TempAuth. Because in this tutorial, no Keystone service is installed, only TempAuth is possible. The user credentials when using TempAuth are specified inside the file `/etc/swift/proxy-server.conf`. 

Up to now, it was not possible to interact with the Swift service via [s3cmd](http://s3tools.org) because the API Swift implements is different to the S3 API. For interaction on command line, the [Python client](https://github.com/openstack/python-swiftclient) for the Swift API is a working solution. If the S3-API is mandatory, a middleware like [swift3](https://github.com/openstack/swift3) needs to be deployed.