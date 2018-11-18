build ``kernel``:
```
$ cd kernel_imx/
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm nexwell_android_defconfig
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm dtbs
$ make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm zImage
```

custom script to play with kernel:
```
JOBS=10
OUT=/media/nazgee/65cc8484-ddd4-4857-b833-895b0a96d5fd/aosp/out/target/product/nexo

adb connect 192.168.1.148
#adb connect 192.168.1.171
adb root &
sleep 2
adb connect 192.168.1.148
#adb connect 192.168.1.171
adb remount

make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm nexwell_android_defconfig

make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm dtbs -j $JOBS
cp arch/arm/boot/dts/imx6qp-nexo.dtb $OUT/boot
adb push arch/arm/boot/dts/imx6qp-nexo.dtb /boot/

make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm zImage -j $JOBS
cp arch/arm/boot/zImage $OUT/boot/
adb push arch/arm/boot/zImage /boot/

make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm modules -j $JOBS
cp ./drivers/net/wireless/ti/wl18xx/wl18xx.ko $OUT/system/lib/modules/
adb push ./drivers/net/wireless/ti/wl18xx/wl18xx.ko /system/lib/modules/

```