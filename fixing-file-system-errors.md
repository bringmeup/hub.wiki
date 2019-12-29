# CRC Problem

Issue: https://github.com/bringmeup/hub/issues/9

default (after boot)
```
/dev/block/mmcblk0p1 on /boot type ext4 (rw,seclabel,noatime,nodiratime,errors=remount-ro,data=ordered)                            
/dev/block/mmcblk0p2 on /recovery type ext4 (rw,seclabel,noatime,nodiratime,errors=remount-ro,data=ordered)                        
/dev/block/mmcblk0p6 on /system type ext4 (ro,seclabel,relatime,data=ordered)                                                      
/dev/block/mmcblk0p5 on /data type ext4 (rw,seclabel,nosuid,nodev,noatime,nodiratime,noauto_da_alloc,errors=panic,data=ordered)    
/dev/block/mmcblk0p7 on /cache type ext4 (rw,seclabel,nosuid,nodev,relatime,data=ordered)                                          
/dev/block/mmcblk0p8 on /vendor type ext4 (ro,seclabel,nosuid,nodev,relatime,data=ordered)                                         
```

I've read somewhere:
> It looks like the metadata_csum option is only supported in fsck v1.43, not the 1.42 

My PC has the following in ``/etc/mke2fs.conf``
```
                features = has_journal,extent,huge_file,flex_bg,metadata_csum,64bit,dir_nlink,extra_isize
                inode_size = 256
```

This probably means that we can (and should) disable metadata_csum.
This can be fixed adding ``-O ^metadata_csum`` to ``mkfs.ext4`` invocation.

When flashing sdcard I've got ``Bad data CRC`` few times:
```                                                                                           
================================                                                                                                   
            welcome                                                                                                                
          6x_bootscript                                                                                                            
================================                                                                                                   
board = nexo                                                                                                                       
disk = 0                                                                                                                           
dtype = mmc                                                                                                                        
bootpart = 1                                                                                                                       
uboot_defconfig = nexo                                                                                                             
--------------------------------                                                                                                   
** File not found uEnv.txt **                                                                                                      
45089 bytes read in 11 ms (3.9 MiB/s)                                                                                              
8379856 bytes read in 407 ms (19.6 MiB/s)                                                                                          
1638104 bytes read in 84 ms (18.6 MiB/s)                                                                                           
Kernel image @ 0x10800000 [ 0x000000 - 0x7fddd0 ]                                                                                  
## Loading init Ramdisk from Legacy Image at 13800000 ...                                                                          
   Image Name:   RAM Disk                                                                                                          
   Image Type:   ARM Linux RAMDisk Image (gzip compressed)                                                                         
   Data Size:    1638040 Bytes = 1.6 MiB                                                                                           
   Load Address: 00000000                                                                                                          
   Entry Point:  00000000                                                                                                          
   Verifying Checksum ... Bad Data CRC                                                                                             
Ramdisk image is corrupt or invalid                                                                                                
```

Indeed -- somtimes ``ramdisk.img`` from boot partition has wrong CRC -- maybe this can be checked by flashing script?

## fix
I've prepared a fix that remove ``metadata_csum`` flag from the filesystems, and added ``check`` option to ``fstab``. This allowed me to run ``ef2sck -y`` for userdata and cache partitions as shown [here](http://androidxref.com/7.1.2_r36/xref/system/vold/fs/Ext4.cpp)

# Bootloop problem (after fixing CRC)
After removing ``metadata_csum`` I sometimes get bootlop:

```
init: Starting service 'mediaextractor'...
init: Service 'mediadrm' (pid 12875) killed by signal 6
init: Service 'mediadrm' (pid 12875) killing any children in process group
init: Starting service 'media'...
mxc_cam_select_input: input(0) CSI IC MEM
init: Service 'mediaextractor' (pid 12876) killed by signal 6
init: Service 'mediaextractor' (pid 12876) killing any children in process group
```

It looks like there is yet another problem with:
* filesystem
  * I've tried to run ``e2fsck -fn /dev/block/mmcblk0p5`` from host on every partition -- **did not help**
* images generation (it looks like sometimes imager are "wonky")
  * I've tried 2 times to flash everything except system partition without formatting by ``/device/nexwell/mksdcard.sh /dev/mmcblk0 --noformat --noimages`` -- **did not help**
  * I've tried to flash everything without formatting by ``/device/nexwell/mksdcard.sh /dev/mmcblk0 --noformat`` **helped**



## dumps
### good case
#### dmesg
```
$ dmesg | grep -e vdc -e fsck -e audit -e vold
audit: initializing netlink subsys (disabled)
audit: type=2000 audit(1.100:1): initialized
audit: type=1403 audit(2.590:2): policy loaded auid=4294967295 ses=4294967295
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p5
random: e2fsck urandom read with 88 bits of entropy available
(stk) :ldisc_install = 0e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: data: 965/842128 files (4.6% non-contiguous), 86706/3365888 blocks
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p7
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: cache: 14/32768 files (0.0% non-contiguous), 6357/131072 blocks
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p8
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: vendor: 18/2560 files (0.0% non-contiguous), 1589/10240 blocks
init: (Parsing /system/etc/init/vdc.rc took 0.00s.)
init: (Parsing /system/etc/init/vold.rc took 0.00s.)
logd.auditd: start
init: Starting service 'vold'...
```

#### logcat
```
$ logcat | grep -e vdc -e fsck -e audit -e vold
01-01 00:00:01.100   210   210 W auditd  : type=2000 audit(0.0:1): initialized
01-01 00:00:02.590   210   210 I auditd  : type=1403 audit(0.0:2): policy loaded auid=4294967295 ses=4294967295
01-01 00:00:09.288   220   220 I vold    : Vold 3.0 (the awakening) firing up
01-01 00:00:09.288   220   220 V vold    : Detected support for: exfat ext4 f2fs ntfs vfat
01-01 00:00:09.628   220   225 D vold    : e4crypt_init_user0
01-01 00:00:09.628   220   225 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 1
01-01 00:00:09.628   220   225 D vold    : Preparing: /data/system/users/0
01-01 00:00:09.683   220   225 D vold    : Preparing: /data/misc/profiles/cur/0
01-01 00:00:09.684   220   225 D vold    : Preparing: /data/misc/profiles/cur/0/foreign-dex
01-01 00:00:09.685   220   225 D vold    : Preparing: /data/system_de/0
01-01 00:00:09.685   220   225 D vold    : Preparing: /data/misc_de/0
01-01 00:00:09.686   220   225 D vold    : Preparing: /data/user_de/0
01-01 00:00:09.686   220   225 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0
01-01 00:00:09.689     1     1 I vdc     : 200 222 Command succeeded
01-01 00:00:23.976   220   225 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0
01-01 00:00:23.979   512   526 I ActivityManager: Force stopping com.android.providers.media appid=10007 user=-1: vold reset
01-01 00:00:24.034   220   224 V vold    : Waiting for FUSE to spin up...
01-01 00:00:24.084   220   224 V vold    : Waiting for FUSE to spin up...
01-01 00:00:24.135   220   224 V vold    : Waiting for FUSE to spin up...
12-29 01:13:25.319   220   225 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 2
12-29 01:13:25.319   220   225 D vold    : Preparing: /data/system_ce/0
12-29 01:13:25.320   220   225 D vold    : Preparing: /data/misc_ce/0
12-29 01:13:25.320   220   225 D vold    : Preparing: /data/media/0
12-29 01:13:25.320   220   225 D vold    : Preparing: /data/data
12-29 01:13:25.817   220   224 D vold    : Linking /storage/emulated/0 to /mnt/user/0/primary
12-29 01:13:27.777   512  1066 I BootReceiver: Copying audit failures to DropBox
12-29 01:13:27.778   512  1066 I BootReceiver: Checking for fsck errors

```

### bad case
#### fsck
```
2fsck -fn /dev/block/mmcblk0p5                                       
e2fsck 1.42.9 (28-Dec-2013)
Warning!  /dev/block/mmcblk0p5 is in use.
Warning: skipping journal recovery because doing a read-only filesystem check.
Pass 1: Checking inodes, blocks, and sizes
Pass 2: Checking directory structure
Pass 3: Checking directory connectivity
Pass 4: Checking reference counts
Pass 5: Checking group summary information
Free blocks count wrong (3284900, counted=3281772).
Fix? no

Free inodes count wrong (842082, counted=841962).
Fix? no

data: 46/842128 files (23.9% non-contiguous), 80988/3365888 blocks
```
#### dmesg
```
dmesg | grep -e vdc -e fsck -e audit -e vold                                                                                       
audit: initializing netlink subsys (disabled)                                                                                      
audit: type=2000 audit(1.100:1): initialized                                                                                       
audit: type=1403 audit(2.600:2): policy loaded auid=4294967295 ses=4294967295                                                      
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p5                                                                         
random: e2fsck urandom read with 82 bits of entropy available                                                                      
(stk) :ldisc_install = 0e2fsck: e2fsck 1.42.9 (28-Dec-2013)                                                                        
e2fsck: Pass 1: Checking inodes, blocks, and sizes                                                                                 
e2fsck: Pass 2: Checking directory structure                                                                                       
e2fsck: Pass 3: Checking directory connectivity                                                                                    
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: data: 46/842128 files (0.0% non-contiguous), 80988/3365888 blocks                                                         
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p7
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: cache: 11/32768 files (0.0% non-contiguous), 6353/131072 blocks                                                           
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p8
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: vendor: 18/2560 files (0.0% non-contiguous), 1589/10240 blocks                                                            
init: (Parsing /system/etc/init/vdc.rc took 0.00s.)
init: (Parsing /system/etc/init/vold.rc took 0.00s.)
logd.auditd: start
init: Starting service 'vold'...
```
#### logcat
```
$ dmesg | grep -e vdc -e fsck -e audit -e vold -e fs_mgr                                                                
audit: initializing netlink subsys (disabled)                                                                                      
audit: type=2000 audit(1.100:1): initialized                                                                                       
audit: type=1403 audit(2.600:2): policy loaded auid=4294967295 ses=4294967295                                                      
fs_mgr: boot device base == mmcblk0                                                                                                
fs_mgr: __mount(source=/dev/block/mmcblk0p1,target=/boot,type=ext4)=0                                                              
fs_mgr: __mount(source=/dev/block/mmcblk0p2,target=/recovery,type=ext4)=0                                                          
fs_mgr: __mount(source=/dev/block/mmcblk0p6,target=/system,type=ext4)=0                                                           
fs_mgr: check_fs(): mount(/dev/block/mmcblk0p5,/data,ext4)=0: Success                                                             
fs_mgr: check_fs(): unmount(/data) succeeded
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p5
random: e2fsck urandom read with 82 bits of entropy available
(stk) :ldisc_install = 0e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: data: 46/842128 files (0.0% non-contiguous), 80988/3365888 blocks                                                         
fs_mgr: __mount(source=/dev/block/mmcblk0p5,target=/data,type=ext4)=0                                                             
fs_mgr: check_fs(): mount(/dev/block/mmcblk0p7,/cache,ext4)=0: Success                                                            
fs_mgr: check_fs(): unmount(/cache) succeeded
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p7
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: cache: 11/32768 files (0.0% non-contiguous), 6353/131072 blocks                                                           
fs_mgr: __mount(source=/dev/block/mmcblk0p7,target=/cache,type=ext4)=0                                                            
fs_mgr: check_fs(): mount(/dev/block/mmcblk0p8,/vendor,ext4)=0: Success                                                           
fs_mgr: check_fs(): unmount(/vendor) succeeded
fs_mgr: Running /system/bin/e2fsck on /dev/block/mmcblk0p8
e2fsck: e2fsck 1.42.9 (28-Dec-2013)
e2fsck: Pass 1: Checking inodes, blocks, and sizes
e2fsck: Pass 2: Checking directory structure
e2fsck: Pass 3: Checking directory connectivity
e2fsck: Pass 4: Checking reference counts
e2fsck: Pass 5: Checking group summary information
e2fsck: vendor: 18/2560 files (0.0% non-contiguous), 1589/10240 blocks                                                            
fs_mgr: __mount(source=/dev/block/mmcblk0p8,target=/vendor,type=ext4)=0                                                           
init: (Parsing /system/etc/init/vdc.rc took 0.00s.)
init: (Parsing /system/etc/init/vold.rc took 0.00s.)
logd.auditd: start
init: Starting service 'vold'...
fs_mgr: boot device base == mmcblk0
```
