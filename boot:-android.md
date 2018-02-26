It still does not work and it's a bit messy, but at least kernel starts to boot.

```
$ sudo ./device/nexwell/mksdcard.sh /dev/mmcblkp0
```
Insert this SD card to the 'secondary' SD slot, and reset uboot. It will automatically scan both SD card slots, and find ``boot`` partition with ``u-boot`` scripts and ``zImage``

```
Scanning mmc 1:1...
Found U-Boot script /6x_bootscript
4355 bytes read in 6 ms (708 KiB/s)
## Executing script at 10008000
** File not found uEnv.txt **
337984 bytes read in 39 ms (8.3 MiB/s)
8365600 bytes read in 415 ms (19.2 MiB/s)
1636441 bytes read in 82 ms (19 MiB/s)
Kernel image @ 0x10800000 [ 0x000000 - 0x7fa620 ]
## Loading init Ramdisk from Legacy Image at 13800000 ...
   Image Name:   RAM Disk
   Image Type:   ARM Linux RAMDisk Image (gzip compressed)
   Data Size:    1636377 Bytes = 1.6 MiB
   Load Address: 00000000
   Entry Point:  00000000
   Verifying Checksum ... OK
## Flattened Device Tree blob at 13000000
   Booting using the fdt blob at 0x13000000
   reserving fdt memory region: addr=13000000 size=d000
   Using Device Tree in place at 13000000, end 1300ffff

Starting kernel ...

Booting Linux on physical CPU 0x0
Initializing cgroup subsys cpu
Initializing cgroup subsys cpuacct
Linux version 4.1.15-g9b98ca7 (nazgee@nazgee-box) (gcc version 4.8 (GCC) ) #5 SMP PREEMPT Mon Feb 26 02:25:04 CET 2018
CPU: ARMv7 Processor [412fc09a] revision 10 (ARMv7), cr=10c53c7d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine model: Nexwell i.MX6 Quad Plus Nitrogen6 Max Board

...
```

