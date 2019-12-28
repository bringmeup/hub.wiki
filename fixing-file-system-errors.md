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

This probably means that we can (and should) disable metadata_csum