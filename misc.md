# bootanimation
To test full sequence in a loop, invoke this:
```
$ adb shell "setprop service.bootanim.exit 0; while [ true ]; do start bootanim ; sleep 8 ; stop bootanim; done"
```

At the same time you can push update ``botanimation.zip`` to ``/system/media`` and notice it get's loaded in next iteration of the code above