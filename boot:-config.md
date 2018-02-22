boot configuration (device to read code from) is hardwired using BOOT_MODE pins, but can be changed using FUSEs. For now, default BOOT_MODE looks ok.

# boot mode

According to Reference Manual, bootmode can be selected using BOOT_MODE pins:

BOOT_MODE[1:0] | Boot Type | desc
--- | --- | ---
00|Boot From Fuses | the boot flow is controlled by the BT_FUSE_SEL eFUSE value
01|Serial Downloader
10|Internal Boot | execute the boot code from the internal boot ROM
11|Reserved

Current board config:

[[https://github.com/bringmeup/hub/blob/master/wiki/images/bootmode.png|alt=bootmode]]

Above schematic shows, that we run in 0b10 [Internal Boot mode](#internal-boot-mode)

## Boot From Fuses mode

0b00; NOT configured for our board

- If BT_FUSE_SEL = 0, indicating that the boot device (for example, flash, SD/
MMC) was not programmed yet, the boot flow jumps directly to the [Serial Downloader mode](#serial-downloader-mode).
- If BT_FUSE_SEL = 1, the normal boot flow is followed, where the ROM attempts to
boot from the selected boot device (for example, flash, SD/
MMC).

## Serial Downloader mode

0b01; NOT configured for our board

The Serial Downloader provides a means to download a program image to the chip over
the USB serial connection.

## Internal Boot mode

0b10; DEFAULT for our board

Processor continues to execute the boot code from the internal boot ROM.

- performs the hardware initialization
- loads the program image from the chosen boot device
- performs the image validation using the HAB library
- jumps to an address derived from the program image

If an error occurs during the internal boot, the boot code jumps to the [Serial Downloader mode](#serial-downloader-mode).

Boot flow is controlled by eFUSE combination, but can be overriden by GPIO if BT_FUSE_SEL=0. In our case, BOOT_CFG0-31 bits are set to 0x0000384C. See [Boot config pins](#boot-config-pins) for more details

## Boot config pins

This is how boot config is chosen on our board:

[[https://github.com/bringmeup/hub/blob/master/wiki/images/bootcfg.png|alt=bootcfg]]

Which translates to the following configuration:

```
           |MSB-----|--------|--------|-----LSB|
current:  0b00000000 00000000 00111000 01001100  =  0x0000384C
possible: 0b-------- -------- 11-0---- --110011 (everything is possible, but this requires just a simple resoldering)

BOOT_CFG4[7:0] = 0x00
BOOT_CFG3[7:0] = 0x00
BOOT_CFG2[7:0] = 0x38 = 0b00111000
BOOT_CFG1[7:0] = 0x4C = 0b01001100
```

BOOT_CFG1[7:4] | Boot device | our config
--- | --- | ---
0000 | NOR/OneNAND (EIM)
0001 | Reserved
0010 | SSD/Hard Disk (SATA)
0011 | Serial ROM (I 2 C/SPI)
010x | SD/eSD/SDXC | yes! we have 0100
011x | MMC/eMMC
1xxx | Raw NAND

For details on our boot mode see **8.5.3.3 SD, eSD, and SDXC** in application processor reference manual

It seems that BOOT_CFG1[4] configures the 'fast boot' mode:
- 0 - Normal boot we have 0
- 1 - Fast boot




