This is how to get the code:
```
$ repo init -u git://github.com/bringmeup/android-manifest.git -b nexwell-imx-n7.1.1_1.0.0-ga
$ repo sync
```

This is how to build:
```
$ source build/envsetup.sh
$ lunch nexo-eng
$ make -j3
```

Required packages:

this:
```
FAILED: /bin/bash -c "(mkdir -p out/target/product/nexo/boot/ ) && (mkimage -A arm -O linux -T script -C none -a 0 -e 0 -n \"boot script\" -d device/nexwell/nexo/6x_bootscript.txt out/target/product/nexo/boot/6x
_bootscript )"
```
is resolved by:
```
sudo apt-get install u-boot-tools
```
this:
```
/bin/sh: 1: lzop: not found 
```
is resolved by:
```
sudo apt-get install lzop
```