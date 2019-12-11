# read kernel logs from *previous* boot
To analyze reasons of unexpected reboots, this can be done
```
$ adb shell cat /sys/fs/pstore/console-ramoops-0 
```
# disable selinux
* stop u-boot boot 
* force selinux settings
```
setenv selinux permissive
saveenv
reset
```

# disable media automount on Linux host
This should make ``mksdcard.sh`` script more reliable -- sometimes partition are mounted by ``gnome`` making it impossible to work with for flasher scrtipt:
```
$ cat etc/udev/rules.d/10-prohibitmount.rules
ACTION=="add|change", SUBSYSTEM=="block", ENV{UDISKS_IGNORE}="1"
```

# build and flash 'platform' application
If app is properly added to the image it will be ``dexopted`` during the build, and deployed on a system partition. But sometimes you might want to manually build just a single application instead of deploying a full image. This is how to do it:
```
$ mmm DEX_PREOPT_DEFAULT=nostripping packages/services/Unlocker/
$ adb install out/target/product/nexo/obj/APPS/Unlocker_intermediates/package.apk
```

# updating frameworks-res
This is needed when you change something in the ``device/nexwell/nexo/overlay`` or ``device/nexwell/common/overlay`` and you want to test it as quickly, as possible:

```
aosp$ mmm -j4  frameworks/base/core/res/
aosp$ adb push out/target/product/nexo/system/framework/framework-res.apk /system/framework/
aosp$ adb reboot
```
*note:* make sure file-sytstem is remounted

# remounting file-system
This is needed to update anything on the ``read-only`` partitions

```
$ adb connect 192.168.1.148 && adb root && adb connect 192.168.1.148 && adb remount 
```
*note:* you might have to run the above command few times until you get ``remount succeeded`` result

# bootanimation tuning
To help with graphical design it can be run in a loop, like this
```
$ adb shell setprop service.bootanim.exit 0
$ adb shell "while [ true ]; do start bootanim ; sleep 8 ; stop bootanim; done"
```

At the same time you can push update ``botanimation.zip`` to ``/system/media`` and notice it get's loaded in next iteration of the code above

# Get screenshot
```
adb shell screencap -p > screen_$(date +%Y%m%d_%H%M%S).png
```

# ET Go Home
```
adb shell input keyevent 3
```