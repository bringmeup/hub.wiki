luminance (works)
```
$ cat /sys/bus/iio/devices/iio\:device0/in_illuminance_raw
624
```

proximity (does not work)
```
$ cat /sys/bus/iio/devices/iio\:device0/in_proximity_raw
0
```

luminance via i2cdump (works)
```
$ i2cdump -f -y -r 0x09-0x09 2 0x51 w                                   
     0,8  1,9  2,a  3,b  4,c  5,d  6,e  7,f
08:      09d7 
```

proximity via i2cdump (does not work)
```
$ i2cdump -f -y -r 0x08-0x08 2 0x51 w                                   
     0,8  1,9  2,a  3,b  4,c  5,d  6,e  7,f
08: 0000 
```

dump all registers:
```
i2cdump -f -y -r 0x00-0x0e 2 0x51 w                                   
     0,8  1,9  2,a  3,b  4,c  5,d  6,e  7,f
00: 0100 e8d1 0000 0a00 0000 e8d1 0000 0000 
08: 0000 05f0 0084 0000 0000 0000 1058
```

sample setting of a 0x04 register to 0x021c value:
```
i2cset -f -y 2 0x51 0x04 0x021c w
```