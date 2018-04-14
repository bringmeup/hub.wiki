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