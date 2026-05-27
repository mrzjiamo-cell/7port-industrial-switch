# RTL8370N-VB-CG Datasheet 关键信息提取

Datasheet: RTL8370N-VB-CG Draft Datasheet Rev. 0.1 (2013/08/19)

## 1. 基本参数

| 参数 | Datasheet 值 | 之前设计值 | 修正 |
|------|-------------|-----------|------|
| 封装 | LQFP128-EP, **14×20mm**, 1.4mm | LQFP128-EP, 14×14mm | ⚠ 尺寸修正 |
| I/O 电压 (AVDDH/DVDDIO) | **3.3V** (3.135~3.465V) | 3.3V | 正确 |
| 核心电压 (AVDDL/DVDDL/PLLVDDL) | **1.1V** (1.045~1.155V) | 1.0V | ⚠ 回到 1.1V |
| 工作温度 | **0~70°C** (商业级) | -40~85°C | ⚠ 非工业级 |
| 晶振 | 25MHz ±50ppm | 25MHz ±30ppm | 放宽 |
| MDIREF 电阻 | **2.49kΩ 1%** 到 GND | 未设计 | ⚠ 漏了！ |

## 2. 电源引脚明细

| 电压域 | 引脚编号 | 数量 | 说明 |
|--------|---------|------|------|
| AVDDH (3.3V 模拟) | 5, 15, 19, 24, 34, 54, 64, 96, 102, 112 | **10** | PHY 模拟供电 |
| DVDDIO (3.3V 数字) | 77 | **1** | IO 供电 |
| AVDDL (1.1V 模拟) | 10, 18, 29, 39, 49, 59, 107, 117, 128 | **9** | PHY 模拟核心 |
| DVDDL (1.1V 数字) | 20, 21, 22, 23, 76, 78, 92, 95 | **8** | 数字核心 |
| PLLVDDL0 | 122 | **1** | PLL0 供电 1.1V |
| PLLVDDL1 | 44 | **1** | PLL1 供电 1.1V |
| GND | EPAD (底部焊盘) | **1** | 必须焊接接地 |

总计：10+1=11 个 3.3V 引脚，9+8+2=19 个 1.1V 引脚

## 3. 关键 Strapping 配置（非网管模式）

| 引脚 | 名称 | 我们的配置 | 说明 |
|------|------|-----------|------|
| 74 | P5LED0 (RESERVED) | **上拉 4.7k** | Datasheet 要求必须上拉 |
| 80 | EEPROM_MOD/P4LED0 | **下拉 4.7k** | ≤16Kbit (24C02)，LED 高有效 |
| 83 | EN_PWRLIGHT/P3LED2 | **上拉 4.7k** | 使能电源指示灯 |
| 84 | EN_FLASH/P3LED0 | **下拉 4.7k** | 禁用 SPI Flash（纯非网管） |
| 85 | DIS_8051/P2LED2 | **上拉 4.7k** | 禁用 8051，无需固件 |
| 86 | DISAUTOLOAD/P2LED0 | **上拉 4.7k** | 禁用 EEPROM 自动加载 |
| 88 | SMI_SEL1/P1LED2 | 见下方 SMI_SEL | 接口选择 |
| 89 | MID29/P1LED0 | 可选 | Slave SMI 地址 |
| 91 | EN_PHY/P0LED2 | **上拉 4.7k** | 使能内置 PHY |
| 94 | SMI_SEL0/P0LED0 | 见下方 SMI_SEL | 接口选择 |

**SMI_SEL[1:0] 配置：**
- 2b'00: LSB I2C
- 2b'01: MSB I2C
- 2b'10: MDC/MDIO
- 2b'11: RTK I2C Mode
→ 选 2b'00（标准 I2C EEPROM），Pin88 下拉，Pin94 下拉

## 4. SPI Flash 接口（仅当 EN_FLASH=1 时需要）

| 信号 | 引脚 |
|------|------|
| SPIF_CLK | Pin 67 (P7LED2) |
| SPIF_D0 | Pin 68 (P7LED0) |
| SPIF_D1 | Pin 69 (P7LED1) |
| SPIF_CS | Pin 70 (P6LED2) |

**纯非网管模式**：DIS_8051=1, DISAUTOLOAD=1, EN_FLASH=0 → 不需要 SPI Flash，不需要固件！

这意味着 BOM 可以**去掉 W25Q80**。芯片上电直接用默认寄存器配置跑交换。

## 5. 复位

- nRESET: Pin 99，低有效，内部 Schmitt Trigger
- 建议外部 RC: 10kΩ 上拉 + 0.1µF 到地，延时 ~1ms

## 6. SMI/EEPROM 接口

- SCK: Pin 100 (I2C 时钟)
- SDA: Pin 101 (I2C 数据)
- 需 4.7kΩ 上拉到 3.3V
- **纯非网管模式 DISAUTOLOAD=1 时，EEPROM 不被读取，可不焊**

## 7. 关键漏项

### MDIREF (Pin 17)
必须接 **2.49kΩ 1%** 电阻到 GND，为 PHY 提供基准电流。之前原理图漏了！

## 8. 电源方案确认

由于核心电压是 1.1V（不是 1.0V），且 TPS5430 Vref=1.221V 无法输出 1.1V：

```
DC 9-30V → TPS5430 → 3.3V (VDDIO + AVDDH)
                    └→ TLV62569 → 1.1V (AVDDL + DVDDL + PLLVDDL)
```

TLV62569 (Vref=0.6V): R1=12.7k, R2=15k → Vout = 0.6×(12.7/15+1) ≈ 1.108V ✓

## 9. LED 极性

LED 引脚内部上拉 (75kΩ PU)，LED 低有效（灌电流驱动）。
每端口 3 个 LED (LED0/1/2)，但非网管模式默认只用到 2 个。

LED 极性取决于 Strapping 上下拉：
- 引脚上拉 → LED 低有效
- 引脚下拉 → LED 高有效
