## TVDPLL_CON1

```
    OUTREG32(TVDPLL_CON1, 0x800b6c4e); //148.5MHz
```

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/2786f5ec4b1ce613ce68de2886e68820154f0e4e/mediatek/platform/mt6589/kernel/drivers/hdmitx/hdmitx_test.c#L594C1-L594C50

## hyd_sel

```
clk_cfg_4 = (clk_cfg_4 & 0xFFFFFFF8) | (0x5);
```
https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/2786f5ec4b1ce613ce68de2886e68820154f0e4e/mediatek/platform/mt6589/kernel/core/mt_gpufreq.c#L624C13-L624C58

## unknown mux

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/2786f5ec4b1ce613ce68de2886e68820154f0e4e/mediatek/platform/mt6589/kernel/core/mt_pm_init.c#L72-L120