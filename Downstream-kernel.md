(b8000 twrp)

## kallsyms

https://gist.github.com/akku1139/cf603c43be7ad8c670cff5e4e45f8568

## drivers

```
~ # ls /sys/bus/platform/drivers
Accdet_Driver            mmp                      mtkfb
AudDrv_driver_device     msensor                  mtkfb_vsync
CAM_CAL_DRV              mssv                     pmic_mt6320
M4U_device               mt-auxadc                pmic_wrap
MTK_SMI                  mt-battery               sim-switch
alarmtimer               mt-cpufreq               slt_cpu0_dhry
als_ps                   mt-freqhopping           slt_cpu0_fdct
android_pmem             mt-gpio                  slt_cpu0_imdct
bq24196-user             mt-i2c                   slt_cpu0_maxpower
camera-isp               mt-i2cd                  slt_cpu0_memcpyL2
camera-pipemgr           mt-pmic                  slt_cpu0_vfp
camera-sysram            mt-pwm                   slt_cpu1_dhry
cirq                     mt-rtc                   slt_cpu1_fdct
ddr_type                 mt-spi                   slt_cpu1_imdct
dramc_high               mt3326-gps               slt_cpu1_maxpower
dsizer                   mt6320-battery           slt_cpu1_memcpyL2
dummy_char               mt6320-fgadc             slt_cpu1_vfp
dummy_eeprom             mt_cache_dump            slt_cpu2_dhry
eint                     mt_usb                   slt_cpu2_fdct
emi_clk_test             mtk-golden-setting       slt_cpu2_imdct
ext_display              mtk-gpufreq              slt_cpu2_maxpower
fiq_debugger             mtk-kpd                  slt_cpu2_memcpyL2
gen_nand                 mtk-msdc                 slt_cpu2_vfp
gsensor                  mtk-ptp                  slt_cpu3_dhry
hall-sensor              mtk-spm-mcdi             slt_cpu3_fdct
hid-keyboard             mtk-therm-mon            slt_cpu3_imdct
hwmsensor                mtk-thermal              slt_cpu3_maxpower
image_sensor             mtk-tpd                  slt_cpu3_memcpyL2
image_sensor_bus2        mtk-uart                 slt_cpu3_vfp
ion-drv                  mtk-wdt                  slt_dhry_loop_count
kd_camera_flashlight     mtk_almk                 slt_fdct_loop_count
led-sensor               mtk_disp                 slt_imdct_loop_count
leds-mt65xx              mtk_gdma                 slt_maxpower_loop_count
lens_actuator            mtk_gfmt                 slt_memcpyL2_loop_count
mem_bw_ctrl              mtk_jpeg                 slt_vfp_loop_count
misc-sd                  mtk_vibrator             swsusp-helper
~ #
```

```
~ # ls -l /sys/bus/platform/drivers/mt-*
/sys/bus/platform/drivers/mt-auxadc:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-auxadc -> ../../../../devices/platform/mt-auxadc
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-battery:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-battery -> ../../../../devices/platform/mt-battery
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-cpufreq:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-cpufreq -> ../../../../devices/platform/mt-cpufreq
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-freqhopping:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-freqhopping -> ../../../../devices/platform/mt-freqhopping
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-gpio:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-gpio -> ../../../../devices/platform/mt-gpio
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-i2c:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.0 -> ../../../../devices/platform/mt-i2c.0
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.1 -> ../../../../devices/platform/mt-i2c.1
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.2 -> ../../../../devices/platform/mt-i2c.2
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.3 -> ../../../../devices/platform/mt-i2c.3
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.4 -> ../../../../devices/platform/mt-i2c.4
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.5 -> ../../../../devices/platform/mt-i2c.5
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2c.6 -> ../../../../devices/platform/mt-i2c.6
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-i2cd:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-i2cd.0 -> ../../../../devices/platform/mt-i2cd.0
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-pmic:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-pmic -> ../../../../devices/platform/mt-pmic
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-pwm:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-pwm.0 -> ../../../../devices/platform/mt-pwm.0
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-rtc:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-rtc -> ../../../../devices/platform/mt-rtc
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind

/sys/bus/platform/drivers/mt-spi:
--w-------    1 root     root          4096 Jun 17 16:49 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:49 mt-spi.0 -> ../../../../devices/platform/mt-spi.0
--w-------    1 root     root          4096 Jun 17 16:49 uevent
--w-------    1 root     root          4096 Jun 17 16:49 unbind
~ #
```

## Binary Ninja

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/issues/1#issuecomment-3263712835