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
It turned out, that only a limited set of registers can be accessed from DCD, and GPIO regs are not allowed. But when looking into DCD I observed minor issue in the file format:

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

## Device Configuration Data (DCD)

The tool used to 'glue' the ``u-boot`` with DCD and create final image works like this:
```
./tools/mkimage -n board/boundary/nexo/nexo.cfg.cfgtmp -T imximage -e 0x17800000 -d u-boot.bin u-boot.imx
```

It can 'query' the image as well. When ``u-boot.imx`` is queried, it looks that everything is OK:
```
$ ./tools/mkimage -l ./u-boot.imx 
Image Type:   Freescale IMX Boot Image
Image Ver:    2 (i.MX53/6/7 compatible)
Mode:         DCD
Data Size:    491520 Bytes = 480.00 KiB = 0.47 MiB
Load Address: 177ff420
Entry Point:  17800000
```

## imx_usb_loader
In order to load ``u-boot`` using ``imx_usb_loader`` do this:
```
$ git clone https://github.com/boundarydevices/imx_usb_loader.git
$ cd imx_usb_loader
$ make
```

to load ``u-boot.imx`` file
```
$ sudo ../imx_usb_loader/imx_usb u-boot.imx
```

### what works
- UART work
- LED between CANH-CANL sort of works (it's very dim)
- mmc1 works
```
=> mmc dev 1  
switch to partitions #0, OK
mmc1 is current device
=> mmcinfo  
Device: FSL_SDHC
Manufacturer ID: 2
OEM: 544d
Name: SA01G 
Tran Speed: 50000000
Rd Block Len: 512
SD version 2.0
High Capacity: No
Capacity: 972 MiB
Bus Width: 4-bit
Erase Group Size: 512 Bytes
```

- mmc3 works
```
=> mmc dev 0
switch to partitions #0, OK
mmc0 is current device
=> mmcinfo  
Device: FSL_SDHC
Manufacturer ID: 2
OEM: 544d
Name: SA04G 
Tran Speed: 50000000
Rd Block Len: 512
SD version 3.0
High Capacity: Yes
Capacity: 3.6 GiB
Bus Width: 4-bit
Erase Group Size: 512 Bytes
=> 
```

### what does not work
- ethernet
- boot from SD