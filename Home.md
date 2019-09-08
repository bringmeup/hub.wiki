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
```
sudo apt-get install u-boot-tools
```