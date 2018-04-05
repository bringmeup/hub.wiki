# Kernel I2C debug
By enabling these three additional driver in kernel defconfig, You will see much more debug information in `dmesg` system log.

```
# I2C core driver
CONFIG_I2C_DEBUG_CORE=y

# I2C algorithm drivers
CONFIG_I2C_DEBUG_ALGO=y

# I2C bus driver
CONFIG_I2C_DEBUG_BUS=y
```

It's good idea to use `menuconfig` after load nexwell defconfig, to have UI interface and more help information:
```
make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm nexwell_android_defconfig
make CROSS_COMPILE=../prebuilts/gcc/linux-x86/arm/arm-eabi-4.8/bin/arm-eabi- ARCH=arm menuconfig
```

Location for that modules You can find in:
```
Device Drivers > I2C support
[*]   I2C Core debugging messages
[*]   I2C Algorithm debugging messages
[*]   I2C Bus debugging messages
```

After that, save `.config` and build `zImage`.

# Kernel documentation for i2c-dev
https://www.mjmwired.net/kernel/Documentation/i2c/dev-interface

# Nexwell I2C adapters

Currently Nexwell Board have two adapters activated:
- 0 - for camera
- 2 - for audio codec

# Build Tools
```
cd external/i2c-tools
mm -B
adb root
adb remount
adb push $OUT/system/bin/i2c* /system/bin
```

# How to check, set, get and dump registers
## Check running I2C adapters (i2cdetect)

```
nexo:/ # i2cdetect -l                                                                                                                                                                                       
i2c-0   i2c             21a0000.i2c                             I2C adapter
i2c-2   i2c             21a8000.i2c                             I2C adapter
```

## Read single address (i2cget)

Usage:
```
i2cget [-f] [-y] I2CBUS CHIP-ADDRESS [DATA-ADDRESS [MODE]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (read byte data, default)
    w (read word data)
    c (write byte/read byte)
    Append p for SMBus PEC
```

Example:

```
nexo:/ # i2cget -f -y 2 0x10 0xff b                                                                                                                                                                             
0x52
```

- I2CBUS - the number of adapter, for example 2 is equal /dev/i2c-2
- ADDRESS - address of slave device, 0x10 is MAX98090
- MODE - `b` for byte `w` or `W` for words, `c` - don't know yet

## Write single value (i2cset)

Usage:
```
i2cset [-f] [-y] [-m MASK] I2CBUS CHIP-ADDRESS DATA-ADDRESS [VALUE] ... [MODE]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    c (byte, no value)
    b (byte data, default)
    w (word data)
    i (I2C block data)
    s (SMBus block data)
    Append p for SMBus PEC
```

Example (SW reset MAX98091, restore all reg values to POR):
```
nexo:/ # i2cset -f -y -m 0x80 2 0x10 0x00 0xff
```

## Dump registers (i2cdump)

Usage:
```
i2cdump [-f] [-y] [-r first-last] I2CBUS ADDRESS [MODE [BANK [BANKREG]]]
  I2CBUS is an integer or an I2C bus name
  ADDRESS is an integer (0x03 - 0x77)
  MODE is one of:
    b (byte, default)
    w (word)
    W (word on even register addresses)
    s (SMBus block)
    i (I2C block)
    c (consecutive byte)
    Append p for SMBus PEC
```

Example, dump whole MAX98090 registers:

```
Nexo:/ # i2cdump -f -y -r 0x00-0xff 2 0x10 b
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: 00 00 00 04 00 00 00 00 00 00 00 00 00 00 1b 00    ...?..........?.
10: 14 14 00 00 00 00 00 03 03 00 00 00 00 00 00 00    ??.....??.......
20: 00 00 00 00 00 00 88 00 00 00 00 00 1a 1a 00 00    ......?.....??..
30: 00 2c 2c 00 00 00 00 00 00 15 00 00 15 00 00 00    .,,......?..?...
40: 00 00 00 00 06 00 53 7d 35 27 91 7f dc 3e a7 70    ....?.S}5'???>?p
50: 88 7d 78 33 1c ba 08 e2 61 f7 77 62 06 26 ad a5    ?}x3????a?wb?&??
60: 4b f9 16 20 43 83 d5 0a 30 a0 62 4d da 75 2c 38    K?? C???0?bM?u,8
70: b9 9c 65 8b d4 00 fe 4d 29 34 73 07 da 9d 1e 3d    ??e??.?M)4s????=
80: c5 4e ba 00 88 f3 3e ed e5 a5 ca d1 3c be a2 f6    ?N?.??>?????<???
90: f0 94 73 d1 82 01 8a ce de e1 d2 ac 9a f1 4d 3d    ??s???????????M=
a0: 22 80 8a b2 d6 bf 4a 4b fd 4d 64 1c 37 20 f8 77    "?????JK?Md?7 ?w
b0: a3 14 3b f2 e2 bc 43 ee 80 ca 4a 6f d6 61 03 03    ??;???C???Jo?a??
c0: 00 1b 10 00 00 00 00 00 00 00 00 00 00 00 00 00    .??.............
d0: 00 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00    ..0.............
e0: 01 00 00 00 83 1f 1f 0a 0a 00 00 00 00 00 00 00    ?...?????.......
f0: 00 00 00 00 00 00 10 00 07 01 00 00 00 00 00 52    ......?.??.....R
```