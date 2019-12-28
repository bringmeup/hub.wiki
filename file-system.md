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