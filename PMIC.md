```
~ # busybox find /sys/devices/platform/mt-pmic/ -iname '*volt*' -print -exec cat '{}' \; -exec echo \;
/sys/devices/platform/mt-pmic/LDO_VRF28_2_VOLTAGE
1800

/sys/devices/platform/mt-pmic/LDO_VGP5_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VPA_VOLTAGE
500

/sys/devices/platform/mt-pmic/LDO_VRTC_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VSIM2_VOLTAGE
1200

/sys/devices/platform/mt-pmic/LDO_VAST_VOLTAGE
1200

/sys/devices/platform/mt-pmic/LDO_VA_VOLTAGE
1800

/sys/devices/platform/mt-pmic/LDO_VTCXO_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VGP2_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VSRAM_VOLTAGE
1262

/sys/devices/platform/mt-pmic/BUCK_VM_VOLTAGE
1212

/sys/devices/platform/mt-pmic/LDO_VEMC_3V3_VOLTAGE
3300

/sys/devices/platform/mt-pmic/LDO_VRF28_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VRF18_VOLTAGE
1825

/sys/devices/platform/mt-pmic/BUCK_VRF18_2_VOLTAGE
1825

/sys/devices/platform/mt-pmic/LDO_VUSB_VOLTAGE
3300

/sys/devices/platform/mt-pmic/LDO_VGP4_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VSIM1_VOLTAGE
1200

/sys/devices/platform/mt-pmic/LDO_VIO28_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VCAMA_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VIO18_VOLTAGE
1800

/sys/devices/platform/mt-pmic/LDO_VGP6_VOLTAGE
1800

/sys/devices/platform/mt-pmic/LDO_VIBR_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VA28_VOLTAGE
2800

/sys/devices/platform/mt-pmic/LDO_VEMC_1V8_VOLTAGE
1800

/sys/devices/platform/mt-pmic/LDO_VGP1_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VCORE_VOLTAGE
1050

/sys/devices/platform/mt-pmic/LDO_VMCH1_VOLTAGE
3300

/sys/devices/platform/mt-pmic/LDO_VTCXO_2_VOLTAGE
2800

/sys/devices/platform/mt-pmic/BUCK_VPROC_VOLTAGE
1200

/sys/devices/platform/mt-pmic/LDO_VMC1_VOLTAGE
3300

/sys/devices/platform/mt-pmic/LDO_VGP3_VOLTAGE
2800

~ #
```