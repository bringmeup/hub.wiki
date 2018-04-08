# CPU
i.MX 6 series 32-bit MPU, Quad ARM Cortex-A9 core, 1GHz, FCBGA 624
- part name: MCIMX6QP5EYM1AA
- manufacturer: FREESCALE
- datasheets:
    - https://www.nxp.com/docs/en/data-sheet/IMX6DQPCEC.pdf
    - https://www.nxp.com/docs/en/reference-manual/iMX6DQPRM.pdf
    - https://www.nxp.com/part/MCIMX6QP5EYM1AA
# display
LVDS 16:9 FHD, 1920(H) x1080(V) screen and 16.7M colors (RGB 8-bits data driver) with LED backlight 
- part name: G156HTN02.0
- manufacturer: AUO
- datasheets: http://www.display-solution.com/pdf/tft-displays/AUO/AUO_G156HTN02.0_20160418.pdf

# proximity/light sensor
- part name vcnl4200
- manufacturer: vishay
- datasheet: https://www.vishay.com/docs/84430/vcnl4200.pdf

# camera
- part name: JAL-OV5640 V2.0
- datasheets: http://www.kailaptech.com/en/pdf/JAL-OV5640%20V3.0%20OmniVision%20OV5640%20Parallel%20Interface%20Auto%20Focus%205MP%20Camera%20Module.pdf

# eth
Gigabit Ethernet Transceiver with RGMII Support
- part name: KSZ9031RNXCA
- manufacturer: microchip
- datasheets: http://ww1.microchip.com/downloads/en/DeviceDoc/00002117F.pdf

# DDR3
4 chipsets of 256M x 16, 1333MHz - this is different than nitrogen6x which uses 4 chipsets of 128m x 16
- part name: is43tr16256al-15hbl
- manufacturer: ISSI
- schematic: U9, U10, U11, U12
- datasheets: http://www.issi.com/WW/pdf/43-46TR16256A-85120AL.pdf
- simillar datasheet used in 4x 256M x 16 config of nitrogen: http://www.datasheet-pdf.com/PDF/D2516EC4BXGGB-Datasheet-Kingston-855386

# WiFi
- part name: cbm283iq2b
- manufacturer: flairmicro
- interfaces: UART5, SDIO4
- datasheet: https://www.maritex.com.pl/product/attachment/111325/4f3c6fa59303c681b7407640c84ad273

# Audio codec
Stereo Audio Codec
- part name: MAX98091ETM+T
- manufacturer: MAXIM
- schematic: U2
- datasheets: https://datasheets.maximintegrated.com/en/ds/MAX98091.pdf
- supported in kernel: https://patchwork.kernel.org/patch/4401321/

# SD3
uSD slot, 4 bit SDIO, 104MB/s max, BOOTABLE, no CARD_DETECT, no WRITE_PROTECT
- schematic: J5

# SD1
uSD slot, 4 bit SDIO, 104MB/s max, has CARD_DETECT, has WRITE_PROTECT
- schematic: J5

