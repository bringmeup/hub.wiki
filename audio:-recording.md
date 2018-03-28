# status
``tinycap`` can be used to record sound. Unfortunately, quality is not the best, but I think it's not our fault.
AOSP recording still does not work.

# mux config
- microphone which is next to the camera is connected to ``IN56`` of ``MIC2`` path
- microphone which (acoording to schematics) is somewhere around display is connected to ``IN12`` of ``MIC1`` path

I was not able to test ``IN12`` microphone (I think I have *bare wires there -- not populated on my board)

This is a mux config of an ``IN56`` microphone (tested):
```
5       INT     1       MIC2 Volume                              18
24      BOOL    1       Record Path DC Blocking                  On
144     ENUM    1       MIC2 Mux                                 IN56
126     BOOL    1       Right ADC Mixer MIC1 Switch              Off
127     BOOL    1       Right ADC Mixer MIC2 Switch              On
133     BOOL    1       Left ADC Mixer MIC1 Switch               Off
134     BOOL    1       Left ADC Mixer MIC2 Switch               On
143     ENUM    1       DMIC Mux                                 ADC
```


This is a mux config of an ``IN12`` microphone (not tested):
```
5       INT     1       MIC1 Volume                              18
24      BOOL    1       Record Path DC Blocking                  On
144     ENUM    1       MIC1 Mux                                 IN12
126     BOOL    1       Right ADC Mixer MIC1 Switch              On
127     BOOL    1       Right ADC Mixer MIC2 Switch              Off
133     BOOL    1       Left ADC Mixer MIC1 Switch               On
134     BOOL    1       Left ADC Mixer MIC2 Switch               Off
143     ENUM    1       DMIC Mux                                 ADC
```

Some of the mux configs are the same for both microphones and have default values, but (probably) they also must be set explicitly (in case something changes them)

**note:** I've noticed that there are some ``ADC`` related controls available -- unfortunately, I have not tested them, but they look promissing:
```
12      INT     1       ADCL Boost Volume                        0
13      INT     1       ADCR Boost Volume                        0
14      INT     1       ADCL Volume                              12
15      INT     1       ADCR Volume                              12
```

# recording
```
$ timeout 3 adb shell tinycap /sdcard/file.raw -D 0 -d 0 -c 2 -r 44100 -b 16 -p 16 -n 16
$ adb pull /sdcard/file.raw
```

# importing to audacity
```
File -> Import -> Raw data...
```
[[https://github.com/bringmeup/hub/blob/master/wiki/images/audacity_tinycap.png|alt=audacity]]

## mux example: MIC2 Volume
- mux: ``5       INT     1       MIC2 Volume``
- value: ``15 vs 20``

[[https://github.com/bringmeup/hub/blob/master/wiki/images/mix_mic2_volume_15_vs_20.png|alt=volume15vs20]]

## mux example: Record Path DC Blocking
- mux: ``24      BOOL    1       Record Path DC Blocking``
- value: ``On vs Off``

[[https://github.com/bringmeup/hub/blob/master/wiki/images/mix_record_path_dc_blocking.png|alt=dcblocking]]