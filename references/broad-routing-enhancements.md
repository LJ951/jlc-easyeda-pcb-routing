# 专项布线补充规则

本文件只负责高速、差分、电源、模拟、高压、热和 EMC/DFM 专项规则。通用制造基线见 `routing-rules.md`；布局和 GND 铺铜见 `layout-ground-pour-rules.md`。

## 1. 数据手册优先

ADC、PHY、USB Hub、PMIC、DCDC、RF、传感器、驱动器等必须先查 datasheet/reference design 的 Layout Guidelines。若其规则比本 skill 更严格，采用数据手册。

## 2. 去耦与电源完整性

- 电源路径应先到去耦电容再到芯片电源脚。
- 小容量高频电容最近，大容量电容可稍远。
- 去耦到 GND 路径必须短、宽、低电感。
- 电源平面或粗线不得在芯片入口前出现细颈。

## 3. 开关电源

- 最小化输入电容-开关器件-GND 的高 di/dt 环路。
- SW 节点铜面积只满足电流和散热，不无意义扩大。
- 反馈/采样线从真实输出点引回，远离 SW、电感、MOSFET 漏极和整流器件。
- 功率地、模拟地/反馈地按芯片参考设计连接。

## 4. 电流与热

- 大电流线宽、铜皮和过孔数量按电流、铜厚、层位置、温升、线长和环境计算。
- 检查所有瓶颈：焊盘出口、连接器、保险丝、过孔、热焊盘、短颈缩线。
- 功率器件、裸露焊盘、稳压器、MOSFET 需要足够铜皮和热过孔。

## 5. 高压与隔离

- 超过 `30 VAC` 或 `60 VDC` 时，不套用普通 `0.20 mm` 间距。
- 按适用 IPC/IEC/UL、污染等级、涂覆、海拔、开槽和板厂能力重新定义 creepage/clearance。
- 铺铜、丝印、过孔和测试点不得侵入隔离边界。

## 6. 高速回流路径

- 高速、时钟、USB、Ethernet、LVDS、MIPI、PCIe 等必须有连续参考平面。
- 不跨平面裂缝、void、隔离槽或长 GND 缝。
- 换层时放置邻近 GND 回流过孔。
- 不把电源平面当高速参考，除非已有明确 AC 回流策略。

## 7. 差分对

- 先确定目标阻抗、叠层、铜厚、介质参数，再定线宽/线距。
- USB 高速通常按 `90 ohm` 差分，以太网通常按 `100 ohm` 差分，最终以接口规范和板厂叠层为准。
- P/N 同层、同宽、同间距、同过孔数量、同参考平面。
- 非耦合段、扇出段、stub 尽量短；测试点和保护器件不得形成长支路。
- 长度匹配只服务接口要求，不做无意义蛇形线。

## 8. 串扰与间距

- 高速差分对与其他高速对或周期信号保持足够隔离；保守可用 `>= 5W` 作为起点。
- 快边沿信号避免长距离紧贴并行。
- 相邻信号层优先正交走线。
- 敏感模拟线远离时钟、PWM、SW 节点和大电流回路。

## 9. 模拟、采样与基准

- ADC 输入、传感器、基准源和运放反馈路径短、安静、远离数字边沿和开关噪声。
- 反馈线从真实采样点引出，不从大电流路径中途取样。
- 模拟区域下面保持连续 GND，不让高速线穿越。

## 10. 晶振与时钟

- 晶振和负载电容靠近芯片，回路短且对称。
- 晶振区远离高速线、开关电源、电感和大电流回路。
- 时钟线短、直、少过孔，不跨参考平面裂缝。

## 11. EMC 与板边

- 有高速/接口/EMC 要求时，板边和接口区域使用 GND 缝合孔。
- ESD 器件靠近外部连接器，放电路径短直到 GND/机壳地策略点。
- 大电流环路和快边沿环路面积最小。

## 12. DFM 专项

- 检查钻孔、孔环、阻焊桥、丝印压焊盘、板边铜、开槽、拼板、测试点可达性。
- via-in-pad、过孔塞孔/填孔、沉金/阻抗/特殊铜厚等特殊工艺必须提前确认成本和板厂能力。
- Gerber 输出后必须用 JLCDFM 或等效工具复查。

## 13. 来源

- Analog Devices mixed-signal PCB layout：https://www.analog.com/en/resources/analog-dialogue/articles/what-are-the-basic-guidelines-for-layout-design-of-mixed-signal-pcbs.html
- TI High-Speed Layout Guidelines：https://www.ti.com/lit/an/scaa082a/scaa082a.pdf
- TI ADC layout/grounding FAQ：https://e2e.ti.com/support/data-converters-group/data-converters/f/data-converters-forum/755516/faq-pcb-layout-guidelines-and-grounding-recommendations-for-high-resolution-adcs
- TI buck regulator EMI/layout：https://www.ti.com/document-viewer/lit/html/SSZT090/GUID-D62264EC-5FF1-497C-9311-E3E043EE6B4F
- TI USB/signal conditioner layout：https://www.ti.com/lit/an/slla414a/slla414a.pdf
- Microchip Gigabit Ethernet Design Guide：https://ww1.microchip.com/downloads/en/Appnotes/00002054A.pdf
- Microchip LAN951x Layout Guidelines：https://ww1.microchip.com/downloads/en/AppNotes/en562751.pdf
- Cadence USB design guidelines：https://resources.pcb.cadence.com/blog/2025-usb-design-guidelines
- Cadence high-voltage creepage/clearance：https://resources.pcb.cadence.com/blog/2022-designing-to-high-voltage-creepage-and-clearance-standards-in-circuit-board-layouts
- KiCad PCB design rules：https://docs.kicad.org/master/en/pcbnew/pcbnew.html
- DigiKey PCB best practices：https://www.digikey.com/en/resources/design-tools/pcb-best-practices
- JLCPCB USB 3.0 differential guide：https://jlcpcb.com/blog/usb3-differential-signaling-design-guide
- IPC-2152 scope：https://www.ipc.org/TOC/IPC-2152.pdf
- Saturn PCB Toolkit：https://saturnpcb.com/saturn-pcb-toolkit/
