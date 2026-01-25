## How to find???

1. reverse kernel binary (find `mt_set_gpio_mode` etc.), most correct.
2. check [GPIO Pins](https://github.com/TeamYogaBlade2/note/wiki/GPIO-Pins) from downstream kernel

> b8000-f kitkat https://cloud.binary.ninja/bn/1a007dec-8b0b-41e4-84b3-1cb05c508bb9
> ([issue comment](https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/issues/1#issuecomment-3263712835))

fake defs: https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-jellybean_osc/blob/main/mediatek/custom/lenovo89_tb_x10_jb2/kernel/dct/dct/cust_gpio_usage.h

## GPIO57 (`GPIO_OTG_IDDIG_EINT_PIN`)

https://github.com/bq/aquaris-5/blob/bc1d0d0e35c969670e2d869001be944ad0c9c5e5/mediatek/platform/mt6589/kernel/drivers/usb20/usb20.c#L290

## GPIO73 (`GPIO_SPEAKER_EN_PIN`)

[ref:GPIO142](#gpio142-gpio_receiver_en_pin)

## GPIO115 (`GPIO_ACCDET_EINT_PIN`)

```c
printk("<4>[Accdet]accdet_setup_eint\n", r1_40);
mt_set_gpio_mode(0x73, 1);
mt_set_gpio_dir(0x73, 0);
mt_set_gpio_pull_enable(0x73, 0);
mt_eint_set_sens(0xa, 1);
mt_eint_set_hw_debounce(0xa, 0x100); 
```

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/9cbc08db2835715f49ef0a1c032b218fbb707bd5/mediatek/platform/mt6589/kernel/drivers/accdet/accdet.c#L482

## GPIO130 (`USB_DRVVBUS`)

```
130:50001101
```

```c
	MTK_PIN(PINCTRL_PIN(130, "GPIO130"),
		NULL, "mt6589",
		MTK_EINT_FUNCTION(2, 133),
		MTK_FUNCTION(0, "GPIO130"),
		MTK_FUNCTION(1, "MSDC4_DAT0"),
		MTK_FUNCTION(2, "EINT133"),
		MTK_FUNCTION(4, "EXT_FRAME_SYNC"),
		MTK_FUNCTION(5, "USB_DRVVBUS"),
		MTK_FUNCTION(6, "MD_ABB_AFUNC_D[46]"),
		MTK_FUNCTION(7, "LPTE")
	),
```
https://github.com/TeamYogaBlade2/linux/blob/df344c4eaf4a71bcaa9df2127c439d15207a5a0d/drivers/pinctrl/mediatek/pinctrl-mtk-mt6589.h#L1301-L1311

## GPIO142 (`GPIO_RECEIVER_EN_PIN`)

```c
int32_t pc;
int32_t var_4 = pc;
void arg_0;
void* var_c = &arg_0;
mt_set_gpio_mode(0x49, 0);
mt_set_gpio_pull_enable(0x49, 1);
mt_set_gpio_mode(0x8e, 0);
mt_set_gpio_pull_enable(0x8e, 1);
*data_c0b970b8 = (0 << 32) | 0;
return 1;
```

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/9cbc08db2835715f49ef0a1c032b218fbb707bd5/mediatek/custom/common/kernel/sound/amp_sn2145b/yusu_android_speaker.c#L62-L72

## GPIO177 (`SPKR_GPIO_EN_PIN`)

```c
int32_t accdet_turn_off_speaker() {
int32_t pc;
int32_t var_4 = pc;
void arg_0;
void* var_c = &arg_0;
mt_set_gpio_dir(0xb1, 1);
mt_set_gpio_out(0xb1, 0);
mt_set_gpio_dir(0xb2, 1);
return mt_set_gpio_dir(0xb2, 0);
}
```

https://github.com/lenovo-a3-dev/android_kernel_lenovo_mt8389/blob/63c648e6262ed09fcc0694123f6a27e262830850/mediatek/platform/mt6589/kernel/drivers/accdet/accdet.c#L398-L406

## GPIO118 (`SPKL_GPIO_EN_PIN`)

## 255: GPIOEXT23 (`GPIO_CHR_CE_PIN`)

https://github.com/TeamYogaBlade2/android_kernel_lenovo_b8000-new/blob/85e938d6bcf6150cc6ad36df1b697b22f9a4a1c3/mediatek/platform/mt6589/kernel/drivers/power/mt_battery_bq24196.c#L3721-L3765

```c
bq24196_set_chg_config(0)
msleep(0x64)
r5_1 = get_i_sense_volt(0xa)
int32_t var_3c_1 = get_bat_sense_volt(0xa)
bq24196_set_chg_config(1)
msleep(0x64)
mt_set_gpio_mode(0xff, 0)
mt_set_gpio_dir(0xff, 1)
mt_set_gpio_out(0xff, 0)
bq24196_set_en_hiz(0)
bq24196_set_vindpm(0xa)
bq24196_set_reg_rst(0)
bq24196_set_wdt_rst(1)
bq24196_set_sys_min(7)
bq24196_set_iprechg(3)
bq24196_set_iterm(1)
bq24196_set_vreg(0x35)
bq24196_set_batlowv(1)
bq24196_set_vrechg(0)
bq24196_set_en_term(1)
bq24196_set_term_stat(0)
bq24196_set_watchdog(1)
bq24196_set_en_timer(0)
bq24196_set_int_mask(0)
select_charging_curret_bq24196()
int32_t r0_7 = BattVoltToTemp(get_tbat_volt(5))
var_34_1 = r0_7
if (data_c0ba2d1c == 0 && r0_7 + 0x13 u<= 0x4e)
```
<img width="699" height="788" alt="image" src="https://github.com/user-attachments/assets/2fc083f5-ff78-4f43-af53-0f3ef3f59e8a" />

https://gemini.google.com/share/49608e07fc28
