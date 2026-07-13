---
name: jlc-easyeda-pcb-routing
description: Enforce layout, GND copper pour, PCB routing, DRC, and JLCPCB manufacturing rules for 嘉立创EDA / EasyEDA designs. Use when Codex is asked to place components, route PCB nets, review PCB layout, set EasyEDA design rules, inspect GND pours, differential pairs, high-speed nets, power paths, vias, trace width/clearance, JLCDFM/DRC, or PCB manufacturing constraints.
---

# 嘉立创EDA PCB规则

Use this skill as the rule authority for 嘉立创EDA / EasyEDA PCB layout, GND copper pour, routing, and JLCPCB manufacturability.

## Required Workflow

1. Read `references/routing-rules.md` for rule priority, JLCPCB/EasyEDA baseline values, and final DRC/DFM gates.
2. Read `references/layout-ground-pour-rules.md` before placement work, GND review, copper pour review, or any full-board review.
3. Read `references/broad-routing-enhancements.md` when the board has high-speed, differential, analog, switching power, high-current, thermal, RF/antenna, high-voltage, or EMC-sensitive circuits.
4. Identify assumptions: layer count, copper weight, stackup, board thickness, critical nets, power current, voltage/safety class, mechanical constraints, connector direction, thermal loads, and GND strategy.
5. Apply the rule priority below. If two rules conflict, use the stricter one; if the conflict cannot be resolved, stop and report the exact conflict.
6. Prefer placement/layout fixes over forced routing. Do not accept routing that only works by breaking GND continuity, return paths, spacing, current capacity, or manufacturability.
7. Do not call a PCB complete until copper pours are rebuilt, no airwires remain, DRC has zero errors, and manufacturing/DFM checks are addressed.

## Rule Priority

Use this order from strongest to weakest:

1. **P0 User, safety, and mechanical constraints**: explicit user requirements, enclosure/connector/keepout constraints, legal/safety/creepage/clearance rules.
2. **P1 Datasheet and interface requirements**: IC layout guidelines, reference designs, USB/Ethernet/RF/high-speed impedance and length rules.
3. **P2 Calculated electrical constraints**: current/temperature trace width, via current, impedance, thermal, isolation, and voltage spacing calculations.
4. **P3 Manufacturer constraints**: current JLCPCB capability, JLCDFM feedback, drill/annular ring/solder mask/silkscreen/board-edge limits.
5. **P4 EasyEDA project DRC**: configured design rules, net classes, copper pour rules, clearance rules, and DRC results.
6. **P5 This skill defaults**: conservative defaults in `references/routing-rules.md`.
7. **P6 Broad best practices**: placement, GND, EMC, SI/PI, thermal, and DFM heuristics from the reference files.

## Hard Defaults

Only use these when no stricter P0-P4 rule exists:

- 普通信号线: default `0.20 mm`, local minimum `0.15 mm`.
- 普通间距: default `0.20 mm`, local minimum `0.15 mm`.
- 信号过孔: default `0.60 / 0.30 mm` outer/drill, local minimum `0.50 / 0.25 mm`.
- 高密度局部过孔: `0.35 / 0.20 mm` only for local fanout after manufacturing/cost confirmation.
- 板边到铜: target `>= 0.50 mm`, absolute minimum `0.30 mm`.
- 铺铜间距: default `0.25 mm`, local minimum `0.20 mm`.
- 丝印到焊盘: target `>= 0.15 mm`, minimum `0.10 mm`; silkscreen must not cover pads.
- 电源主干: default `>= 0.50 mm`; calculate high-current paths instead of using defaults.

Do not use JLCPCB manufacturing extremes such as `0.10 / 0.10 mm` as ordinary routing defaults.

## Live EasyEDA Work

If operating inside a live EasyEDA client, also use the EasyEDA API skill for connection and automation. This skill remains the rule authority; the EasyEDA API skill is only the execution mechanism.

## External Article Handling

The Zhihu article `https://zhuanlan.zhihu.com/p/672660960` is a pending external source because its body may be blocked by Zhihu access controls. Do not invent its contents. When accessible, paraphrase only the actionable rules into the relevant reference file and mark whether each rule is hard, conditional, or advisory.
