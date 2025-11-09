```
~ # find /sys/devices/platform/mt*i2c.* -mindepth 2 -name 'driver' -print -exec realpath '{}' \; -exec echo \;
/sys/devices/platform/mt-i2c.0/i2c-0/0-0038/driver
/sys/bus/i2c/drivers/mtk-tpd

/sys/devices/platform/mt-i2c.1/i2c-1/1-0018/driver
/sys/bus/i2c/drivers/FM50AF

/sys/devices/platform/mt-i2c.1/i2c-1/1-0036/driver
/sys/bus/i2c/drivers/CAM_CAL_DRV

/sys/devices/platform/mt-i2c.1/i2c-1/1-0050/driver
/sys/bus/i2c/drivers/dummy_eeprom

/sys/devices/platform/mt-i2c.1/i2c-1/1-007f/driver
/sys/bus/i2c/drivers/kd_camera_hw

/sys/devices/platform/mt-i2c.2/i2c-2/2-007f/driver
/sys/bus/i2c/drivers/kd_camera_hw_bus2

/sys/devices/platform/mt-i2c.3/i2c-3/3-0011/driver
/sys/bus/i2c/drivers/BMA255

/sys/devices/platform/mt-i2c.3/i2c-3/3-0013/driver
/sys/bus/i2c/drivers/bmm050

/sys/devices/platform/mt-i2c.3/i2c-3/3-001c/driver
/sys/bus/i2c/drivers/AL3320B

/sys/devices/platform/mt-i2c.4/i2c-4/4-0055/driver
/sys/bus/i2c/drivers/bq27541

/sys/devices/platform/mt-i2c.6/i2c-6/6-006b/driver
/sys/bus/i2c/drivers/bq24196

~ #
```