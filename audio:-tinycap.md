```
timeout 3 adb shell tinycap /sdcard/file.raw -D 0 -d 0 -c 2 -r 44100 -b 16 -p 16 -n 16 ; adb pull /sdcar/file.raw
```

```
5       INT     1       MIC2 Volume                              15
```
vs
```
5       INT     1       MIC2 Volume                              20
```
[[https://github.com/bringmeup/hub/blob/master/wiki/images/mix_mic2_volume_15_vs_20.png|alt=volume15vs20]]


```
24      BOOL    1       Record Path DC Blocking                  On
```
vs
```
24      BOOL    1       Record Path DC Blocking                  Off
```
[[https://github.com/bringmeup/hub/blob/master/wiki/images/mix_record_path_dc_blocking.png|alt=dcblocking]]