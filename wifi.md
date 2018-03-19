# current status
- wifi works fine after using proper firmware

## reference
- https://community.nxp.com/docs/DOC-93603
- https://www.maritex.com.pl/product/attachment/111325/4f3c6fa59303c681b7407640c84ad273
- http://processors.wiki.ti.com/index.php/WL18xx_Platform_Integration_Guide
- http://processors.wiki.ti.com/index.php/WL128x
- http://processors.wiki.ti.com/index.php/WL18xx_First_Time_Getting_Started_Guide_%28IMX6%29#Integration_with_Freescale_android_Lollipop_.28L5.0.0_1.0.0-ga.29_Release
- http://processors.wiki.ti.com/index.php/WiLink_Troubleshooting

CBM283IQ2B basic features:
- wlan 2.4G
- wlan 5G
- wlan 2.4G MIMO
- BT, BLE
- no shared antenna
- WL/BT dual antenna

Above makes it similar to WL1837, according to this: http://processors.wiki.ti.com/index.php/WL18xx_Overview

On my board I have CBM287IQ2B, which according to Maritex is compatible with TI WL1831.

## todo
- fix MAC (currently ETH and WIFI use the same MAC)