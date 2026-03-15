```
~ # cat /proc/interrupts
           CPU0       CPU1       CPU2       CPU3
 14:          1          0          0          0         -  debug-signal
 29:        323        300        342        293         -  timer
 64:        577          0          0          0         -  mt_usb
 70:          0          0          0          0         -  mtk-thermal
 71:        555          0          0          0         -  mtk-msdc
 72:        140          0          0          0         -  mtk-msdc
 74:          0          0          0          0         -  mtk-msdc
 76:         10          0          0          0         -  mt-i2c
 77:          0          0          0          0         -  mt-i2c
 78:          0          0          0          0         -  mt-i2c
 79:         63          0          0          0         -  mt-i2c
 80:         12          0          0          0         -  mt-i2c
 81:          0          0          0          0         -  mt-i2c
 82:          0          0          0          0         -  mt-i2c
 89:          0          0          0          0         -  GDMA1
 90:          0          0          0          0         -  GDMA2
110:          0          0          0          0         -  mt-spi.0
126:          0          0          0          0         -  mt_emi_mpu, spc
136:          0          0          0          0         -  Afe_ISR_Handle
137:          0          0          0          0         -  M4U_device
138:          0          0          0          0         -  M4U_device
139:          0          0          0          0         -  M4U_device
140:          0          0          0          0         -  M4U_device
144:          0          0          0          0         -  mt-spm
145:         12          0          0          0         -  mt6589-gpt
148:          6          0          0          0         -  EINT
160:          0          0          0          0         -  pmic_wrap
161:          0          0          0          0         -  mtk-kpd
169:          0          0          0          0         -  MAU0
173:          0          0          0          0         -  MAU1
176:          0          0          0          0         -  gfmt_driver
179:          1          0          0          0         -  jpeg_enc_driver
180:          1          0          0          0         -  jpeg_dec_driver
183:          0          0          0          0         -  isp
186:          0          0          0          0         -  MAU3
188:          0          0          0          0         -  MAU4
192:         14          0          0          0         -  mtk_disp
193:          0          0          0          0         -  mtk_disp
194:          0          0          0          0         -  mtk_disp
195:       1107          0          0          0         -  mtk_disp
196:          0          0          0          0         -  mtk_disp
197:          0          0          0          0         -  mtk_disp
198:       3271          0          0          0         -  mtk_disp
199:          0          0          0          0         -  mtk_disp
200:          6          0          0          0         -  mtk_disp
204:          0          0          0          0         -  mtkfb
207:          0          0          0          0         -  MAU2
208:          0          0          0          0         -  mtk_disp
209:          0          0          0          0         -  mtk_disp
232:          0          0          0          0         -  CIRQ
FIQ:              fiq_glue
IPI0:          0          0          0          0  Timer broadcast interrupts
IPI1:        524       2292        880        576  Rescheduling interrupts
IPI2:          8          5          6          9  Function call interrupts
IPI3:          0          0          1          0  Single function call interrupts
IPI4:          0          0          0          0  CPU stop interrupts
IPI5:          0          0          0          0  CPU backtrace
Err:          0
```