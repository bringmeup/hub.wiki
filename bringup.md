# boot

According to Reference Manual, bootmode can be selected using BOOT_MODE pins:

BOOT_MODE[1:0] | Boot Type
--- | ---
00|Boot From Fuses
01|Serial Downloader
10|Internal Boot
11|Reserved

Current board config:
[[https://github.com/bringmeup/hub/blob/master/wiki/images/bootmode.png|alt=octocat]]

This means we run in "boot from fuses" mode.