# boot

## boot mode

According to Reference Manual, bootmode can be selected using BOOT_MODE pins:

BOOT_MODE[1:0] | Boot Type | desc
--- | --- | ---
00|Boot From Fuses | the boot flow is controlled by the BT_FUSE_SEL eFUSE
value
01|Serial Downloader
10|Internal Boot
11|Reserved

Current board config:

[[https://github.com/bringmeup/hub/blob/master/wiki/images/bootmode.png|alt=octocat]]

This means we run in 10 - "Internal Boot" mode

### Boot From Fuses mode 00b

- If BT_FUSE_SEL = 0, indicating that the boot device (for example, flash, SD/
MMC) was not programmed yet, the boot flow jumps directly to the [Serial Downloader](#serial-downloader).
- If BT_FUSE_SEL = 1, the normal boot flow is followed, where the ROM attempts to
boot from the selected boot device (for example, flash, SD/
MMC).


### Internal Boot mode 10b


## Serial Downloader

The Serial Downloader provides a means to download a program image to the chip over
the USB serial connection.