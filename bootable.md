kernel:
```
$ cd kernel_imx/
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm nexwell_android_defconfig
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm dtbs
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm zImage
```

uboot prerequisite:
```
$ sudo apt-get install gcc-arm-linux-gnueabihf
```

uboot:
```
$ cd bootable/bootloader/uboot-imx/
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm distclean
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm nexo_defconfig
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm -j 3
```

Some random notes from internet
https://community.nxp.com/docs/DOC-95017

# Issue with uboot
After u-boot.imx is built and burned to SDCARD, it does not work.
I tried turning a LED on from ``nexo.c`` and even by using DCD, and it still does not work.

## LED from DCD
```
$ hexdump -C u-boot.imx | head -n 3
00000000  d1 00 20 40 00 00 80 17  00 00 00 00 2c f4 7f 17  |.. @........,...|
00000010  20 f4 7f 17 00 f4 7f 17  00 00 00 00 00 00 00 00  | ...............|
00000020  00 f0 7f 17 00 80 07 00  00 00 00 00 d2 03 30 40  |..............0@| <- last 4B is DCD header
```
DCD header:
- tag: d2
- len: 03 30
- ver: 40

Acording to IMX6 PDF: ``Version: A single-byte field set to 0x41`` - not sure if it matters.


