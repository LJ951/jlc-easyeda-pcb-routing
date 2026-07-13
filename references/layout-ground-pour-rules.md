# 布局与 GND 铺铜规则

本文件只负责布局阶段、GND 平面、GND 铺铜和缝合孔。制造基线见 `routing-rules.md`；高速/电源/模拟专项见 `broad-routing-enhancements.md`。

## 1. 布局优先级

1. **机械先行**：板框、安装孔、连接器方向、外壳、开窗、禁布区和天线 keepout 先定。
2. **关键器件先放**：主控、PMIC/DC-DC、ADC/DAC、晶振、PHY/USB/RF、功率器件、连接器优先。
3. **按功能分区**：电源、数字、高速接口、模拟采样、RF/天线、功率负载分区，噪声源远离敏感源。
4. **按信号流摆放**：连接器/传感器/电源入口到处理器/驱动/输出应形成自然短路径。
5. **布线失败先改布局**：若关键线绕远、GND 被切碎、环路过大或过孔过多，必须回到布局阶段。

## 2. 必须靠近的器件

- 去耦电容靠近对应 IC 电源脚和地脚，优先同层放置。
- 晶振、负载电容和芯片引脚形成最小安静回路。
- USB/Ethernet/RF/高速接口的连接器、ESD、共模电感、AC 耦合电容和 PHY/芯片按参考设计短直摆放。
- DC/DC 的输入电容、开关管/芯片、电感、整流/同步器件、输出电容按高 di/dt 环路最小化摆放。
- ADC/传感器/基准源/运放按短、安静、远离开关噪声摆放。

## 3. GND 平面策略

- 4 层及以上优先使用完整内层 GND；2 层板至少一面尽量保持连续 GND。
- 混合信号板优先单一完整 GND 平面加布局分区；分割地只能在有明确依据时使用。
- 高速/时钟/差分不得跨 GND 裂缝、void 或隔离槽。
- 不允许为了走线把 GND 切成窄颈、长缝、孤岛或单点细连接。
- 表层碎铜不能替代连续参考平面。

## 4. GND 铺铜规则

- EasyEDA 中 GND 铺铜必须绑定 `GND` 网络；浮铜默认禁止。
- 默认删除孤岛铜；只有明确用于散热/铜平衡且可靠接入 GND/电源时才保留。
- 铺铜间距按 EasyEDA 规则和本 skill 默认值取更严格者。
- 每次移动器件、修改走线、过孔或规则后必须重建铺铜，再跑 DRC。
- 铺铜不能遮盖未布线问题；铺铜前后都要检查飞线。
- 同层多个铜区必须设置优先级，避免低优先级铜区形成碎铜或意外隔断。

## 5. GND 连接与缝合孔

- GND 焊盘优先短粗接入 GND 面/铺铜，不用细线串接多个 GND。
- 每个关键去耦电容应有靠近 GND 焊盘的接地过孔；高速/RF/大电流去耦可用多个地过孔。
- 高速、时钟、差分、快边沿信号换层时，在信号过孔附近放 GND 回流过孔。
- 板边、接口、屏蔽壳、ESD、RF/高速区域按需要布 GND stitching vias。
- 屏蔽地与系统 GND 的连接按接口规范和 EMC 策略决定，不随意长线接地。

## 6. 禁止项

- GND 铺铜进入天线 keepout。
- GND 或其他铜皮跨越高压隔离槽、一次/二次侧隔离区或安规间距。
- 2 层板底层被大量信号切碎。
- 底层器件压在关键高速/电源回流路径下。
- 功率裸露焊盘只靠细热焊盘散热，缺少铜皮或热过孔。

## 7. 布局/GND 完成检查

- 机械约束、连接器方向和禁布区确认。
- 功能分区清晰，关键器件已按优先级放置。
- 去耦、晶振、反馈、采样、基准源位置合格。
- GND 面连续，无长缝、窄颈、浮铜和无意义孤岛。
- 高速/差分换层有回流地过孔。
- 铺铜已绑定正确网络并重建。
- 板边、隔离区、天线 keepout 和安装孔无违规铜皮。

## 8. 来源

- 嘉立创EDA铺铜：https://docs.lceda.cn/PCB/Copper-Pour/index.html
- EasyEDA Copper Area：https://docs.easyeda.com/en/PCB/Copper-Pour/
- EasyEDA Pro Copper Region：https://prodocs.easyeda.com/en/pcb/place-copper-region/index.html
- Altium PCB layout guidelines：https://resources.altium.com/p/pcb-layout-guidelines
- Altium copper pour/stitching：https://resources.altium.com/p/copper-pour-and-stitching-do-you-need-them-pcb-layout
- Analog Devices RF/mixed-signal layout：https://www.analog.com/en/resources/technical-articles/pcbs-layout-guidelines-for-rf--mixedsignal.html
- Analog Devices mixed-signal layout：https://www.analog.com/en/resources/analog-dialogue/articles/what-are-the-basic-guidelines-for-layout-design-of-mixed-signal-pcbs.html
- Microchip layout recommendations：https://onlinedocs.microchip.com/oxy/GUID-2DCA3E6A-13AB-4E10-B0FD-03E552AD0268-en-US-2/GUID-8CD90805-8F20-43A4-A6DF-B93459F8B2A1.html
- Cadence power/ground plane practices：https://resources.pcb.cadence.com/layout-and-routing/2024-power-plane-and-ground-pane-pcb-design-best-practices

