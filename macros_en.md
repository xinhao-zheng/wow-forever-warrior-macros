# Warrior macros

Use `/m` to create one macro per block. Name it by its three-letter ID and select the question-mark icon.
Replace [The Ziggler](https://foreverdb.net/item/8006-the-ziggler) in `INT` and `SBI` with your off-hand weapon's name. Replace [Crest of Darkshire](https://foreverdb.net/item/6223-crest-of-darkshire) in `SBI` with your shield's name. Check the [255-character limit](https://github.com/Eightylol/Forever-Macros) after substitution.

The lines specify attempt order. Whether a later spell fires on the same keypress after a failed cast remains unverified.

---

## WTC

`Q` · Whirlwind / Thunder Clap

```text
#showtooltip
/cast [stance:3] Whirlwind; Thunder Clap
```

Berserker uses Whirlwind. Battle and Defensive use Thunder Clap.

## BRP

`E` · Bloodthirst / Rend Priority

```text
#showtooltip Bloodthirst
/startattack [harm,nodead]
/cast Bloodthirst
/cast [stance:1/2] Rend
```

Only Battle and Defensive also attempt Rend.

## EOR

`F` · Execute / Overpower / Revenge

```text
#showtooltip [stance:2] Revenge; Execute
/cast [stance:1/3] Execute
/cast [stance:1] Overpower; [stance:2] Revenge
```

Battle tries Execute before Overpower. Defensive uses Revenge.

## GAP

`R` · Gap Closer

```text
#showtooltip Charge
/stopmacro [noharm][dead]
/cast [nocombat,stance:1] Charge; [nocombat] Battle Stance; [combat,stance:3] Intercept
```

Out of combat, press once to enter Battle Stance if needed, then again to Charge. In combat, only Berserker Stance allows Intercept.

## OMB

`Y` · Overpower / Mocking Blow

```text
#showtooltip Mocking Blow
/stopmacro [noharm][dead]
/cast [nostance:1] Battle Stance
/cast Overpower
/cast Mocking Blow
```

Mocking Blow can force the target to attack you for six seconds. Avoid repeated presses.

## HST

`1` · Heroic Strike

```text
#showtooltip Heroic Strike
/startattack [harm,nodead]
/cast [nostance:3] Berserker Stance
/cast !Heroic Strike
```

Attempts to switch to Berserker Stance and queue Heroic Strike. Check the queue before pressing again.

## EXP

`2` · Execute Priority

```text
#showtooltip
/stopmacro [noharm][dead]
/startattack
/cast [stance:1/3] Execute
/castsequence [stance:3] reset=combat Whirlwind, Bloodthirst
/cast [stance:1] Overpower; [stance:2] Revenge
/cast Bloodthirst
```

Use the same macro on all three pages. Battle and Berserker try Execute first. Defensive skips it and tries Revenge.

## CLV

`3` · Cleave

```text
#showtooltip Cleave
/startattack [harm,nodead]
/cast [nostance:3] Berserker Stance
/cast !Cleave
```

Cleave and Heroic Strike share the next main-hand swing. Both keys attempt to leave Defensive Stance.

## SUN

`4` · Sunder Armor

```text
#showtooltip Sunder Armor
/startattack [harm,nodead]
/cast Sunder Armor
```

Apply or refresh stacks when assigned.

## INT

`5` · Interrupt

```text
#showtooltip [stance:3][noworn:Shields] Pummel; Shield Bash
/equipslot [mod:alt,worn:Shields] 17 The Ziggler
/stopmacro [mod:alt][noharm][dead]
/cast [stance:1,noworn:Shields] Berserker Stance
/cast [stance:1,worn:Shields] Shield Bash; Pummel
```

Battle and Berserker. If the first press only changes stance, press again while the cast continues and Pummel is ready. With a shield equipped, use `Alt+5` to restore the off-hand weapon.

## SBI

`5` · Shield Bash Interrupt

```text
#showtooltip Shield Bash
/equipslot [mod:alt,worn:Shields] 17 The Ziggler
/stopmacro [mod:alt]
/cast [worn:Shields,harm,nodead] Shield Bash
/equipslot [noworn:Shields] 17 Crest of Darkshire
```

Defensive. If the first press equips the shield, wait for the global cooldown and press again. With a shield equipped, use `Alt+5` to restore the off-hand weapon.

## TAU

Dedicated key · Taunt

```text
#showtooltip Taunt
/stopmacro [noharm][dead]
/cast [stance:2] Taunt; Defensive Stance
```

From another stance, press once for Defensive Stance and again for Taunt.
