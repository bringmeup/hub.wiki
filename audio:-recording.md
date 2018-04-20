# Problem with Analog Amplification
## Description
Wrong implementation of Analog Amplification block cause that We cannot use these mixer controls to control the level of amplification for analog input from mic:

```
"MIC1 Boost Volume"
"MIC2 Boost Volume"
"MIC1 Volume"
"MIC2 Volume"
```

For ``MIC1 Boost Volume`` and ``MIC2 Boost Volume`` the passed value will never works. What more, these values are from assumption wrong because ADC Boost can be in one from 4 positions:
* Disabled
* 0db
* +20db
* +30db

On the other side the these mixer control in MAX98090 have only 3 values:
```
$ adb shell tinymix 2
MIC1 Boost Volume: 0 (range 0->2)
$ adb shell tinymix 3
MIC2 Boost Volume: 0 (range 0->2)
```

Probably developers plans was to add additional control to first set if ADC amplification is enabled and after that use one from three level of gain. These mayby true because in the code I found a lines below which are not used anywhere and no one mixer control use them:

```
static SOC_ENUM_SINGLE_DECL(max98090_pa1en_enum,
			    M98090_REG_MIC1_INPUT_LEVEL,
			    M98090_MIC_PA1EN_SHIFT,
			    max98090_micpre_text);

static SOC_ENUM_SINGLE_DECL(max98090_pa2en_enum,
			    M98090_REG_MIC2_INPUT_LEVEL,
			    M98090_MIC_PA2EN_SHIFT,
			    max98090_micpre_text);
```

## Solution
To resolve that problem the best way and the easiest is to set default registers in max98090.c which are responsible for ADC amplification to arbitrary value.

To set ADV Gain one register is used per microphone:
* MIC1 - 0x10
* MIC2 - 0x11

In that one 8bit register We have two values to set ``PA2EN[6:5]`` and ``PGAM2[4:0]`` (complementary for ``MIC1`` are ``PA1EN`` and ``PGAM2``). Table of values for these two are:

**PA2EN**
* 0x0 - Disabled
* 0x1 - 0db
* 0x2 - 20db
* 0x3 - 30db

**PGAM2**
* 0x1f...0x14 - 0db
* 0x13 - +1db
* 0x12 - +2db
* 0x11 - +3db
* 0x10 - +4db
* 0x0f - +5db
* 0x0e - +6db
* 0x0d - +7db
* 0x0c - +8db
* 0x0b - +9db
* 0x0a - +10db
* 0x09 - +11db
* 0x08 - +12db
* 0x07 - +13db
* 0x06 - +14db
* 0x05 - +15db
* 0x04 - +16db
* 0x03 - +17db
* 0x02 - +18db
* 0x01 - +19db
* 0x00 - +20db

So base on above We can set default value from the range 0db-50db amplification for ADC.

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