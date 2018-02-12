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