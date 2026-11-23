{{Work-in-progress_page}}
{{Icon box
| border-color = #ff0000
| border-width = 3px
| box-icons = 🤖
| box-text = MT6589 and YOGA Tablet 10 basic bringup was done by hand, but bug fixes and some features were AI assisted or vibe coded. This device's package will absolutely never be merged into Nura, nor do I want it added. Check the '''[https://docs.nura.eco/policies-and-processes/development/ai-policy.html AI policy]'''. (This wiki page doesn't contain any AI-generated content)
}}

{{Infobox device
| manufacturer       = Lenovo
| name               = YOGA Tablet 8/10
| codename           = lenovo-blade
| model              = B6000-F: 60043; Z0AF<br>B6000-H: 60044; Z0AG<br>B6000-HV: 60045; Z0AH<br>B8000-F: 60046; Z0AL<br>B8000-H: 60047; Z0AJ
<!-- | image              = File:CHANGE_ME_TO_DEVICE_CODENAME.jpg -->
<!-- | imagecaption       = CHANGE_ME -->
| releaseyear        = 2013
| category           = testing
| originalsoftware   = Android
| originalversion    = 4.2 / 4.4
| pmoskernel         = 7.1 (fork)
| chipset            = MediaTek MT8125/MediaTek MT8389
| cpu                = 4x 1.2 GHz Cortex-A7
| gpu                = PowerVR SGX544 @ 256 MHz (MT8389: 286 MHz?)
| display            = 1280 x 800 IPS
| storage            = 16 GB + microSD
| memory             = 1 GB
| architecture       = armv7
| type               = tablet
<!-- | whet_dhry          = 0.0 <!-- see Unixbench page -->

<!-- Features -->
<!-- 
For each of the following questions about device functionality, please respond as follows:
- Y for Yes (if the feature works as expected).
- P for Partial (if the feature works partially).
- N for No (if the feature does not work).
- - for N/A (if the feature is not applicable or unavailable for the device).
-   Leave blank if the feature has not been tested.
-->
| status_usbnet      = Y<!-- USB networking works? -->
| status_flashing    = <!-- Flashing with "pmbootstrap flasher" works? -->
| status_touch       = P<!-- Touchscreen is working? -->
| status_screen      = P <!-- The display is working? -->
| status_3d          = N<!-- Hardware accelerated 3D graphics (e.g. with freedreno)? -->
| status_fde         = <!-- When installing with full disk encryption, can you type in the password with the on screen keyboard? -->
| status_emmc        = P<!-- Internal storage can be accessed? -->
| status_wifi        = P<!-- Wireless network works? -->
| status_battery     = Y<!-- Charging the battery and getting the battery percentage is possible? -->
| status_audio       = P<!-- Using the device's speakers/headphone jack works? -->
| status_bluetooth   = N<!-- It's possible to pair and use other devices via the bluetooth protocol? -->
| status_camera      = N<!-- Taking photos and videos works? -->
| status_gps         = N<!-- The Global Positioning System sensor works? -->
| status_mobiledata  = N<!-- Connecting to the Internet via cellular network works? -->
| status_sms         = N<!-- Sending and receiving short messages works as intended? -->
| status_calls       = N<!-- Talking to other people over the cellular network works? -->
| status_otg         = <!-- USB-OTG adapters work, e.g. to connect a USB flash drive to the device? -->

<!-- Sensors -->
| status_accel       = Y<!-- The sensor that measures proper acceleration works? -->
| status_magnet      = Y<!-- Magnetometer works? -->
| status_light       = Y<!-- Ambient light sensor works? -->
| status_powersensor = ?<!-- Power sensor works? -->

<!-- Misc -->
| status_cameraflash = N<!-- Camera flash/torch works? -->
| status_sdcard      = P <!-- SD/UFS card works? -->
| status_haptics     = N<!-- Haptic feedback (vibration) works? -->
<!-- | status_fossbootloader = P <!-- Device has a free and open source bootloader? -->
| status_fossbootloader = N <!-- Device has a free and open source bootloader? -->

<!--
| status_uboot             = P
| status_uboot_primary     = N
| status_uboot_secondary   = P
| status_uboot_mainline    = N
| status_uboot_internalstorage = N
| status_uboot_sd          = N
| status_uboot_usbhost     = N
| status_uboot_usbperipheral = N
| status_uboot_screen      = P
| status_uboot_keyboard    = N
| status_uboot_buttons     = N
-->

| booting = yes
| packaged = no
| status  = Kernel porting...
}}

'''This page is currently unorganized, but please do not edit it for now.'''
[[User:akku]] will take care of it.

== SoC ==

MT8125/MT8389 is almost the same as the MT6589. The Wi-Fi version is equipped with the MT8125, while the 3G version is equipped with the MT8389.
The kernel source code for MT8125/MT8389 is the same as that of MT6589.

== Codename ==

use <code>blade</code>

B8000-F : <code>blade10_row_wifi</code><br>
B6000-H : <code>blade8_row_3gdata</code><br>
<br>
non-blade codename examples<br>
A3000-H : <code>a3000_row_call</code><br>
B8080-H : <code>MSM8226</code><br>
YT-K606F (Yoga Tab 13): <code>bladex_row_wifi</code>

== Variants ==

YOGA Tablet 8 (8-inch display)<br>
B6000-F  : Wi-Fi<br>
B6000-H  : Wi-Fi + 3G (Data only)<br>
B6000-HV : Wi-Fi + 3G (Voice)<br>

YOGA Tablet 10 (10-inch display)<br>
B8000-F  : Wi-Fi<br>
B8000-H  : Wi-Fi + 3G (Data only)<br>

== Contributors ==
* [[User:Akku]]

== Users owning this device ==
{{Device owners}}
<!-- autogenerated, use {{Owns device|devicepage|notes}} on your profile page -->
<!-- use _ instead of spaces in device page name, e.g. {{Owns device|HTC_Desire_(htc-bravo)|custom notes}}-->
<!-- you may need to purge page cache to see changes (more->purge cache)-->
<!-- you can use {{My devices}} on your profile page to show table with all your devices -->

== How to enter flash mode ==

{{button|Power}} + {{button|Volume Down}} + {{button|Volume Up}} -> Select <code>Fastboot</code>

== Installation ==
=== Using pmbootstrap ===

Work in progress.

# download [https://github.com/akku1139/pmaports/releases/tag/build-lenovo-blade-buffyboard-2026-07-15-06-12-52 latest release]
# [https://github.com/TeamYogaBlade2/linux/wiki/Building build latest kernel]
# unpack <code>boot.img</code>
# replace kernel with latest kernel
# replace busybox with busybox-static and remove bin (symlink), mv usr/bin bin (hack)
# replace around <code>/bin/busybox --install -s</code> in <code>/init</code> with:
<pre>
export PATH=/usr/bin:/bin:/usr/sbin:/sbin
/bin/busybox --install -s
chmod +x /lib/ld-musl-armhf.so.1 /bin/* /sbin/* /usr/bin/* /usr/sbin/*
rm usr/bin
mv bin usr/bin
/usr/bin/busybox ln -s usr/bin bin
/bin/busybox --install -s
/bin/busybox-extras --install -s
</pre>
(CarlivImageKitchen seems to strip the execution permissions from /lib!?)
<ol start="7">
<li>repack_mtk</li>
<li><code>fastboot flash boot boot.img</code></li>
<li>show login prompt</li>
</ol>

boot.img packed by pmbootstrap seems to be broken...

== Kernel ==

The official source code ([https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc JellyBean], [https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-kitkat_osc KitKat], [https://github.com/TeamYogaBlade2/lenovo_b6000-b8000_open_source_code_raw Raw archive]
) is fake/broken, and didn't boot after building, (GPL violation XD),
so [https://github.com/TeamYogaBlade2/linux mainline] and [https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new near downstream forked from aquaris-5] are the targets.
You can find out about porting status [https://github.com/TeamYogaBlade2/linux/wiki here].

== Barebox ==

U-Boot has been dropped from our development because Clang build was completely broken.
We have Barebox insted with USB, eMMC, Keypad, Timer, MT6320 regulator, MT6320 RTC and some basic features support.
The Barebox port was developed by too much vibe coding, so I won't include a link here.

== Components ==

see [https://www.scribd.com/document/885127690/MediaTek-s-Mobile-Processor-Lines-2019-01-18 MediaTek's Mobile Processor Lines 2019-01-18] and [https://github.com/TeamYogaBlade2/linux/wiki TeamYogaBlade2 Linux wiki]

== Device Data ==

=== Memory Map ===

(KitKat, b8000 Wi-Fi)

<pre>
# cat /proc/iomem
11006000-110060ff : mtk-uart.0
11007000-110070ff : mtk-uart.1
11008000-110080ff : mtk-uart.2
11009000-110090ff : mtk-uart.3
1100d000-1100d070 : mt-i2c.0
  1100d000-1100d070 : mt-i2c
1100e000-1100e070 : mt-i2c.1
  1100e000-1100e070 : mt-i2c
1100f000-1100f070 : mt-i2c.2
  1100f000-1100f070 : mt-i2c
11010000-11010070 : mt-i2c.3
  11010000-11010070 : mt-i2c
11011000-11011070 : mt-i2c.4
  11011000-11011070 : mt-i2c
11012000-11012070 : mt-i2c.5
  11012000-11012070 : mt-i2c
11013000-11013070 : mt-i2c.6
  11013000-11013070 : mt-i2c
11016000-11016028 : mt-spi.0
  11016000-11016028 : mt-spi
11230000-11230108 : mtk-msdc.0
  11230000-11230108 : mtk-msdc
11240000-11240108 : mtk-msdc.1
  11240000-11240108 : mtk-msdc
11260000-11260108 : mtk-msdc.3
  11260000-11260108 : mtk-msdc
15000000-1500e000 : camera-isp.0
  15000000-1500e000 : camera-isp
80000000-bf5fffff : System RAM
  80008000-8090bfff : Kernel code
  80942000-80c2b52f : Kernel data
bf600000-bfffffff : mtkfb.0
</pre>

(b6000 3g <ref>https://github.com/akku1139/akku1139/issues/1#issuecomment-3217967839</ref>)

<pre>
root@B6000:/ # cat /proc/iomem
11006000-110060ff : mtk-uart.0
11007000-110070ff : mtk-uart.1
11008000-110080ff : mtk-uart.2
11009000-110090ff : mtk-uart.3
1100d000-1100d070 : mt-i2c.0
1100d000-1100d070 : mt-i2c
1100e000-1100e070 : mt-i2c.1
1100e000-1100e070 : mt-i2c
1100f000-1100f070 : mt-i2c.2
1100f000-1100f070 : mt-i2c
11010000-11010070 : mt-i2c.3
11010000-11010070 : mt-i2c
11011000-11011070 : mt-i2c.4
11011000-11011070 : mt-i2c
11012000-11012070 : mt-i2c.5
11012000-11012070 : mt-i2c
11013000-11013070 : mt-i2c.6
11013000-11013070 : mt-i2c
11016000-11016028 : mt-spi.0
11016000-11016028 : mt-spi
11230000-11230108 : mtk-msdc.0
11230000-11230108 : mtk-msdc
11240000-11240108 : mtk-msdc.1
11240000-11240108 : mtk-msdc
11260000-11260108 : mtk-msdc.3
11260000-11260108 : mtk-msdc
15000000-1500e000 : camera-isp.0
15000000-1500e000 : camera-isp
80000000-bbffffff : System RAM
80008000-80930fff : Kernel code
8096a000-80c5b12f : Kernel data
bd800000-bf5fffff : System RAM
bf600000-bfffffff : mtkfb.0
</pre>

[https://github.com/TeamYogaBlade2/lenovo_b6000-b8000_open_source_code_raw/blob/09b1950214d26d930d688e38423058c9eb1c9396/mediatek/platform/mt6589/kernel/core/Makefile.boot <code>mediatek/platform/mt6589/kernel/core/Makefile.boot</code>]
<pre>
   zreladdr-y	:= 0x80008000
params_phys-y	:= 0x80000100
initrd_phys-y	:= 0x82600000
</pre>

=== Bootloader data ===

<pre>
$ fastboot getvar all
(bootloader) 	partition-size:userdata: 32000000
(bootloader) 	partition-type:userdata: ext4
(bootloader) 	partition-size:cache: 7e00000
(bootloader) 	partition-type:cache: ext4
(bootloader) 	partition-size:system: 40000000
(bootloader) 	partition-type:system: ext4
(bootloader) 	partition-size:fac: c800000
(bootloader) 	partition-type:fac: ext4
(bootloader) 	partition-size:expdb: a00000
(bootloader) 	partition-type:expdb: raw data
(bootloader) 	partition-size:ebr2: 80000
(bootloader) 	partition-type:ebr2: raw data
(bootloader) 	partition-size:logo: 300000
(bootloader) 	partition-type:logo: raw data
(bootloader) 	partition-size:misc: 80000
(bootloader) 	partition-type:misc: raw data
(bootloader) 	partition-size:sec_ro: 600000
(bootloader) 	partition-type:sec_ro: ext4
(bootloader) 	partition-size:recovery: 600000
(bootloader) 	partition-type:recovery: raw data
(bootloader) 	partition-size:boot: 600000
(bootloader) 	partition-type:boot: raw data
(bootloader) 	partition-size:uboot: 60000
(bootloader) 	partition-type:uboot: raw data
(bootloader) 	partition-size:seccfg: 20000
(bootloader) 	partition-type:seccfg: raw data
(bootloader) 	partition-size:protect_s: a00000
(bootloader) 	partition-type:protect_s: ext4
(bootloader) 	partition-size:protect_f: a00000
(bootloader) 	partition-type:protect_f: ext4
(bootloader) 	partition-size:nvram: 500000
(bootloader) 	partition-type:nvram: raw data
(bootloader) 	partition-size:pro_info: 300000
(bootloader) 	partition-type:pro_info: raw data
(bootloader) 	partition-size:pmt: 400000
(bootloader) 	partition-type:pmt: raw data
(bootloader) 	partition-size:ebr1: 80000
(bootloader) 	partition-type:ebr1: raw data
(bootloader) 	partition-size:mbr: 80000
(bootloader) 	partition-type:mbr: raw data
(bootloader) 	partition-size:preloader: 600000
(bootloader) 	partition-type:preloader: raw data
(bootloader) 	kernel: lk
(bootloader) 	product: BLADE10_ROW_WIFI
(bootloader) 	version: 0.5
all: Done!!
Finished. Total time: 0.004s
</pre>

=== cmdline ===

(b8000-f, twrp)
<pre>
~ # cat /proc/cmdline
console=ttyMT0,921600n1 vmalloc=530M slub_max_order=0 lcm=1-cm_hx8896a01_dsi_vdo_boe fps=5797 bootprof.pl_t=3598 bootprof.lk_t=3631 printk.disable_uart=1 boot_reason=1
</pre>

=== Panel ===

[https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/issues/1 check panel driver reversing]

=== ProjectConfig.mk ===

The ProjectConfig.mk contained in the downstream kernel is fake.

https://gist.github.com/akku1139/ad961f42623679f5d86335a052ea1975

== See also ==

* [https://pcsupport.lenovo.com/us/en/products/tablets/yoga-series/yoga-tablet-10-b8000/z0al Official product page]
* [https://download.lenovo.com/consumer/mobiles_pub/yoga_tablet_8-10_hmm_en_20130916.pdf Official disassembly guide]
* [https://support.lenovo.com/us/en/solutions/pd104151-overview-for-yoga-tablet-10-b8000 Official spec sheet]
* [https://www.gsmarena.com/lenovo_yoga_tablet_10-5836.php GSMArena.com]
* [https://github.com/TeamYogaBlade2/linux/ Kernel Mainlining]
* [https://archive.org/details/b8000-f_twrp Unofficial TWRP (b8000)]
* https://github.com/kz-creator/lenovo-b8000h-linux, https://github.com/haltia-de/device-lenovo-b8000h - out-of-tree progress
