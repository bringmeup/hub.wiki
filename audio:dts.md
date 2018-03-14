### MAX98090 audio CODEC

This device supports I2C only.

**Signals:**

[[https://github.com/bringmeup/hub/blob/master/wiki/images/max98091_signals.png|alt=max98091_signals]]
  
**Required properties:**

- compatible : "maxim,max98090" or "maxim,max98091".

- reg : The I2C address of the device.

- interrupts : The CODEC's interrupt output.

**Optional properties:**

- clocks: The phandle of the master clock to the CODEC

- clock-names: Should be "mclk"

- maxim,dmic-freq: Frequency at which to clock DMIC

**Pins on the device (for linking into audio routes):**

  * MIC1
  * MIC2
  * DMICL
  * DMICR
  * IN1
  * IN2
  * IN3
  * IN4
  * IN5
  * IN6
  * IN12
  * IN34
  * IN56
  * HPL
  * HPR
  * SPKL
  * SPKR
  * RCVL
  * RCVR
  * MICBIAS

**Example:**
```
audio-codec@10 {
        compatible = "maxim,max98090";
        reg = <0x10>;
        interrupt-parent = <&gpio>;
        interrupts = <TEGRA_GPIO(H, 4) GPIO_ACTIVE_HIGH>;
};
```

From _arch/arm/boot/dts/exynos5800-peach-pi.dts:588_:
```
max98091: codec@10 {
        compatible = "maxim,max98091";
        reg = <0x10>;
        interrupts = <2 0>;
        interrupt-parent = <&gpx0>;
        pinctrl-names = "default";
        pinctrl-0 = <&max98091_irq>;
        clocks = <&pmu_system_controller 0>;
        clock-names = "mclk";
};
```
