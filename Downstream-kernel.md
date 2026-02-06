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
~ # ls -l /sys/bus/platform/drivers/*
/sys/bus/platform/drivers/Accdet_Driver:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 Accdet_Driver -> ../../../../devices/platform/Accdet_Driver
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 accdet_call_state
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 accdet_insert_delay
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 accdet_pin_recognition
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 dump_register
-rw-r--r--    1 root     root          4096 Jun 17 16:51 set_headset_mode
-rw-r--r--    1 root     root          4096 Jun 17 16:51 start_debug
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/AudDrv_driver_device:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 AudDrv_driver_device.0 -> ../../../../devices/platform/AudDrv_driver_device.0
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/CAM_CAL_DRV:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 CAM_CAL_DRV.0 -> ../../../../devices/platform/CAM_CAL_DRV.0
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/M4U_device:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 M4U_device.0 -> ../../../../devices/platform/M4U_device.0
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/MTK_SMI:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 MTK_SMI.0 -> ../../../../devices/platform/MTK_SMI.0
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/alarmtimer:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 alarmtimer -> ../../../../devices/platform/alarmtimer
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/als_ps:
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 als_ps -> ../../../../devices/platform/als_ps
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/android_pmem:
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/bq24196-user:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 bq24196-user -> ../../../../devices/platform/bq24196-user
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/camera-isp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 camera-isp.0 -> ../../../../devices/platform/camera-isp.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/camera-pipemgr:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 camera-pipemgr -> ../../../../devices/platform/camera-pipemgr
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/camera-sysram:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 camera-sysram.0 -> ../../../../devices/platform/camera-sysram.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/cirq:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 cirq_dvt
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/ddr_type:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 ddr_type
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/dramc_high:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 dramc_high
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/dsizer:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 dsizer
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/dummy_char:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 dummy_char.0 -> ../../../../devices/platform/dummy_char.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/dummy_eeprom:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 dummy_eeprom.0 -> ../../../../devices/platform/dummy_eeprom.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/eint:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 current_eint
-rw-r--r--    1 root     root          4096 Jun 17 16:51 current_eint_deb
-rw-r--r--    1 root     root          4096 Jun 17 16:51 current_eint_deb_en
-rw-r--r--    1 root     root          4096 Jun 17 16:51 current_eint_pol
-rw-r--r--    1 root     root          4096 Jun 17 16:51 current_eint_reg_isr
-rw-r--r--    1 root     root          4096 Jun 17 16:51 current_eint_sens
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 current_eint_soft_set
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/emi_clk_test:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 emi_clk_3d_test
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 emi_clk_mtcmos_test
-rw-rw-r--    1 root     root          4096 Jun 17 16:51 emi_clk_test
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/ext_display:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 ext_display.0 -> ../../../../devices/platform/ext_display.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/fiq_debugger:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 fiq_debugger -> ../../../../devices/platform/fiq_debugger
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/gen_nand:
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/gsensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cali
-rw-r--r--    1 root     root          4096 Jun 17 16:51 chipinfo
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsbandwidth
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsdata
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsopmode
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsrange
-rw-r--r--    1 root     root          4096 Jun 17 16:51 firlen
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 gsensor -> ../../../../devices/platform/gsensor
-r--r--r--    1 root     root          4096 Jun 17 16:51 powerstatus
-rw-r--r--    1 root     root          4096 Jun 17 16:51 sensordata
-r--r--r--    1 root     root          4096 Jun 17 16:51 status
-rw-r--r--    1 root     root          4096 Jun 17 16:51 trace
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/hall-sensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 hall-sensor -> ../../../../devices/platform/hall-sensor
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/hid-keyboard:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 hid-keyboard -> ../../../../devices/platform/hid-keyboard
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/hwmsensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 hwmsensor -> ../../../../devices/platform/hwmsensor
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/image_sensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 image_sensor -> ../../../../devices/platform/image_sensor
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/image_sensor_bus2:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 image_sensor_bus2 -> ../../../../devices/platform/image_sensor_bus2
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/ion-drv:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 ion-drv.0 -> ../../../../devices/platform/ion-drv.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/kd_camera_flashlight:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 kd_camera_flashlight.0 -> ../../../../devices/platform/kd_camera_flashlight.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/led-sensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 led-sensor -> ../../../../devices/platform/led-sensor
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/leds-mt65xx:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 leds-mt65xx -> ../../../../devices/platform/leds-mt65xx
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/lens_actuator:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 lens_actuator -> ../../../../devices/platform/lens_actuator
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mem_bw_ctrl:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 concurrency_scenario
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/misc-sd:
--w-------    1 root     root          4096 Jun 17 16:51 bind
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mmp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mmp.0 -> ../../../../devices/platform/mmp.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/msensor:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-r--r--r--    1 root     root          4096 Jun 17 16:51 chipinfo
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsdata
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsopmode
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsreptxy
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cpsreptz
-r--r--r--    1 root     root          4096 Jun 17 16:51 daemon
-rw-r--r--    1 root     root          4096 Jun 17 16:51 layout
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 msensor -> ../../../../devices/platform/msensor
-r--r--r--    1 root     root          4096 Jun 17 16:51 posturedata
-r--r--r--    1 root     root          4096 Jun 17 16:51 sensordata
-r--r--r--    1 root     root          4096 Jun 17 16:51 status
-rw-r--r--    1 root     root          4096 Jun 17 16:51 test
-rw-r--r--    1 root     root          4096 Jun 17 16:51 trace
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mssv:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 chip_id
-rw-r--r--    1 root     root          4096 Jun 17 16:51 ptp_od
-rw-r--r--    1 root     root          4096 Jun 17 16:51 track_vsram
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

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

/sys/bus/platform/drivers/mt3326-gps:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mt3326-gps -> ../../../../devices/platform/mt3326-gps
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mt6320-battery:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mt6320-battery -> ../../../../devices/platform/mt6320-battery
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mt6320-fgadc:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mt6320-fgadc -> ../../../../devices/platform/mt6320-fgadc
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mt_cache_dump:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 cache_dump
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mt_usb:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mt_usb -> ../../../../devices/platform/mt_usb
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-golden-setting:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-golden-setting -> ../../../../devices/platform/mtk-golden-setting
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-gpufreq:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-gpufreq -> ../../../../devices/platform/mtk-gpufreq
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-kpd:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 kpd_call_state
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-kpd -> ../../../../devices/platform/mtk-kpd
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-msdc:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-msdc.0 -> ../../../../devices/platform/mtk-msdc.0
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-msdc.1 -> ../../../../devices/platform/mtk-msdc.1
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-msdc.3 -> ../../../../devices/platform/mtk-msdc.3
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-ptp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-ptp -> ../../../../devices/platform/mtk-ptp
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-spm-mcdi:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-spm-mcdi -> ../../../../devices/platform/mtk-spm-mcdi
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-therm-mon:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-therm-mon -> ../../../../devices/platform/mtk-therm-mon
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-thermal:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-thermal -> ../../../../devices/platform/mtk-thermal
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-tpd:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-tpd -> ../../../../devices/platform/mtk-tpd
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-uart:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-uart.0 -> ../../../../devices/platform/mtk-uart.0
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-uart.1 -> ../../../../devices/platform/mtk-uart.1
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-uart.2 -> ../../../../devices/platform/mtk-uart.2
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-uart.3 -> ../../../../devices/platform/mtk-uart.3
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk-wdt:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk-wdt.0 -> ../../../../devices/platform/mtk-wdt.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_almk:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_almk.0 -> ../../../../devices/platform/mtk_almk.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_disp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_disp.0 -> ../../../../devices/platform/mtk_disp.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_gdma:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_gdma.0 -> ../../../../devices/platform/mtk_gdma.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_gfmt:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_gfmt.0 -> ../../../../devices/platform/mtk_gfmt.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_jpeg:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_jpeg.0 -> ../../../../devices/platform/mtk_jpeg.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtk_vibrator:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtk_vibrator -> ../../../../devices/platform/mtk_vibrator
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtkfb:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtkfb.0 -> ../../../../devices/platform/mtkfb.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/mtkfb_vsync:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 mtkfb_vsync.0 -> ../../../../devices/platform/mtkfb_vsync.0
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/pmic_mt6320:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 pmic_mt6320 -> ../../../../devices/platform/pmic_mt6320
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/pmic_wrap:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 pmic_wrap -> ../../../../devices/platform/pmic_wrap
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/sim-switch:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 sim-switch -> ../../../../devices/platform/sim-switch
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_dhry:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_dhry
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_fdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_fdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_imdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_imdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_maxpower:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_maxpower
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_memcpyL2:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_memcpyL2
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu0_vfp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu0_vfp
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_dhry:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_dhry
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_fdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_fdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_imdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_imdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_maxpower:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_maxpower
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_memcpyL2:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_memcpyL2
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu1_vfp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu1_vfp
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_dhry:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_dhry
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_fdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_fdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_imdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_imdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_maxpower:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_maxpower
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_memcpyL2:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_memcpyL2
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu2_vfp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu2_vfp
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_dhry:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_dhry
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_fdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_fdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_imdct:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_imdct
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_maxpower:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_maxpower
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_memcpyL2:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_memcpyL2
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_cpu3_vfp:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_cpu3_vfp
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_dhry_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_dhry_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_fdct_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_fdct_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_imdct_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_imdct_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_maxpower_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_maxpower_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_memcpyL2_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_memcpyL2_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/slt_vfp_loop_count:
--w-------    1 root     root          4096 Jun 17 16:51 bind
-rw-r--r--    1 root     root          4096 Jun 17 16:51 slt_vfp_loop_count
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind

/sys/bus/platform/drivers/swsusp-helper:
--w-------    1 root     root          4096 Jun 17 16:51 bind
lrwxrwxrwx    1 root     root             0 Jun 17 16:51 swsusp-helper -> ../../../../devices/platform/swsusp-helper
--w-------    1 root     root          4096 Jun 17 16:51 uevent
--w-------    1 root     root          4096 Jun 17 16:51 unbind
~ # 
```

## Binary Ninja

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/issues/1#issuecomment-3263712835