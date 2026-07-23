```
1 [MODE 0 - GPIO]
2 [PULL_SEL (Pullup)]
3 [DIN]
4 [DOUT (output voltage) / 1 - high voltage (1.8V/2.8V..) ,0 - low voltage]
5 [PULL EN (Pull-up enabled)]
6 [DIR (Input on the next direction)(3,4 decision is valid]
7 [INV]
8 [IES]
```

```
~ # cat /sys/devices/virtual/misc/mtgpio/pin
PIN: [MODE] [PULL_SEL] [DIN] [DOUT] [PULL EN] [DIR] [INV] [IES]
  0:11101001
  1:11101001
  2:11101001
  3:11101001
  4:10110101
  5:11101001
  6:10001101
  7:11101001
  8:11101001
  9:11101001
 10:11101001
 11:00001001
 12:00001001
 13:00000101
 14:00000101
 15:00001001
 16:00001001
 17:00001001
 18:00001001
 19:00001001
 20:00001001
 21:00001001
 22:00001001
 23:00001001
 24:00001001
 25:00001001
 26:21101001
 27:00001001
 28:00001001
 29:00001001
 30:00001001
 31:00000101
 32:00000101
 33:00001001
 34:10001001
 35:61101001
 36:10001001
 37:10001001
 38:10101001
 39:10001001
 40:10001001
 41:10110101
 42:10000101
 43:10001001
 44:10001101
 45:10001101
 46:11101001
 47:10001101
 48:10001101
 49:11101001
 50:10100101
 51:10100101
 52:10001001
 53:10100101
 54:10100101
 55:10000101
 56:10001001
 57:11101001
 58:10100101
 59:10110101
 60:10110101
 61:10001001
 62:10010101
 63:10001001
 64:11101001
 65:10000101
 66:11101001
 67:11101001
 68:11101001
 69:11101001
 70:10110101
 71:00001001
 72:00001001
 73:00001101
 74:00000101
 75:00001001
 76:00001001
 77:11101001
 78:10110101
 79:11101001
 80:10110101
 81:11101001
 82:10110101
 83:10000101
 84:10000101
 85:10000101
 86:10000101
 87:10000101
 88:00001001
 89:10000101
 90:10000101
 91:10000101
 92:10000101
 93:10000101
 94:00001001
 95:00001001
 96:00001001
 97:00001001
 98:00001001
 99:00001001
100:10000101
101:10000101
102:00001001
103:00001001
104:00001001
105:10001001
106:00001001
107:10110101
108:10000101
109:10001001
110:10001001
111:10001001
112:10000101
113:00001001
114:00001001
115:11100001
116:00000101
117:10100101
118:11101001
119:11101001
120:10101001
121:10101001
122:10001001
123:10001001
124:11101001
125:10001001
126:10001001
127:10001001
128:11101001
129:10001001
130:50001101
131:00110101
132:00000101
133:00000101
134:00001001
135:00001001
136:00001001
137:00111101
138:00000101
139:00000101
140:00110101
141:00000101
142:00001101
143:10101001
144:10001000
145:10001000
146:10001000
147:10001000
148:10001000
149:10001000
150:10001000
151:10001000
152:10001000
153:21101001
154:10001000
155:10001000
156:10001000
157:10001000
158:10001000
159:10001000
160:10001001
161:10001001
162:10001001
163:10001001
164:10001001
165:10001001
166:10001001
167:10001001
168:10001001
169:10001001
170:10001001
171:11001001
172:00001001
173:00001001
174:00001001
175:00001001
176:00001001
177:00000101
178:00000101
179:00000101
180:11101001
181:11101001
182:00001001
183:11101001
184:10000101
185:11101001
186:11101001
187:00001000
188:00001000
189:21001000
190:00001000
191:00001000
192:00001000
193:00001000
194:00001000
195:00001000
196:00001000
197:00001000
198:00001000
199:00001000
200:00001000
201:00001000
202:00001000
203:00001000
204:00001000
205:00001000
206:00001000
207:00001000
208:00001000
209:00001001
210:10001001
211:10001101
212:10001001
213:00001101
214:11001001
215:11001001
216:11001001
217:11001001
218:10001001
219:11101001
220:10110101
221:10001001
222:10001001
223:10001001
224:10001001
225:00000101
226:11101001
227:11101001
228:11101001
229:11001001
230:11101001
231:11101001
232:10000101
233:11101001
234:11101001
235:10101001
236:10000101
237:10000101
238:10001001
239:11101001
240:10101001
241:10101001
242:10101001
243:10101001
244:10000101
245:10101001
246:10101001
247:10001001
248:11101001
249:00001001
250:11101001
251:00001001
252:00001001
253:00001001
254:00001001
255:00000101
256:10000101
257:00001001
258:20101001
259:00001001
260:00001001
261:00001001
262:00001001
263:00001001
264:00001001
265:00001001
266:00001001
267:11101001
268:11101001
269:11101001
270:11101001
271:11101001
272:11101001
273:10001001
274:10001001
275:10001001
276:10001001
277:10100101
278:10100101
279:10100101
280:10100101
~ #
```

mainline

```
~ # cat /sys/kernel/debug/pinctrl/10005000.pinctrl-pinctrl_paris/pinconf-pins
Pin config settings per pin
Format: pin (name): configs
pin 0 (MSDC0_DAT7): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 1 (MSDC0_DAT6): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 2 (MSDC0_DAT5): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 3 (MSDC0_DAT4): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 4 (MSDC0_RSTB): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 5 (MSDC0_CMD): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 6 (MSDC0_CLK): input bias pull up (102 ohms), output drive strength (6 mA), input enabled, pin output (1 level), slew rate (0x1), pu-adv (0x2)
pin 7 (MSDC0_DAT3): input bias pull down (103 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1), pd-adv (0x3)
pin 8 (MSDC0_DAT2): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 9 (MSDC0_DAT1): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 10 (MSDC0_DAT0): output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 11 (NCEB0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 12 (NCEB1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 13 (NRNB): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 14 (NCLE): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 15 (NALE): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 16 (NREB): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 17 (NWEB): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 18 (NLD0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 19 (NLD1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 20 (NLD2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 21 (NLD3): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 22 (NLD4): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 23 (NLD5): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 24 (NLD6): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 25 (NLD7): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 26 (NLD8): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 27 (NLD9): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 28 (NLD10): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 29 (NLD11): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 30 (NLD12): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 31 (NLD13): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 32 (NLD14): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 33 (NLD15): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 34 (EINT0): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 35 (EINT1): input bias pull up (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 36 (EINT2): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 37 (EINT3): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 38 (EINT4): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 39 (PWRAP_SPIDI): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 40 (PWRAP_SPIDO): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 41 (PWRAP_SPICS_B_I): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 42 (PWRAP_SPICK_I): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 43 (PWRAP_EVENT_IN): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 44 (MD1_SIM1_SCLK): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 45 (MD1_SIM1_SRST): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 46 (MD1_SIM1_SDAT): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 47 (MD1_SIM2_SCLK): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 48 (MD1_SIM2_SRST): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 49 (MD1_SIM2_SDAT): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 50 (ADC_CK): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 51 (ADC_WS): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 52 (ADC_DAT_IN): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 53 (DAC_CK): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 54 (DAC_WS): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 55 (DAC_DAT_OUT): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 56 (RTC32K_CK): input bias pull down (1 ohms), input enabled, input schmitt enabled
pin 57 (IDDIG): input bias pull up (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 58 (WATCHDOG): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 59 (SRCLKENA): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 60 (SRCVOLTEN): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 61 (JTCK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 62 (JTDO): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 63 (JTRST_B): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 64 (JTDI): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 65 (JRTCK): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 66 (JTMS): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 67 (SDA3): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 68 (SCL3): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 69 (URXD2): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 70 (UTXD2): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 71 (UCTS2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 72 (URTS2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 73 (PWM1): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 74 (PWM2): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 75 (PWM3): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 76 (PWM4): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 77 (URXD1): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 78 (UTXD1): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 79 (UCTS1): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 80 (URTS1): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 81 (URXD4): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 82 (UTXD4): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 83 (DUAL_BPI1_BUS0): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 84 (DUAL_BPI1_BUS1): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 85 (DUAL_BPI1_BUS2): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 86 (DUAL_BPI1_BUS3): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 87 (DUAL_BPI1_BUS4): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 88 (DUAL_BPI1_BUS5): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 89 (DUAL_BPI1_BUS6): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 90 (DUAL_BPI1_BUS7): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 91 (DUAL_BPI1_BUS8): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 92 (DUAL_BPI1_BUS9): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 93 (DUAL_BPI1_BUS10): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 94 (DUAL_BPI1_BUS11): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 95 (DUAL_BPI1_BUS12): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 96 (DUAL_BPI1_BUS13): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 97 (DUAL_BPI1_BUS14): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 98 (DUAL_BPI1_BUS17): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 99 (DUAL_BPI1_BUS15): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 100 (VM1): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 101 (VM0): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 102 (BSI1B_CS0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 103 (BSI1B_DATA0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 104 (BSI1B_CLK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 105 (TXBPI1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 106 (EXT_CLK_EN): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 107 (SRCLKENA2): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 108 (BSI1A_CS0): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 109 (BSI1A_DATA2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 110 (BSI1A_DATA1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 111 (BSI1A_DATA0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 112 (BSI1A_CLK): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 113 (BSI1C_DATA): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 114 (BSI1C_CLK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 115 (EINT10): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 116 (EINT11): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 117 (EINT16): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 118 (SDA0): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 119 (SCL0): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 120 (I2SIN_CK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 121 (I2SIN_WS): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 122 (I2SIN_DAT): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 123 (I2SOUT_DAT): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 124 (EINT5): input bias pull up (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 125 (EINT6): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 126 (EINT7): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 127 (EINT8): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 128 (EINT9): input bias pull up (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 129 (DISP_PWM): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 130 (MSDC4_DAT0): output drive strength (10 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 131 (MSDC4_DAT1): output drive strength (10 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 132 (LPCE1B): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 133 (LPCE0B): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 134 (MSDC4_DAT5): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 135 (MSDC4_DAT6): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 136 (MSDC4_DAT7): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 137 (MSDC4_DAT4): output drive strength (10 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 138 (MSDC4_DAT2): output drive strength (10 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 139 (MSDC4_CLK): output drive strength (10 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 140 (MSDC4_DAT3): output drive strength (10 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 141 (MSDC4_CMD): output drive strength (10 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 142 (MSDC4_RSTB): input bias disabled, output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 143 (DPI0_VSYNC): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 144 (DPI0_HSYNC): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 145 (DPI0_DE): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 146 (DPI0_CK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 147 (DPI0_B0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 148 (DPI0_B1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 149 (DPI0_B2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 150 (DPI0_B3): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 151 (DPI0_B4): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 152 (DPI0_B5): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 153 (DPI0_B6): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 154 (DPI0_B7): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 155 (DPI0_G0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 156 (DPI0_G1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 157 (DPI0_G2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 158 (DPI0_G3): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 159 (DPI0_G4): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 160 (DPI0_G5): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 161 (DPI0_G6): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 162 (DPI0_G7): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 163 (DPI0_R0): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 164 (DPI0_R1): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 165 (DPI0_R2): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 166 (DPI0_R3): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 167 (DPI0_R4): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 168 (DPI0_R5): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 169 (DPI0_R6): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 170 (DPI0_R7): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 171 (MSDC1_INSI): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 172 (MSDC2_INSI): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 173 (MSDC2_SDWPI): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 174 (MSDC2_DAT2): input bias pull down (1 ohms), output drive strength (20 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 175 (MSDC2_DAT3): input bias pull down (1 ohms), output drive strength (20 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 176 (MSDC2_CMD): input bias pull down (1 ohms), output drive strength (20 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 177 (MSDC2_CLK): input bias disabled, output drive strength (20 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 178 (MSDC2_DAT1): input bias disabled, output drive strength (20 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 179 (MSDC2_DAT0): input bias disabled, output drive strength (20 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 180 (MSDC1_DAT0): input bias pull up (1 ohms), output drive strength (4 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 181 (MSDC1_DAT1): input bias pull up (1 ohms), output drive strength (4 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 182 (MSDC1_SDWPI): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 183 (MSDC1_CMD): input bias pull up (1 ohms), output drive strength (4 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 184 (MSDC1_CLK): input bias pull down (1 ohms), output drive strength (4 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 185 (MSDC1_DAT2): input bias pull up (1 ohms), output drive strength (4 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 186 (MSDC1_DAT3): input bias pull up (1 ohms), output drive strength (4 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 187 (GPIO187): input bias pull down (1 ohms)
pin 188 (GPIO188): input bias pull down (1 ohms)
pin 189 (GPIO189): input bias pull up (1 ohms)
pin 190 (GPIO190): input bias pull down (1 ohms)
pin 191 (GPIO191): input bias pull down (1 ohms)
pin 192 (GPIO192): input bias pull down (1 ohms)
pin 193 (GPIO193): input bias pull down (1 ohms)
pin 194 (GPIO194): input bias pull down (1 ohms)
pin 195 (GPIO195): input bias pull down (1 ohms)
pin 196 (GPIO196): input bias pull down (1 ohms)
pin 197 (CMDAT6): input bias pull down (1 ohms)
pin 198 (CMDAT7): input bias pull down (1 ohms)
pin 199 (CMDAT8): input bias pull down (1 ohms)
pin 200 (CMDAT9): input bias pull down (1 ohms)
pin 201 (CMHSYNC): input bias pull down (1 ohms)
pin 202 (CMVSYNC): input bias pull down (1 ohms)
pin 203 (CMDAT2): input bias pull down (1 ohms)
pin 204 (CMDAT3): input bias pull down (1 ohms)
pin 205 (CMDAT4): input bias pull down (1 ohms)
pin 206 (CMDAT5): input bias pull down (1 ohms)
pin 207 (CMDAT0): input bias pull down (1 ohms)
pin 208 (CMDAT1): input bias pull down (1 ohms)
pin 209 (CMPCLK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 210 (CMMCLK): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 211 (CMRST): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 212 (CMPDN): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 213 (CMFLASH): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 214 (SDA1): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 215 (SCL1): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 216 (SDA2): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 217 (SCL2): input bias pull up (1 ohms), input enabled, input schmitt enabled
pin 218 (SRCLKENAI): input bias pull down (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 219 (URXD3): input bias pull up (1 ohms), output drive strength (12 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 220 (UTXD3): input bias disabled, output drive strength (12 mA), input enabled, pin output (1 level), slew rate (0x1)
pin 221 (MRG_I2S_PCM_CLK): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 222 (MRG_I2S_PCM_SYNC): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 223 (MRG_I2S_PCM_RX): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 224 (MRG_I2S_PCM_TX): input bias pull down (1 ohms), output drive strength (6 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 225 (MD1_DAI_RX_GPIO): input bias disabled, output drive strength (6 mA), input enabled, pin output (0 level), slew rate (0x1)
pin 226 (MSDC3_DAT2): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 227 (MSDC3_DAT3): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 228 (MSDC3_CMD): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 229 (MSDC3_CLK): input bias pull down (102 ohms), output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1), pd-adv (0x2)
pin 230 (MSDC3_DAT1): output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1)
pin 231 (MSDC3_DAT0): input bias pull down (103 ohms), output drive strength (10 mA), input enabled, input schmitt enabled, slew rate (0x1), pd-adv (0x3)
```