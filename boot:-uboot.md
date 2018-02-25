# building u-boot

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

# porting status
What works:
- UART
- ethernet
- bootable mmc (0) and auxillary 3 (1) works (writing to them is fine, reading from them not so much)
```
=> mmc dev 0 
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

TODO:
- prepare some 'helpers' for updating the ``u-boot`` from ``u-boot`` (e.g. a script that will download image using eth and then flash SD card automatically)
- fix ETH ethaddress issues (in order to play with ETH mac has to be set manually using ``setenv ethaddress 01:00:foo...``)
- consider enabling LCD/lvds from u-boot (can be easier than kernel)
- reading more than 1 sector from SD card does not work... fortunately, writing does
```
=> mmc read 0x12000000 0x0 0x3

MMC read: dev # 0, block # 0, count 3 ... timeout irqstat=10100
0 blocks read: ERROR
```


# flashing the SD card
This will reformat the SD card, push u-boot to it, and create partition layout I would like to have:
```
$ cd bootable/bootloader/uboot-imx
$ sudo ./burn.sh /dev/mmcblk0
```
This is not a final script that will be used to 'flash the whole thing'. It's just for ``u-boot`` development.
That said, partition creation is not strictly required, but ``burn.sh`` script create them anyway.

This is the partition layout:
```
#  +-----+------+--------+-----+-----------+----------------
#  | MBR |  ... | u-boot | ... |u-boot env | FAT partitions ...
#  +-----+------+--------+-----+-----------+----------------
#  0     512    1024           1Mi         20Mi
```
Some random notes on the proposed partition layout
- MBR starts at 0 (nothing special here)
- 1024 is the 'magic' number IMX requires -- this is where ROM will look for bootloader. This is **the only section strictly required by u-boot**, and it's address can't be different
- u-boot environment starts at 1MiB, which means that ``u-boot`` image can't be larger than 1Mi - 1024 bytes (should be enough, 0.5MB so far)
- u-boot environment can get corrupted (or corrupt u-boot) if u-boot will get too big
- there is ~19MB of 'free space' that can be used for non-volatile stuff that does not necessarily belong to the file system (not sure if we need that much, or even at all)


# updating u-boot from u-boot
Two simple steps:
1. download the u-boot.imx
2. flash the u-boot.imx to bootable sd-card

## downloading u-boot.imx
Can be done using ethernet (faster, but requires TFTP or NFS setup on host side) or serial (slower, but no setup on host side is required)

Assuming your NFS setup is done the same as mine, and that your ip addresses match mine, this is what you can do to quickly download and burn:
```
=> run uload
BOOTP broadcast 1
DHCP client bound to address 192.168.1.148 (2 ms)
#################################################################
done
Bytes transferred = 502784 (7ac00 hex)

=> run uburn
switch to partitions #0, OK
mmc0 is current device
MMC write: dev # 0, block # 2, count 1792 ... 1792 blocks written: OK

=> reset
resetting ...
```

If the ip addresses don't match yours, use ``setenv`` to modify the ``uload`` variable, and then ``saveenv`` to store your changes.

### downloading u-boot.imx using NFS
Preparing your host is basically:
- installing ``nfs server``
- preparing content to be shared (e.g. by symlinking)
- configuring ``nfs server``
- restarting ``nfs server``
```
$ sudo apt install nfs-kernel-server
$ sudo mkdir /srv/aosp/
$ cd /srv/aosp/
$ sudo ln -s /path/to/your/uboot/dir uboot
$ cat 
/srv/aosp/uboot/  192.168.1.1/24(ro,sync,no_root_squash)
/srv/aosp/boot/   192.168.1.1/24(ro,sync,no_root_squash)
/srv/aosp/rootfs/ 192.168.1.1/24(ro,sync,no_root_squash)
$ sudo systemctl restart nfs-kernel-server.service
```
Assuming your host is ready, download the image (use ``tail -f /var/log/syslog`` for debugging)
```
=> nfs 0x12000000 192.168.1.100:/srv/aosp/uboot/u-boot.imx                                                                      
#################################################################
         ##################################
done
Bytes transferred = 502784 (7ac00 hex)
```

### downloading u-boot.imx using serial
- invoke ``loadx`` in ``u-boot`` console
- send ``u-boot.imx`` file using xmodem protocol (in minicom use "ctrl+a z" "S" "xmodem")
- image will be available @ 0x12000000

## flashing u-boot.imx

- calculate size to burn in blocks, e.g. 0.5MB / 512 = 0x400
- know where your image is (0x12000000 is RAM address where image is downloaded to using ``loadx`` (xmodem/serial))
- flash the image to `bootable` sdcard (0 on our board), at the 2nd block (2nd block = 1024B, which is where ROM starts to look for bootloader)
```
=> mmc dev 0
switch to partitions #0, OK
mmc0 is current device
=> mmc write 0x12000000 0x2 0x400
MMC write: dev # 0, block # 2, count 1024 ... 1024 blocks written: OK
```
- reset
```
=> reset
```
- profit

# random notes: using imx_loader to flash the board (deprecated, we have sdcard now)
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

# random notes: device Configuration Data (DCD)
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

