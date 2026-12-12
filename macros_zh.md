# 战士宏

输入 `/m`，每个代码块建一枚宏。用三字母缩写命名，图标选问号。
将 `INT` 和 `SBI` 中的「迅击匕首」换成你的副手武器全名，将 `SBI` 中的「夜色镇徽记之盾」换成你的盾牌全名。替换后核对宏的长度。

各行按尝试顺序排列。前一招没打出，后面的技能能否在同一次按键中打出，仍待实测。

---

## WTC

`Q` · Whirlwind / Thunder Clap

```text
#showtooltip
/cast [stance:3] 旋风斩; 雷霆一击
```

狂暴用旋风斩，战斗和防御用雷霆一击。

## BRP

`E` · Bloodthirst / Rend Priority

```text
#showtooltip 嗜血
/startattack [harm,nodead]
/cast 嗜血
/cast [stance:1/2] 撕裂
```

仅战斗和防御姿态另试撕裂。

## EOR

`F` · Execute / Overpower / Revenge

```text
#showtooltip [stance:2] 复仇; 斩杀
/cast [stance:1/3] 斩杀
/cast [stance:1] 压制; [stance:2] 复仇
```

战斗先试斩杀，再试压制。防御只试复仇。

## GAP

`R` · Gap Closer

```text
#showtooltip 冲锋
/stopmacro [noharm][dead]
/cast [nocombat,stance:1] 冲锋; [nocombat] 战斗姿态; [combat,stance:3] 拦截
```

脱战时若不在战斗姿态，先按一次切姿，再按一次冲锋。进战后仅狂暴姿态可拦截。

## OMB

`Y` · Overpower / Mocking Blow

```text
#showtooltip 惩戒痛击
/stopmacro [noharm][dead]
/cast [nostance:1] 战斗姿态
/cast 压制
/cast 惩戒痛击
```

惩戒痛击生效后，目标会攻击你 6 秒。不要连按。

## HST

`1` · Heroic Strike

```text
#showtooltip 英勇打击
/startattack [harm,nodead]
/cast [nostance:3] 狂暴姿态
/cast !英勇打击
```

先试切狂暴，再试排英勇打击。确认没排上再补按。

## EXP

`2` · Execute Priority

```text
#showtooltip
/stopmacro [noharm][dead]
/startattack
/cast [stance:1/3] 斩杀
/castsequence [stance:3] reset=combat 旋风斩, 嗜血
/cast [stance:1] 压制; [stance:2] 复仇
/cast 嗜血
```

三页共用这一枚宏。战斗和狂暴先试斩杀，防御跳过斩杀，先试复仇。

## CLV

`3` · Cleave

```text
#showtooltip 顺劈斩
/startattack [harm,nodead]
/cast [nostance:3] 狂暴姿态
/cast !顺劈斩
```

顺劈斩与英勇打击共用下一次主手攻击。两个键在防御姿态下都会尝试切回狂暴。

## SUN

`4` · Sunder Armor

```text
#showtooltip 破甲攻击
/startattack [harm,nodead]
/cast 破甲攻击
```

轮到你负责破甲时，按需叠层或刷新。

## INT

`5` · Interrupt

```text
#showtooltip [stance:3][noequipped:盾牌] 拳击; 盾击
/equipslot [mod:alt,equipped:盾牌] 17 迅击匕首
/stopmacro [mod:alt][noharm][dead]
/cast [stance:1,noequipped:盾牌] 狂暴姿态
/cast [stance:1,equipped:盾牌] 盾击; 拳击
```

战斗与狂暴页。若第一按只切了姿态，敌人仍在读条且拳击可用，再按一次。持盾时按 `Alt+5` 换回副手。

## SBI

`5` · Shield Bash Interrupt

```text
#showtooltip 盾击
/equipslot [mod:alt,equipped:盾牌] 17 迅击匕首
/stopmacro [mod:alt]
/cast [equipped:盾牌,harm,nodead] 盾击
/equipslot [noequipped:盾牌] 17 夜色镇徽记之盾
```

防御页。无盾时第一按装盾，等公共冷却结束再按一次。持盾时按 `Alt+5` 换回副手。

## TAU

独立键 · Taunt

```text
#showtooltip 嘲讽
/stopmacro [noharm][dead]
/cast [stance:2] 嘲讽; 防御姿态
```

防御姿态直接嘲讽。其他姿态先按一次切防御，再按一次嘲讽。
