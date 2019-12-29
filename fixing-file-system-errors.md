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

after "umount -a"
```
/dev/block/mmcblk0p6 on /system type ext4 (ro,seclabel,relatime,data=ordered)
/dev/block/mmcblk0p5 on /data type ext4 (rw,seclabel,nosuid,nodev,noatime,nodiratime,noauto_da_alloc,errors=panic,data=ordered)
```

and here is the first problem I would like to fix:
```
nexo:/ # e2fsck /dev/block/mmcblk0p7                                           
e2fsck 1.42.9 (28-Dec-2013)
/dev/block/mmcblk0p7 has unsupported feature(s): metadata_csum
e2fsck: Get a newer version of e2fsck!
```
I've read somewhere:
> It looks like the metadata_csum option is only supported in fsck v1.43, not the 1.42 

To be able to work with the image on the host
```
img2img userdata.img userdata.img.uncompressed
```

```
dumpe2fs ./userdata.img.uncompressed
```

shows that each group has a ``csum`` value -- this (probably) is what is not supported by our fsck

```
dumpe2fs 1.44.6 (5-Mar-2019)       
Filesystem volume name:   data                      
Last mounted on:          <not available>
Filesystem UUID:          c25d03d9-ea27-3358-873e-b911bfaab62b
Filesystem magic number:  0xEF53                                                                                                  
Filesystem revision #:    1 (dynamic)                            
Filesystem features:      has_journal ext_attr resize_inode filetype extent sparse_super large_file uninit_bg
Filesystem flags:         unsigned_directory_hash
Default mount options:    (none)
Filesystem state:         clean      
Errors behavior:          Remount read-only         
Filesystem OS type:       Linux
Inode count:              128000
Block count:              512000                                                                                                  
Reserved block count:     0  
Free blocks:              493725
Free inodes:              127977   
First block:              0                         
Block size:               4096
Fragment size:            4096
Reserved GDT blocks:      127                                                                                                     
Blocks per group:         32768                                  
Fragments per group:      32768       
Inodes per group:         8000 
Inode blocks per group:   500  
Last mount time:          Sat Dec 28 15:15:38 2019
Last write time:          Sat Dec 28 15:16:43 2019  
Mount count:              1 
Maximum mount count:      10
Last checked:             Thu Jan  1 01:00:00 1970                                                                                
Check interval:           0 (<none>)
Lifetime writes:          29 MB
Reserved blocks uid:      0 (user root)
Reserved blocks gid:      0 (group root)            
First inode:              11
Inode size:               256
Required extra isize:     28                                                                                                      
Desired extra isize:      28 
Journal inode:            8  
Default directory hash:   tea      
Journal backup:           inode blocks              
Journal features:         (none)
Journal size:             31M
Journal length:           8000                                                                                                    
Journal sequence:         0x00000004
Journal start:            0  
                                   
                                                    
Group 0: (Blocks 0-32767) csum 0x3ab2 [ITABLE_ZEROED]
  Primary superblock at 0, Group descriptors at 1-1
  Reserved GDT blocks at 2-128                                                                                                    
  Block bitmap at 129 (+129) 
  Inode bitmap at 130 (+130) 
  Inode table at 131-630 (+131)    
  32137 free blocks, 7977 free inodes, 9 directories
  Free blocks: 631-32767    
  Free inodes: 24-8000   

...

Group 15: (Blocks 491520-511999) csum 0xbbba [INODE_UNINIT, ITABLE_ZEROED]                                                        
  Block bitmap at 491520 (+0)
  Inode bitmap at 491521 (+1)
  Inode table at 491522-492021 (+2)
  10509 free blocks, 8000 free inodes, 0 directories
  Free blocks: 500022, 500025, 500027, 500029, 500031, 500050, 500052, 500054, 501264, 501266, 501418, 501420, 501455, 501457, 501505-511999
  Free inodes: 120001-128000
```

My PC has the following in ``/etc/mke2fs.conf``
```
                features = has_journal,extent,huge_file,flex_bg,metadata_csum,64bit,dir_nlink,extra_isize
                inode_size = 256
```

This probably means that we can (and should) disable metadata_csum.

This can be adding ``-O ^metadata_csum`` to ``mkfs.ext4`` invocation.

However: when I've removed it from every partition my board was not booting properly due to ``Bad data CRC``

```
U-Boot 2017.07-28721-g0826dd9492 (Dec 28 2019 - 16:39:44 +0100)                                                                    
                                                                                                                                   
CPU:   Freescale i.MX6QP rev1.0 at 792 MHz                                                                                         
Reset cause: POR                                                                                                                   
Board: nexo                                                                                                                        
I2C:   ready                                                                                                                       
DRAM:  2 GiB                                                                                                                       
MMC:   FSL_SDHC: 0, FSL_SDHC: 1                                                                                                    
Display: lvds:1080P60 (1920x1080)                                                                                                  
In:    serial                     
Out:   serial                                                                                                                      
Err:   serial                                                                                                                      
Net:   no PHY found                                                                                                                
No ethernet found.                                                                                                                 
Hit any key to stop autoboot:  0                                                                                                   
switch to partitions #0, OK                                                                                                        
mmc0 is current device                                                                                                             
Scanning mmc 0:1...                                                                                                                
Found U-Boot script /6x_bootscript                                                                                                 
4014 bytes read in 6 ms (653.3 KiB/s)                                                                                              
## Executing script at 10008000                                                                                                    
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
Error loading the OS                                                                                                               
SCRIPT FAILED: continuing...                                                                                                       
timeout irqstat=10000                                                                                                              
timeout irqstat=10000                                                                                                              
timeout irqstat=10000                                                                                                              
Card did not respond to voltage select!                                                                                            
mmc_init: -95, time 92                                                                                                             
starting USB...                                                                                                                    
USB0:   Port not available.                                                                                                        
USB1:   USB EHCI 1.00                                                                                                              
scanning bus 1 for devices... 1 USB Device(s) found                                                                                
       scanning usb for storage devices... 0 Storage Device(s) found                                                               
       scanning usb for ethernet devices... 0 Ethernet Device(s) found                                                             
                                                                                                                                   
USB device 0: unknown device                                                                                                       
=> 
```

It's strange (has to be checked once more, but after removing ``data_checksum`` flag from all partitions board started to boot a bit better, thouth it looks like services are nost starting up properly:

```
init: Starting service 'mediaextractor'...
init: Service 'mediadrm' (pid 12875) killed by signal 6
init: Service 'mediadrm' (pid 12875) killing any children in process group
init: Starting service 'media'...
mxc_cam_select_input: input(0) CSI IC MEM
init: Service 'mediaextractor' (pid 12876) killed by signal 6
init: Service 'mediaextractor' (pid 12876) killing any children in process group
init: Service 'media' (pid 12883) killed by signal 6
init: Service 'media' (pid 12883) killing any children in process group
ov5640_set_virtual_channel: virtual channel=1
mxc_cam_select_input: input(0) CSI IC MEM
init: Starting service 'zygote'...
init: Starting service 'audioserver'...
init: Starting service 'netd'...
init: Service 'zygote' (pid 12896) killed by signal 6
init: Service 'zygote' (pid 12896) killing any children in process group
init: write_file: Unable to open '/sys/android_power/request_state': No such file or directory
init: write_file: Unable to write to '/sys/power/state': Invalid argument
init: Service 'audioserver' is being killed...
init: Service 'cameraserver' is being killed...
init: Service 'netd' is being killed...
init: Service 'cameraserver' (pid 12874) killed by signal 9
init: Service 'cameraserver' (pid 12874) killing any children in process group
init: Service 'audioserver' (pid 12897) killed by signal 9
```
Not sure what causes it... Filesystems are mounted ok. Here is the logcat. What is unexpected is ``Failed to chmod /data/system_ce/0: No such file or directory``

```
01-01 00:00:09.679   222   222 I vold    : Vold 3.0 (the awakening) firing up                                                      
01-01 00:00:09.680   222   222 V vold    : Detected support for: exfat ext4 f2fs ntfs vfat                                         
01-01 00:00:09.686   222   222 W Vold    : Tearing down stale mount /mnt/shm                                                       
01-01 00:00:10.008   222   227 D vold    : e4crypt_init_user0                                                                      
01-01 00:00:10.008   222   227 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 1                 
01-01 00:00:10.008   222   227 D vold    : Preparing: /data/system/users/0                                                        
01-01 00:00:10.063   222   227 D vold    : Preparing: /data/misc/profiles/cur/0                                                    
01-01 00:00:10.064   222   227 D vold    : Preparing: /data/misc/profiles/cur/0/foreign-dex                                        
01-01 00:00:10.065   222   227 D vold    : Preparing: /data/system_de/0                                                            
01-01 00:00:10.065   222   227 D vold    : Preparing: /data/misc_de/0                                                              
01-01 00:00:10.065   222   227 D vold    : Preparing: /data/user_de/0                                                              
01-01 00:00:10.066   222   227 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0                                      
01-01 00:00:10.066   222   227 E vold    : Failed to chmod /data/system_ce/0: No such file or directory                            
01-01 00:00:10.067   222   227 E vold    : Failed to chmod /data/misc_ce/0: No such file or directory                              
01-01 00:00:10.067   222   227 E vold    : Failed to chmod /data/media/0: No such file or directory
01-01 00:00:10.068     1     1 I vdc     : 200 224 Command succeeded
```

but on another boot (after disabling the encryption) I get

```
01-01 00:00:09.459   220   220 I vold    : Vold 3.0 (the awakening) firing up                                                     
01-01 00:00:09.460   220   220 V vold    : Detected support for: exfat ext4 f2fs ntfs vfat                                        
01-01 00:00:09.466   220   220 W Vold    : Tearing down stale mount /mnt/shm                                                      
01-01 00:00:09.868   220   225 D vold    : e4crypt_init_user0                                                                     
01-01 00:00:09.868   220   225 D vold    : e4crypt_prepare_user_storage for volume null, user 0, serial 0, flags 1                
01-01 00:00:09.868   220   225 D vold    : Preparing: /data/system/users/0                                                        
01-01 00:00:09.924   220   225 D vold    : Preparing: /data/misc/profiles/cur/0                                                   
01-01 00:00:09.924   220   225 D vold    : Preparing: /data/misc/profiles/cur/0/foreign-dex                                       
01-01 00:00:09.925   220   225 D vold    : Preparing: /data/system_de/0                                                           
01-01 00:00:09.926   220   225 D vold    : Preparing: /data/misc_de/0                                                             
01-01 00:00:09.926   220   225 D vold    : Preparing: /data/user_de/0                                                             
01-01 00:00:09.927   220   225 D vold    : e4crypt_unlock_user_key 0 serial=0 token_present=0                                     
01-01 00:00:09.927   220   225 E vold    : Failed to chmod /data/system_ce/0: No such file or directory                           
01-01 00:00:09.928   220   225 E vold    : Failed to chmod /data/misc_ce/0: No such file or directory                             
01-01 00:00:09.928   220   225 E vold    : Failed to chmod /data/media/0: No such file or directory
01-01 00:00:09.929     1     1 I vdc     : 200 222 Command succeeded 
```

It seems, that the only difference between OK and NOK cases is VDC...

# dumps
## good case
### dmesg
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

### logcat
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

## bad case
### dmesg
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
### logcat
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
