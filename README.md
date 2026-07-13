# 嘉立创EDA PCB 智能布局布线 Skill

面向 Codex 的 PCB 领域 Skill，用于在嘉立创EDA / EasyEDA 设计中约束布局、GND 铺铜、关键网络布线、DRC 和 JLCPCB 可制造性检查。

它不是一个脱离 EDA 软件独立运行的几何自动布线器，而是一套规则驱动的 Agent 工作流：先识别板级约束和网络类型，再规划布局布线策略，最后通过 DRC/DFM 反馈迭代修正设计。

## 主要能力

- 按机械约束、数据手册、电气计算、板厂能力和项目 DRC 建立规则优先级。
- 规划器件布局、功能分区、连接器方向和关键器件位置。
- 检查 GND 平面连续性、铺铜网络、孤岛铜、窄颈和回流路径。
- 区分电源、时钟、晶振、差分、高速、模拟和普通低速网络。
- 检查线宽、间距、过孔、板边铜、丝印、载流能力和热设计。
- 将飞线、DRC 和 JLCDFM 结果转化为可执行的修改任务。
- 为嘉立创EDA API 或其他 EDA 自动化工具提供规则决策层。

## 工作流程

```text
读取 PCB 与设计约束
        |
        v
识别板层、铜厚、板框、器件和网络类型
        |
        v
布局与关键网络规划
        |
        v
低速非关键网络自动化处理
        |
        v
重建 GND 铺铜并执行 DRC/JLCDFM
        |
        v
根据违规结果迭代修正
```

## 规则优先级

当规则冲突时，按以下顺序执行，无法判断时停止并报告冲突：

1. 用户、安全和机械约束
2. 芯片数据手册与接口规范
3. 电流、阻抗、温升和安规等计算结果
4. JLCPCB 制造能力与 JLCDFM 反馈
5. 嘉立创EDA 项目 DRC 规则
6. 本 Skill 的保守默认值
7. 通用 PCB 布局布线经验

## 安装

将本仓库克隆到 Codex skills 目录：

```powershell
git clone https://github.com/LJ951/jlc-easyeda-pcb-routing.git "$HOME/.codex/skills/jlc-easyeda-pcb-routing"
```

也可以下载 ZIP，解压后确保目录结构如下：

```text
jlc-easyeda-pcb-routing/
|-- SKILL.md
|-- agents/
|   `-- openai.yaml
`-- references/
    |-- routing-rules.md
    |-- layout-ground-pour-rules.md
    `-- broad-routing-enhancements.md
```

重新启动 Codex 后，在涉及 PCB 布局、布线、铺铜或 DRC/DFM 的任务中调用该 Skill。

## 使用示例

```text
使用 jlc-easyeda-pcb-routing 检查这块两层 STM32 控制板，重点检查电源、晶振、GND 铺铜和板边间距。
```

```text
根据 JLCPCB 常规工艺为这个嘉立创EDA PCB 设置线宽、间距、过孔和铺铜规则，并列出所有假设。
```

```text
审查 USB 差分对、DC/DC 和模拟采样区域，给出需要优先修改的布局和布线问题。
```

## 默认制造基线

默认值仅用于普通 1 oz、常规 FR-4、2 层或普通多层板。数据手册、计算结果和板厂能力优先。

| 项目 | 默认值 | 局部最小值 |
| --- | ---: | ---: |
| 普通信号线宽 | 0.20 mm | 0.15 mm |
| 普通安全间距 | 0.20 mm | 0.15 mm |
| 信号过孔外径/钻孔 | 0.60/0.30 mm | 0.50/0.25 mm |
| 板边到铜 | >= 0.50 mm | 0.30 mm |
| 铺铜间距 | 0.25 mm | 0.20 mm |
| 电源主干 | >= 0.50 mm | 按电流和温升计算 |

不要将板厂极限工艺参数作为整板默认布线参数。

## 文件说明

- `SKILL.md`：Skill 入口、规则优先级和执行要求。
- `references/routing-rules.md`：制造基线、嘉立创EDA 设置和最终验收门槛。
- `references/layout-ground-pour-rules.md`：布局、GND 平面、铺铜和缝合孔规则。
- `references/broad-routing-enhancements.md`：高速、差分、电源、模拟、高压、热和 EMC/DFM 规则。
- `agents/openai.yaml`：Codex 中的显示名称和默认提示词。

## 能力边界

- 自动布线仅适用于低速、非关键网络；关键网络必须优先规划和复查。
- 差分阻抗必须结合实际叠层、铜厚和介质参数计算。
- 高电流、高压、隔离、RF 和特殊工艺必须使用对应标准及器件数据手册。
- 任何输出都不能替代嘉立创EDA DRC、JLCDFM、Gerber 检查和工程师审核。

## 贡献

欢迎通过 Issue 或 Pull Request 补充可验证的嘉立创EDA、JLCPCB、器件数据手册和行业标准规则。新增规则应注明来源，并标记为强制、条件适用或建议。

## 许可证

本项目使用 [MIT License](LICENSE)。

## 免责声明

本项目为个人开源项目，与深圳嘉立创科技集团股份有限公司、嘉立创EDA 或 JLCPCB 无官方隶属或背书关系。制造前请以官方最新文档、实际报价页面、DRC/JLCDFM 结果及工程审核为准。
