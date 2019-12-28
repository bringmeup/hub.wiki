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