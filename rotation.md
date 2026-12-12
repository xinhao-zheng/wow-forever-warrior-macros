# Rotation | 循环取舍

In a three-target simulation, prioritizing Execute over Whirlwind added 1.61 DPS to the primary target and cost 11.42 DPS on the other two. Total DPS fell by 9.81.

三目标模拟中，斩杀先于旋风斩，主目标每秒多受 1.61 点伤害，另两只合计少受 11.42 点。整群每秒少受 9.81 点。

---

## Priority | 出招顺序

When both abilities were available, only their order changed. Bloodthirst followed both. Each entry gives the full-fight DPS difference, Execute first minus Whirlwind first, with a paired 95% confidence interval.

只在两招都能施放时交换先后，嗜血排在两者之后。表中为整场 DPS 差值，按斩杀优先减旋风优先计算。方括号内为配对差的 95% 置信区间。

| Targets · 目标数 | Primary · 主目标 | Total · 全部目标 |
|---:|---:|---:|
| 1 | +2.74 [+2.50, +2.97] | +2.74 [+2.50, +2.97] |
| 3 | +1.61 [+1.45, +1.77] | −9.81 [−9.99, −9.63] |
| 4 | +1.47 [+1.31, +1.64] | −15.81 [−16.01, −15.60] |

On three targets, mean Whirlwind casts fell from 6.54 to 5.84. In Berserker Stance, `2` tries Execute first. For total damage, use `Q` while the pack is together and safe to hit.

三目标下，旋风斩平均每场由 6.54 次降至 5.84 次。狂暴姿态按 `2` 先试斩杀。要打足整群伤害，能安全覆盖时先按 `Q`。

---

## Timing | 出手时机

A separate comparison kept Whirlwind first. For the first 1.5 seconds of the execute phase, one rotation withheld Execute whenever Whirlwind was on cooldown. The delay cost 3.96 DPS on one target and 3.77 DPS on three.

另一组固定旋风优先。仅在斩杀期最初 1.5 秒内，若旋风尚在冷却，便暂缓斩杀。整场单体少 3.96 DPS，三目标少 3.77 DPS。

In that window, use `F` in Berserker Stance if Execute is ready and Whirlwind is still on cooldown.

此时若旋风还在冷却、斩杀可用，狂暴姿态按 `F` 直接尝试斩杀。

---

## Stance | 换姿

Before the execute phase, the model allowed a switch from Berserker to Battle only when Overpower was available at 5–25 rage. Against a rotation that skipped Overpower, total DPS rose by 3.96%, 5.31% and 5.12% on one, three and four targets. Both rotations omitted Rend.

斩杀期前，只有压制已触发且怒气为 5 至 25 时，才允许从狂暴切战斗打压制。与全程放弃压制相比，单体、三目标、四目标的总 DPS 分别提高 3.96%、5.31%、5.12%。两组均未使用撕裂。

---

## Scope | 边界

[WoWSims Forever v1.0.37](https://github.com/wowsims/forever/releases/tag/v1.0.37) · 50,000 iterations per configuration · seed `20261211` · 60 s · Execute available for the final 12 s.

Level 60 Orc, 17/34/0, pre-raid dual wield, 0 initial rage before prepull actions, 100 ms reaction time. Level 62 targets with 3,500 armor stayed in melee range throughout.

每配置 50,000 次，种子 `20261211`。全程 60 秒，最后 12 秒为斩杀期。60 级兽人，17/34/0，团本前双持，从 0 怒开始战前准备，反应时间 100 毫秒。目标 62 级、3,500 护甲，全程在近战范围内。

Each comparison has its own baseline. The effects cannot be added. The simulations test action order. Whether `EXP` casts Whirlwind on the same press after Execute fails remains unverified.

各项对照的基准不同，收益不能相加。模拟只检验选招规则。斩杀失败后，`EXP` 能否在同一次按键中打出旋风斩，仍须查客户端战斗记录。
