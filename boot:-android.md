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

Also, bootinf via network sort-of works:
```
U-Boot 2017.07-28707-gf4b7a1a (Feb 26 2018 - 05:02:45 +0100)

CPU:   Freescale i.MX6QP rev1.0 at 792 MHz
Reset cause: POR
Board: nexo
I2C:   ready
DRAM:  2 GiB
MMC:   FSL_SDHC: 0, FSL_SDHC: 1
Display: lvds:AUO-FHD-IN15-12V (1920x1080)
In:    serial
Out:   serial
Err:   serial
Net:   using PHY at 3
FEC [PRIME]
Hit any key to stop autoboot:  0 
switch to partitions #0, OK
mmc0 is current device
Scanning mmc 0:1...
timeout irqstat=10000
timeout irqstat=10000
timeout irqstat=10000
Card did not respond to voltage select!
mmc_init: -95, time 52
FEC Waiting for PHY auto negotiation to complete....... done
BOOTP broadcast 1
DHCP client bound to address 192.168.1.148 (3 ms)
###########
done
Bytes transferred = 51221 (c815 hex)
#################################################################
         #################################################################
         #################################################################
         #################################################################
         ############################################################
done
Bytes transferred = 1636441 (18f859 hex)
#################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #################################################################
         #########
done
Bytes transferred = 8365600 (7fa620 hex)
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
   Using Device Tree in place at 13000000, end 1300f814

Starting kernel ...

Booting Linux on physical CPU 0x0
Initializing cgroup subsys cpu
Initializing cgroup subsys cpuacct
Linux version 4.1.15-g9b98ca7 (nazgee@nazgee-box) (gcc version 4.8 (GCC) ) #5 SMP PREEMPT Mon Feb 26 02:25:04 CET 2018
CPU: ARMv7 Processor [412fc09a] revision 10 (ARMv7), cr=10c53c7d
CPU: PIPT / VIPT nonaliasing data cache, VIPT aliasing instruction cache
Machine model: Freescale i.MX6 Quad Plus NEXO Board
cma: Reserved 448 MiB at 0x2a000000
Memory policy: Data cache writealloc
PERCPU: Embedded 13 pages/cpu @f6eb7000 s22336 r8192 d22720 u53248
Built 1 zonelists in Zone order, mobility grouping on.  Total pages: 522272
Kernel command line: console=ttymxc2,115200 vmalloc=128M consoleblank=0 rootwait androidboot.hardware=freescale androidboot.bootdev=
mmcblk1 androidboot.serialno=00 cma=448M
PID hash table entries: 4096 (order: 2, 16384 bytes)
Dentry cache hash table entries: 131072 (order: 7, 524288 bytes)
Inode-cache hash table entries: 65536 (order: 6, 262144 bytes)
Memory: 1599148K/2096128K available (10240K kernel code, 1065K rwdata, 4008K rodata, 1024K init, 620K bss, 38228K reserved, 458752K 
cma-reserved, 1195008K highmem)
Virtual kernel memory layout:
    vector  : 0xffff0000 - 0xffff1000   (   4 kB)
    fixmap  : 0xffc00000 - 0xfff00000   (3072 kB)
    vmalloc : 0xf7800000 - 0xff000000   ( 120 MB)
    lowmem  : 0xc0000000 - 0xf7000000   ( 880 MB)
    pkmap   : 0xbfe00000 - 0xc0000000   (   2 MB)
    modules : 0xbf000000 - 0xbfe00000   (  14 MB)
      .text : 0xc0008000 - 0xc0b00000   (11232 kB)
      .init : 0xc1000000 - 0xc1100000   (1024 kB)
      .data : 0xc1100000 - 0xc120a658   (1066 kB)
       .bss : 0xc120c000 - 0xc12a723c   ( 621 kB)
SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
Preemptible hierarchical RCU implementation.
        Additional per-CPU info printed with stalls.
NR_IRQS:16 nr_irqs:16 16
L2C-310 erratum 769419 enabled
L2C-310 enabling early BRESP for Cortex-A9
L2C-310 full line of zeros enabled for Cortex-A9
L2C-310 ID prefetch enabled, offset 16 lines
L2C-310 dynamic clock gating enabled, standby mode enabled
L2C-310 cache controller enabled, 16 ways, 1024 kB
L2C-310: CACHE_ID 0x410000c8, AUX_CTRL 0x76470001
mxc_clocksource_init 3000000
Switching to timer-based delay loop, resolution 333ns
sched_clock: 32 bits at 3000kHz, resolution 333ns, wraps every 715827882841ns
clocksource mxc_timer1: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 637086815595 ns
Console: colour dummy device 80x30
Calibrating delay loop (skipped), value calculated using timer frequency.. 6.00 BogoMIPS (lpj=30000)
pid_max: default: 32768 minimum: 301
Security Framework initialized
SELinux:  Initializing.
AppArmor: AppArmor disabled by boot time parameter
Mount-cache hash table entries: 2048 (order: 1, 8192 bytes)
Mountpoint-cache hash table entries: 2048 (order: 1, 8192 bytes)
Initializing cgroup subsys freezer
Initializing cgroup subsys debug
CPU: Testing write buffer coherency: ok
CPU0: thread -1, cpu 0, socket 0, mpidr 80000000
Setting up static identity map for 0x10100000 - 0x10100058
CPU1: thread -1, cpu 1, socket 0, mpidr 80000001
CPU2: thread -1, cpu 2, socket 0, mpidr 80000002
CPU3: thread -1, cpu 3, socket 0, mpidr 80000003
Brought up 4 CPUs
SMP: Total of 4 processors activated (24.00 BogoMIPS).
CPU: All CPU(s) started in SVC mode.
devtmpfs: initialized
VFP support v0.3: implementor 41 architecture 3 part 30 variant 9 rev 4
clocksource jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 19112604462750000 ns
pinctrl core: initialized pinctrl subsystem
NET: Registered protocol family 16
DMA: preallocated 256 KiB pool for atomic coherent allocations
cpuidle: using governor ladder
cpuidle: using governor menu
CPU identified as i.MX6QP, silicon rev 1.0
hw-breakpoint: found 5 (+1 reserved) breakpoint and 1 watchpoint registers.
hw-breakpoint: maximum watchpoint size is 4 bytes.
imx6q-pinctrl 20e0000.iomuxc: initialized IMX pinctrl driver
imx-gpc 20dc000.gpc: no fsl,ldo-bypass found!
mxs-dma 110000.dma-apbh: initialized
2020000.serial: ttymxc0 at MMIO 0x2020000 (irq = 23, base_baud = 5000000) is a IMX
21e8000.serial: ttymxc1 at MMIO 0x21e8000 (irq = 295, base_baud = 5000000) is a IMX
21ec000.serial: ttymxc2 at MMIO 0x21ec000 (irq = 296, base_baud = 5000000) is a IMX
console [ttymxc2] enabled
serial_imx_probe_dt:170
serial_imx_probe_dt:167
serial_imx_probe_dt:56
serial_imx_probe_dt:168
21f4000.serial: ttymxc4 at MMIO 0x21f4000 (irq = 297, base_baud = 5000000) is a IMX
SCSI subsystem initialized
usbcore: registered new interface driver usbfs
usbcore: registered new interface driver hub
usbcore: registered new device driver usb
2000000.aips-bus:usbphy_nop1 supply vcc not found, using dummy regulator
2000000.aips-bus:usbphy_nop2 supply vcc not found, using dummy regulator
imx-i2c 21a0000.i2c: stop-delay=0, inter-byte-delay=0
i2c i2c-0: IMX I2C adapter registered
i2c i2c-0: can't use DMA, using PIO instead.
imx-i2c 21a4000.i2c: stop-delay=0, inter-byte-delay=0
i2c i2c-1: IMX I2C adapter registered
i2c i2c-1: can't use DMA, using PIO instead.
imx-i2c 21a8000.i2c: stop-delay=0, inter-byte-delay=0
i2c i2c-2: IMX I2C adapter registered
i2c i2c-2: can't use DMA, using PIO instead.
i2c i2c-1: Added multiplexed i2c bus 3
i2c i2c-1: Added multiplexed i2c bus 4
i2c-mux-gpio i2cmux@2: 2 port mux on 21a4000.i2c adapter
i2c i2c-2: Added multiplexed i2c bus 5
i2c-mux-gpio i2cmux@3: 1 port mux on 21a8000.i2c adapter
Linux video capture interface: v2.00
pps_core: LinuxPPS API ver. 1 registered
pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
PTP clock support registered
imx-ipuv3 2400000.ipu: IPU DMFC NORMAL mode: 1(0~1), 5B(4,5), 5F(6,7)
imx-ipuv3 2800000.ipu: IPU DMFC NORMAL mode: 1(0~1), 5B(4,5), 5F(6,7)
imx-prg 21cc000.prg: driver probed
imx-prg 21cd000.prg: driver probed
imx-pre 21c8000.pre: driver probed
imx-pre 21c9000.pre: driver probed
imx-pre 21ca000.pre: driver probed
imx-pre 21cb000.pre: driver probed
mxc_mipi_csi2 21dc000.mipi_csi: i.MX MIPI CSI2 driver probed
mxc_mipi_csi2 21dc000.mipi_csi: i.MX MIPI CSI2 dphy version is 0x3130302a
MIPI CSI2 driver module loaded
Advanced Linux Sound Architecture Driver Initialized.
Bluetooth: Core ver 2.20
NET: Registered protocol family 31
Bluetooth: HCI device and connection manager initialized
Bluetooth: HCI socket layer initialized
Bluetooth: L2CAP socket layer initialized
Bluetooth: SCO socket layer initialized
Switched to clocksource mxc_timer1
NET: Registered protocol family 2
TCP established hash table entries: 8192 (order: 3, 32768 bytes)
TCP bind hash table entries: 8192 (order: 4, 65536 bytes)
TCP: Hash tables configured (established 8192 bind 8192)
UDP hash table entries: 512 (order: 2, 16384 bytes)
UDP-Lite hash table entries: 512 (order: 2, 16384 bytes)
NET: Registered protocol family 1
RPC: Registered named UNIX socket transport module.
RPC: Registered udp transport module.
RPC: Registered tcp transport module.
RPC: Registered tcp NFSv4.1 backchannel transport module.
Trying to unpack rootfs image as initramfs...
Freeing initrd memory: 1600K (c3800000 - c3990000)
CPU PMU: Failed to parse /soc/pmu/interrupt-affinity[0]
hw perfevents: enabled with armv7_cortex_a9 PMU driver, 7 counters available
imx rpmsg driver is registered.
Bus freq driver module loaded
console [pstore-1] enabled
pstore: Registered ramoops as persistent store backend
ramoops: attached 0x100000@0x8bf00000, ecc: 0/0
mxc_ramoops device success loaded
futex hash table entries: 1024 (order: 4, 65536 bytes)
audit: initializing netlink subsys (disabled)
audit: type=2000 audit(1.150:1): initialized
VFS: Disk quotas dquot_6.6.0
VFS: Dquot-cache hash table entries: 1024 (order 0, 4096 bytes)
squashfs: version 4.0 (2009/01/31) Phillip Lougher
NFS: Registering the id_resolver key type
Key type id_resolver registered
Key type id_legacy registered
ntfs: driver 2.1.32 [Flags: R/W DEBUG].
fuse init (API version 7.23)
bounce: pool size: 64 pages
io scheduler noop registered
io scheduler deadline registered
io scheduler cfq registered (default)
imx6q-pinctrl 20e0000.iomuxc: pin MX6Q_PAD_GPIO_9 already requested by 21a8000.i2c; cannot claim for 2080000.pwm
imx6q-pinctrl 20e0000.iomuxc: pin-138 (2080000.pwm) status -22
imx6q-pinctrl 20e0000.iomuxc: could not request pin 138 (MX6Q_PAD_GPIO_9) from group pwm1grp  on device 20e0000.iomuxc
imx-pwm 2080000.pwm: Error applying setting, reverse things back
backlight_lcd supply power not found, using dummy regulator
pwm-backlight backlight_lcd: unable to request PWM, trying legacy API
backlight_lvds supply power not found, using dummy regulator
pwm-backlight backlight_lvds: unable to request PWM, trying legacy API
pwm-backlight backlight_lvds: unable to request legacy PWM
pwm-backlight: probe of backlight_lvds failed with error -16
backlight_lvds2 supply power not found, using dummy regulator
pwm-backlight backlight_lvds2: unable to request PWM, trying legacy API
pwm-backlight backlight_lvds2: unable to request legacy PWM
pwm-backlight: probe of backlight_lvds2 failed with error -16
MIPI DSI driver module loaded
add tfp410 i2c driver
imx-sdma 20ec000.sdma: no iram assigned, using external mem
imx-sdma 20ec000.sdma: no event needs to be remapped
imx-sdma 20ec000.sdma: loaded firmware 3.3
imx-sdma 20ec000.sdma: initialized
max7w-uart: version 1.0
driver magdecode registered
imx sema4 driver is registered.
[drm] Initialized drm 1.1.0 20060810
[drm] Initialized vivante 1.0.0 20120216 on minor 0
brd: module loaded
loop: module loaded
zram: Created 1 device(s)
(stk) :sysfs entries created
(hci_tty): inside hci_tty_init
(hci_tty): allocated 245, 0
[max77823_init] start 
ahci-imx 2200000.sata: fsl,transmit-level-mV not specified, using 00000024
ahci-imx 2200000.sata: fsl,transmit-boost-mdB not specified, using 00000480
ahci-imx 2200000.sata: fsl,transmit-atten-16ths not specified, using 00002000
ahci-imx 2200000.sata: fsl,receive-eq-mdB not specified, using 05000000
------------[ cut here ]------------
WARNING: CPU: 1 PID: 1 at drivers/ata/libahci.c:223 ahci_save_initial_config+0x18/0x2cc()
Modules linked in:
CPU: 1 PID: 1 Comm: swapper/0 Not tainted 4.1.15-g9b98ca7 #5
Hardware name: Freescale i.MX6 Quad/DualLite (Device Tree)
[<c010f8f4>] (unwind_backtrace) from [<c010b2c4>] (show_stack+0x10/0x14)
[<c010b2c4>] (show_stack) from [<c0ac7090>] (dump_stack+0x80/0xc0)
[<c0ac7090>] (dump_stack) from [<c01331ac>] (warn_slowpath_common+0x84/0xb4)
[<c01331ac>] (warn_slowpath_common) from [<c0133278>] (warn_slowpath_null+0x1c/0x24)
[<c0133278>] (warn_slowpath_null) from [<c05b49e0>] (ahci_save_initial_config+0x18/0x2cc)
[<c05b49e0>] (ahci_save_initial_config) from [<c05b5b24>] (ahci_platform_init_host+0x70/0x368)
[<c05b5b24>] (ahci_platform_init_host) from [<c05b6aa4>] (imx_ahci_probe+0x1e8/0x45c)
[<c05b6aa4>] (imx_ahci_probe) from [<c055278c>] (platform_drv_probe+0x44/0xa4)
[<c055278c>] (platform_drv_probe) from [<c0550d34>] (driver_probe_device+0x184/0x28c)
[<c0550d34>] (driver_probe_device) from [<c0550f0c>] (__driver_attach+0x8c/0x90)
[<c0550f0c>] (__driver_attach) from [<c054f304>] (bus_for_each_dev+0x60/0x94)
[<c054f304>] (bus_for_each_dev) from [<c05504b8>] (bus_add_driver+0x14c/0x1f4)
[<c05504b8>] (bus_add_driver) from [<c0551760>] (driver_register+0x78/0xf8)
[<c0551760>] (driver_register) from [<c0101690>] (do_one_initcall+0x8c/0x1d4)
[<c0101690>] (do_one_initcall) from [<c1000dbc>] (kernel_init_freeable+0x144/0x1e8)
[<c1000dbc>] (kernel_init_freeable) from [<c0ac0e20>] (kernel_init+0x8/0x118)
[<c0ac0e20>] (kernel_init) from [<c01074e8>] (ret_from_fork+0x14/0x2c)
---[ end trace b7af27aba6cf2ad7 ]---
ahci-imx 2200000.sata: forcing PORTS_IMPL to 0x1
------------[ cut here ]------------
WARNING: CPU: 1 PID: 1 at drivers/ata/libahci.c:223 ahci_reset_controller+0x1c/0x160()
Modules linked in:
CPU: 1 PID: 1 Comm: swapper/0 Tainted: G        W       4.1.15-g9b98ca7 #5
Hardware name: Freescale i.MX6 Quad/DualLite (Device Tree)
[<c010f8f4>] (unwind_backtrace) from [<c010b2c4>] (show_stack+0x10/0x14)
[<c010b2c4>] (show_stack) from [<c0ac7090>] (dump_stack+0x80/0xc0)
[<c0ac7090>] (dump_stack) from [<c01331ac>] (warn_slowpath_common+0x84/0xb4)
[<c01331ac>] (warn_slowpath_common) from [<c0133278>] (warn_slowpath_null+0x1c/0x24)
[<c0133278>] (warn_slowpath_null) from [<c05b4cb0>] (ahci_reset_controller+0x1c/0x160)
[<c05b4cb0>] (ahci_reset_controller) from [<c05b5c64>] (ahci_platform_init_host+0x1b0/0x368)
[<c05b5c64>] (ahci_platform_init_host) from [<c05b6aa4>] (imx_ahci_probe+0x1e8/0x45c)
[<c05b6aa4>] (imx_ahci_probe) from [<c055278c>] (platform_drv_probe+0x44/0xa4)
[<c055278c>] (platform_drv_probe) from [<c0550d34>] (driver_probe_device+0x184/0x28c)
[<c0550d34>] (driver_probe_device) from [<c0550f0c>] (__driver_attach+0x8c/0x90)
[<c0550f0c>] (__driver_attach) from [<c054f304>] (bus_for_each_dev+0x60/0x94)
[<c054f304>] (bus_for_each_dev) from [<c05504b8>] (bus_add_driver+0x14c/0x1f4)
[<c05504b8>] (bus_add_driver) from [<c0551760>] (driver_register+0x78/0xf8)
[<c0551760>] (driver_register) from [<c0101690>] (do_one_initcall+0x8c/0x1d4)
[<c0101690>] (do_one_initcall) from [<c1000dbc>] (kernel_init_freeable+0x144/0x1e8)
[<c1000dbc>] (kernel_init_freeable) from [<c0ac0e20>] (kernel_init+0x8/0x118)
[<c0ac0e20>] (kernel_init) from [<c01074e8>] (ret_from_fork+0x14/0x2c)
---[ end trace b7af27aba6cf2ad8 ]---
------------[ cut here ]------------
WARNING: CPU: 1 PID: 1 at drivers/ata/libahci.c:223 ahci_reset_controller+0xa4/0x160()
Modules linked in:
CPU: 1 PID: 1 Comm: swapper/0 Tainted: G        W       4.1.15-g9b98ca7 #5
Hardware name: Freescale i.MX6 Quad/DualLite (Device Tree)
[<c010f8f4>] (unwind_backtrace) from [<c010b2c4>] (show_stack+0x10/0x14)
[<c010b2c4>] (show_stack) from [<c0ac7090>] (dump_stack+0x80/0xc0)
[<c0ac7090>] (dump_stack) from [<c01331ac>] (warn_slowpath_common+0x84/0xb4)
[<c01331ac>] (warn_slowpath_common) from [<c0133278>] (warn_slowpath_null+0x1c/0x24)
[<c0133278>] (warn_slowpath_null) from [<c05b4d38>] (ahci_reset_controller+0xa4/0x160)
[<c05b4d38>] (ahci_reset_controller) from [<c05b5c64>] (ahci_platform_init_host+0x1b0/0x368)
[<c05b5c64>] (ahci_platform_init_host) from [<c05b6aa4>] (imx_ahci_probe+0x1e8/0x45c)
[<c05b6aa4>] (imx_ahci_probe) from [<c055278c>] (platform_drv_probe+0x44/0xa4)
[<c055278c>] (platform_drv_probe) from [<c0550d34>] (driver_probe_device+0x184/0x28c)
[<c0550d34>] (driver_probe_device) from [<c0550f0c>] (__driver_attach+0x8c/0x90)
[<c0550f0c>] (__driver_attach) from [<c054f304>] (bus_for_each_dev+0x60/0x94)
[<c054f304>] (bus_for_each_dev) from [<c05504b8>] (bus_add_driver+0x14c/0x1f4)
[<c05504b8>] (bus_add_driver) from [<c0551760>] (driver_register+0x78/0xf8)
[<c0551760>] (driver_register) from [<c0101690>] (do_one_initcall+0x8c/0x1d4)
[<c0101690>] (do_one_initcall) from [<c1000dbc>] (kernel_init_freeable+0x144/0x1e8)
[<c1000dbc>] (kernel_init_freeable) from [<c0ac0e20>] (kernel_init+0x8/0x118)
[<c0ac0e20>] (kernel_init) from [<c01074e8>] (ret_from_fork+0x14/0x2c)
---[ end trace b7af27aba6cf2ad9 ]---
ahci-imx 2200000.sata: AHCI 0000.0000 1 slots 1 ports ? Gbps 0x1 impl platform mode
ahci-imx 2200000.sata: flags: 
scsi host0: ahci-imx
ata1: SATA max UDMA/133 mmio [mem 0x02200000-0x02203fff] port 0x100 irq 311
m25p80 spi0.0: unrecognized JEDEC id bytes: ff, ff, ff
spi_imx 2008000.ecspi: probed
tun: Universal TUN/TAP device driver, 1.6
tun: (C) 1999-2004 Max Krasnyansky <maxk@qualcomm.com>
CAN device driver interface
2090000.flexcan supply xceiver not found, using dummy regulator
flexcan 2090000.flexcan: device registered (reg_base=f7b88000, irq=29)
2188000.ethernet supply phy not found, using dummy regulator
pps pps0: new PPS source ptp0
libphy: fec_enet_mii_bus: probed
fec 2188000.ethernet eth0: registered PHC device 0
PPP generic driver version 2.4.2
PPP BSD Compression module registered
PPP Deflate Compression module registered
PPP MPPE Compression module registered
NET: Registered protocol family 24
pegasus: v0.9.3 (2013/04/25), Pegasus/Pegasus II USB Ethernet driver
usbcore: registered new interface driver pegasus
usbcore: registered new interface driver rtl8150
usbcore: registered new interface driver r8152
usbcore: registered new interface driver asix
usbcore: registered new interface driver ax88179_178a
usbcore: registered new interface driver cdc_ether
usbcore: registered new interface driver cdc_eem
usbcore: registered new interface driver smsc95xx
usbcore: registered new interface driver net1080
usbcore: registered new interface driver cdc_subset
usbcore: registered new interface driver zaurus
usbcore: registered new interface driver cdc_ncm
ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
ehci-pci: EHCI PCI platform driver
ehci-mxc: Freescale On-Chip EHCI Host driver
usbcore: registered new interface driver cdc_acm
cdc_acm: USB Abstract Control Model driver for USB modems and ISDN adapters
usbcore: registered new interface driver usb-storage
usbcore: registered new interface driver usbserial
usbcore: registered new interface driver usbserial_generic
usbserial: USB Serial support registered for generic
usbcore: registered new interface driver cp210x
usbserial: USB Serial support registered for cp210x
usbcore: registered new interface driver ftdi_sio
usbserial: USB Serial support registered for FTDI USB Serial Device
usbcore: registered new interface driver keyspan
usbserial: USB Serial support registered for Keyspan - (without firmware)
usbserial: USB Serial support registered for Keyspan 1 port adapter
usbserial: USB Serial support registered for Keyspan 2 port adapter
usbserial: USB Serial support registered for Keyspan 4 port adapter
usbcore: registered new interface driver option
usbserial: USB Serial support registered for GSM modem (1-port)
usbcore: registered new interface driver pl2303
usbserial: USB Serial support registered for pl2303
usbcore: registered new interface driver qcserial
usbserial: USB Serial support registered for Qualcomm USB modem
usbcore: registered new interface driver usb_ehset_test
2184800.usbmisc supply vbus-wakeup not found, using dummy regulator
setup_reset_gpios:-2, flags 0
setup_reset_gpios:204, flags 1
setup_reset_gpios:-2, flags 0
2184200.usb supply vbus not found, using dummy regulator
ci_hdrc ci_hdrc.1: EHCI Host Controller
ci_hdrc ci_hdrc.1: new USB bus registered, assigned bus number 1
ci_hdrc ci_hdrc.1: USB 2.0 started, EHCI 1.00
hub 1-0:1.0: USB hub found
hub 1-0:1.0: 1 port detected
mousedev: PS/2 mouse device common for all mice
usbcore: registered new interface driver xpad
usbcore: registered new interface driver usb_acecad
usbcore: registered new interface driver aiptek
usbcore: registered new interface driver gtco
usbcore: registered new interface driver hanwang
usbcore: registered new interface driver kbtab
atmel_mxt_ts 2-004a: not detected
egalax_ts 2-0004: Failed to read firmware version
egalax_ts: probe of 2-0004 failed with error -11
ft5x06-ts 2-0038: reset fffffffe
ft5x06-ts 2-0038: Could not detect touch screen -19.
ft5x06-ts 3-0038: reset fffffffe
ft5x06-ts 3-0038: Could not detect touch screen -19.
Goodix-TS 2-0014: i2c test failed attempt 1: -11
Goodix-TS 2-0014: i2c test failed attempt 2: -11
Goodix-TS 2-0014: I2C communication failure: -11
Goodix-TS: probe of 2-0014 failed with error -11
Goodix-TS 2-005d: i2c test failed attempt 1: -11
Goodix-TS 2-005d: i2c test failed attempt 2: -11
Goodix-TS 2-005d: I2C communication failure: -11
Goodix-TS: probe of 2-005d failed with error -11
ili210x_i2c 2-0041: No platform data!
ili210x_i2c 2-0041: i2c transfer failed
ili210x_i2c 2-0041: Failed to get firmware version, err: -5
ili210x_i2c: probe of 2-0041 failed with error -5
tsc2004_reset: write_cmd -11
tsc2004 2-0048: Failed to reset TSC -11
tsc2004: probe of 2-0048 failed with error -11
rtc-rv4162 0-0068: rv4162_probe: read error
rtc-rv4162: probe of 0-0068 failed with error -5
check_alarm_past: alarm in the past
snvs_rtc 20cc000.snvs:snvs-rtc-lp: rtc core: registered 20cc000.snvs:snvs-r as rtc0
i2c /dev entries driver
ata1: failed to resume link (SControl 0)
ata1: SATA link down (SStatus 0 SControl 0)
ahci-imx 2200000.sata: no device found, disabling link.
ahci-imx 2200000.sata: pass ahci_imx..hotplug=1 to enable hotplug
ov5642_read_reg:write reg error:reg=300a
camera ov5642 is not found(-1) 18
tc358743_mipi 4-000f: no sensor pwdn pin available
4-000f supply DGPO not found, using dummy regulator
tc358743_read_reg:reg=0 ret=-6
tc358743_probe:cannot find camera
tc358743_probe: failed, error=-19
ov5640_read_reg:write reg error:reg=300a
camera ov5640 is not found
usbcore: registered new interface driver uvcvideo
USB Video Class driver (1.1.1)
fake_poweroff_probe: found watchdog 20bc000.wdog
imx2-wdt 20bc000.wdog: timeout 60 sec (nowayout=0)
device-mapper: uevent: version 1.0.3
device-mapper: ioctl: 4.31.0-ioctl (2015-3-12) initialised: dm-devel@redhat.com
Bluetooth: HCI UART driver ver 2.3
Bluetooth: HCI UART protocol H4 registered
Bluetooth: HCI UART protocol LL registered
usbcore: registered new interface driver btusb
(stc):  chnl_id list empty :4 sdhci: Secure Digital Host Controller Interface driver
sdhci: Copyright(c) Pierre Ossman
sdhci-pltfm: SDHCI platform and OF driver helper
/soc/aips-bus@02100000/usdhc@02190000: voltage-ranges unspecified
sdhci-esdhc-imx 2190000.usdhc: could not get ultra high speed state, work on normal mode

(stk) : st_kim_startsdhci-esdhc-imx 2190000.usdhc: No vmmc regulator found
sdhci-esdhc-imx 2190000.usdhc: No vqmmc regulator found
mmc1: SDHCI controller on 2190000.usdhc [2190000.usdhc] using ADMA
/soc/aips-bus@02100000/usdhc@02194000: voltage-ranges unspecified
sdhci-esdhc-imx 2194000.usdhc: No vqmmc regulator found
(stk) :ldisc_install = 1
mmc2: SDHCI controller on 2194000.usdhc [2194000.usdhc] using ADMA
/soc/aips-bus@02100000/usdhc@02198000: voltage-ranges unspecified
sdhci-esdhc-imx 2198000.usdhc: could not get ultra high speed state, work on normal mode
sdhci-esdhc-imx 2198000.usdhc: Got CD GPIO
sdhci-esdhc-imx 2198000.usdhc: No vqmmc regulator found
mmc0: SDHCI controller on 2198000.usdhc [2198000.usdhc] using ADMA
mxc_vpu 2040000.vpu_fsl: VPU initialized
mxc_vdoa 21e4000.vdoa: i.MX Video Data Order Adapter(VDOA) driver probed
Galcore version 6.2.0.79565
caam 2100000.caam: Entropy delay = 3200
(stk) :ldisc installation timeout
(stk) :ldisc_install = 0caam 2100000.caam: Instantiated RNG4 SH0
caam 2100000.caam: Instantiated RNG4 SH1
caam 2100000.caam: device ID = 0x0a16010000000000 (Era -524)
caam 2100000.caam: job rings = 2, qi = 0
caam algorithms registered in /proc/crypto
caam_jr 2101000.jr0: registering rng-caam
caam_keyblob caam_keyblob: caam keyblob initialized
usbcore: registered new interface driver usbhid
usbhid: USB HID core driver
ashmem: initialized
max77823_fuelgauge_init: 
max77823_charger_init : 
usbcore: registered new interface driver snd-usb-audio
sgtl5000 0-000a: Error reading chip id -6
imx-sgtl5000 sound: ASoC: CODEC DAI sgtl5000 not registered
imx-sgtl5000 sound: snd_soc_register_card failed (-517)
NET: Registered protocol family 26
u32 classifier
    Actions configured
Netfilter messages via NETLINK v0.30.
nf_conntrack version 0.5.0 (16384 buckets, 65536 max)
ctnetlink v0.93: registering with nfnetlink.
xt_time: kernel timezone is -0000
ip_tables: (C) 2000-2006 Netfilter Core Team
arp_tables: (C) 2002 David S. Miller
Initializing XFRM netlink socket
NET: Registered protocol family 10
mip6: Mobile IPv6
ip6_tables: (C) 2000-2006 Netfilter Core Team
sit: IPv6 over IPv4 tunneling driver
NET: Registered protocol family 17
NET: Registered protocol family 15
can: controller area network core (rev 20120528 abi 9)
NET: Registered protocol family 29
can: raw protocol (rev 20120528)
can: broadcast manager protocol (rev 20120528 t)
can: netlink gateway (rev 20130117) max_hops=1
Bluetooth: RFCOMM TTY layer initialized
Bluetooth: RFCOMM socket layer initialized
Bluetooth: RFCOMM ver 1.11
Bluetooth: BNEP (Ethernet Emulation) ver 1.3
Bluetooth: BNEP filters: protocol multicast
Bluetooth: BNEP socket layer initialized
Bluetooth: HIDP (Human Interface Emulation) ver 1.2
Bluetooth: HIDP socket layer initialized
8021q: 802.1Q VLAN Support v1.8
Key type dns_resolver registered
imx-sgtl5000 sound: ASoC: CODEC DAI sgtl5000 not registered
imx-sgtl5000 sound: snd_soc_register_card failed (-517)
input: gpio-keys as /devices/soc0/gpio-keys/input/input0
snvs_rtc 20cc000.snvs:snvs-rtc-lp: setting system clock to 1970-01-01 00:00:02 UTC (2)
imx-sgtl5000 sound: ASoC: CODEC DAI sgtl5000 not registered
imx-sgtl5000 sound: snd_soc_register_card failed (-517)
wlan-en: disabling
usb_otg_vbus: disabling
ALSA device list:
  No soundcards found.
Freeing unused kernel memory: 1024K (c1000000 - c1100000)
init: init first stage started!
audit: type=1403 audit(2.610:2): policy loaded auid=4294967295 ses=4294967295
audit: type=1404 audit(2.620:3): enforcing=1 old_enforcing=0 auid=4294967295 ses=4294967295
init: (Initializing SELinux enforcing took 0.11s.)
init: init second stage started!
init: Running restorecon...
init: waitpid failed: No child processes
init: (Loading properties from /default.prop took 0.00s.)
init: (Parsing /init.environ.rc took 0.00s.)
init: (Parsing /init.usb.rc took 0.00s.)
init: (Parsing init.freescale.usb.rc took 0.00s.)
init: (Parsing init.freescale.i.MX6QP.rc took 0.00s.)
init: (Parsing init.bt-wlan.rc took 0.00s.)
init: (Parsing /init.freescale.rc took 0.02s.)
init: (Parsing /init.usb.configfs.rc took 0.00s.)
init: (Parsing /init.zygote32.rc took 0.00s.)
init: (Parsing /init.rc took 0.04s.)
init: Starting service 'ueventd'...
init: Waiting for /dev/.coldboot_done...
ueventd: ueventd started!
ueventd: Coldboot took 0.26s.
init: Waiting for /dev/.coldboot_done took 0.27s.
init: write_file: Unable to open '/proc/sys/abi/swp': No such file or directory
init: Starting service 'watchdogd'...
init: write_file: Unable to open '/sys/class/vtconsole/vtcon1/bind': No such file or directory
watchdogd: started (interval 10, margin 20)!
fs_mgr: boot device base == mmcblk1
(stk) : timed out waiting for ldisc to be un-installed
(stk) :ldisc_install = 1(stk) :ldisc installation timeout
(stk) :ldisc_install = 0(stk) : timed out waiting for ldisc to be un-installed
(stk) :ldisc_install = 1(stk) :ldisc installation timeout
(stk) :ldisc_install = 0(stk) : timed out waiting for ldisc to be un-installed
(stk) :ldisc_install = 1(stk) :ldisc installation timeout
(stk) :ldisc_install = 0(stk) : timed out waiting for ldisc to be un-installed
(stk) :ldisc_install = 1(stk) :ldisc installation timeout
(stk) :ldisc_install = 0(stk) : timed out waiting for ldisc to be un-installed
(stk) :ldisc_install = 1(stk) :ldisc installation timeout
(stk) :ldisc_install = 0(stk) : timed out waiting for ldisc to be un-installed
Bluetooth: st_register failed -22
```
