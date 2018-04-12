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