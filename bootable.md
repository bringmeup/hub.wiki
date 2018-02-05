kernel:
```
$ cd kernel_imx/
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm nexwell_android_defconfig
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm dtbs
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm zImage
```
uboot:
```
$ cd bootable/bootloader/uboot-imx/
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm distclean
$ make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm nitrogen6q_defconfig
$ make make CROSS_COMPILE=arm-linux-gnueabihf- ARCH=arm
```