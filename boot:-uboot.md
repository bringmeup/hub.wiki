prerequisite:
```
$ sudo apt-get install gcc-arm-linux-gnueabihf
```

build ``u-boot``:
```
$ cd bootable/bootloader/uboot-imx/
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm distclean
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm nexo_defconfig
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm -j 3
```

Some random notes from internet
https://community.nxp.com/docs/DOC-95017

## imx_usb_loader
First, build ``imx_usb_loader``:
```
$ git clone https://github.com/boundarydevices/imx_usb_loader.git
$ cd imx_usb_loader
$ make
```

Then to load ``u-boot.imx`` file using ``imx_usb_loader``:
```
$ sudo ../imx_usb_loader/imx_usb u-boot.imx
```
it will:
- push DCD to OCRAM, ROM will execute it and configure RAM
- push ``u-boot`` to RAM
- start ``u-boot``

### what works
- UART work
- LED between CANH-CANL sort of works (it's very dim)
- mmc1 works
```
=> mmc dev 1  (one which does not allow boot)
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

- mmc3 works (one which should allow boot)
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

## random notes on device Configuration Data (DCD)
The tool used to 'glue' the ``u-boot`` with DCD and create final ``u-boot.imx`` image works like this:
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

