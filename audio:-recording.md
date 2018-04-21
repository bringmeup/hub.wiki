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

Probably developers plans was to have two mixer controls, one for enable/disable analog amp second to set analog boost value from 3 possible. I found some lines in the code which may confirm my suspections. These lines below are prepared to enable Analog Amp but are never used in Mix Ctrl:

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

## Goal
The goal is to set one 8bit register per channel ``0x10`` for MIC1 and ``0x11`` for MIC2 with correct values which will corresponds to selected Amp Gain.

In that one 8bit register We have two values to set ``PA2EN[6:5]`` and ``PGAM2[4:0]`` (complementary for ``MIC1`` are ``PA1EN`` and ``PGAM1``). Table of values for these two are:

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

## Solution 1 - Not working
First the easiest idea is to set default registers in max98090.c which are responsible for ADC amplification to arbitrary value.

So base on above We can set default value from the range 0db-50db amplification for ADC.
Because the analog gain is always better then ADC, assumption is to use 50db amplification.
To do that change default register in max98090.c from ``0x14`` to ``0x60``.

```
	...
	{ 0x10, 0x60 }, /* 10 Mic1 Input Level */
	{ 0x11, 0x60 }, /* 11 Mic2 Input Level */
	...
```

But this solution didn't work. Instead ``0x60`` value I've got ``0x20``. Looks like control logic so much sucks that We need to do solution 2.

## Solution 2 - OK
Add own mixer controls and remove already existing one.
I removed old implementation of Boost and Volume for MIC1/2 and add a new enumeration controls for that registers.

Already implemented:

https://github.com/bringmeup/linux-imx6/commit/fade2f4fea252041d608ce58024f1cf2c16476d1

https://github.com/bringmeup/android_hardware_imx/commit/4a0d1dbabebcf3a5ebdd84fc6d3bfcf3822dd4a6

# The best amplification values
I made several tests to select the best pair Analog-ADC amplification. Assumption was that Analog Amp is better so We should set up as much gain as We can and help with ADC to get some more decybels.

So far the best found settings are:
* MIC2 Boost - 30db
* MIC2 Volume - 20db
* ADCL Boost - 6db
* ADCR Boost - 6db
* ADCL Volume - 0 db
* ADCL Volume - 0 db

## Some screens from tests
Below screenshots presents a constantly set ADC amplification and different Analog gain which is changed after each 10 seconds: 0db/10db/20db/30db/40db/50db.

### Test conditions
I spoke some phrases from distant 0.5 meter from device with a normal voice level just like speaking with someone.

### ADC Boost 0db & ADC Volume 0db
[[https://github.com/bringmeup/hub/blob/master/wiki/images/analog_only.png|alt=analog_only]]

### ADC Boost 6db & ADC Volume 0db
[[https://github.com/bringmeup/hub/blob/master/wiki/images/adc_6db.png|alt=adc_6db]]

### ADC Boost 12db & ADC Volume 0db
[[https://github.com/bringmeup/hub/blob/master/wiki/images/adc_12db.png|alt=adc_12db]]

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