```
~ # busybox find /sys/devices/system/cpu -type f -name 'time_in_state' -print -exec cat '{}' \; | busybox cut -d ' ' -f 1
/sys/devices/system/cpu/cpu0/cpufreq/stats/time_in_state
1209000
988000
754000
497250
```