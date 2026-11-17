# When

`<When>` says **when** its effects run: on hit, at the start of the turn, while a condition holds... Every `<Effect>` (of a skill, a coin, a passive or a custom status) is a list of `<When>`s, and every effect goes inside one.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `condition` | Yes | The trigger: when it fires. One of the [triggers](#triggers) below, written exactly as in the table (`On Hit`, `Turn End`...). |
| `or` | No | More triggers that fire this same `When`, separated by `\|`: `or="Ally Attack End"`, `or="Clash Lose\|On Evade"`. They share its `max-times`. |
| `label` | No | Only with `condition="Always"`: the trigger name shown in the description (`label="On Hit"`). It changes only the text, never the combat. |
| `max-times` | No | It fires at most this many times (1 or more) per period of `limit`, for each unit that has it. |
| `limit` | No | Only with `max-times`: when the count goes back to 0. `per turn`, `per coin`, `per skill` or `per battle` (see [Limits](#limits-max-times-and-limit)). |

**Content:** the effects, in the order they run: [Inflict](Inflict), [Gain](Gain), [Reduce](Reduce), [InflictBonus](InflictBonus), [Heal](Heal), [ExtraDamage](ExtraDamage), [Get](Get), [Activate](Activate), [Burst](Burst), [Convert and Entangle](Amplitude), [Power](Power), [AttackWeight](AttackWeight), [DamageBonus](DamageBonus), [DamageTaken](DamageTaken), [Rival](Rival), [Speed](Speed), [Use](Use), [PreventStagger](PreventStagger), [MinimumHP](MinimumHP), [NullifyDamage](NullifyDamage), [StaggerThreshold](StaggerThreshold), [RemoveThreshold](RemoveThreshold), [RecoverStagger](RecoverStagger), [Retreat](Retreat), [Discard](Discard), [Field and Consume](Field), and the flow elements [If](If), [ForEach](ForEach), [Chance](Chance), [NextCoin](NextCoin) and [Grant](Grant).

## Triggers

### Always

| Trigger | When it fires |
|---|---|
| `Always` | It is not fired: it is a **permanent** effect, active while its conditions hold. See [Always](#always-1) below. |

### Before / after the combat phase

| Trigger | When it fires |
|---|---|
| `Turn Start` | At the start of the turn, while the player is still choosing skills. Only **passives** fire it (those with no requirement, or with an `owned` requirement: no skill has been chosen yet), on the field and in support. Nothing shows in the combat log. |
| `Combat Start` | When the combat phase starts: active passives (field and support), the own Effect of each chosen skill, and what was given with [Grant](Grant). |
| `Turn End` | When the combat phase ends: active passives (field and support), the own Effect of each chosen skill, and granted triggers. |

### During the combat phase

| Trigger | When it fires |
|---|---|
| `Before Use` | When the skill is used (a clash, an unopposed attack, a Guard when it activates, an Evade on its first roll), before `On Use`. |
| `On Use` | When the skill is used, right after `Before Use`. |
| `Clash Start` | Before the first round of a clash, on both skills. |
| `Clash Win` | When the clash ends, on the skill that won it. |
| `Clash Lose` | When the clash ends, on the skill that lost it. |

### During skill usage

| Trigger | When it fires |
|---|---|
| `Before Getting Hit` | Before each hit this unit takes (after its Evade, before the damage). Passives and granted triggers of the unit being hit, with the **attacker** as the target. |
| `Before Attack` | When the skill starts its attack (after winning the clash, or unopposed), before the target's Guards. |
| `On Unopposed Attack` | When an attack without a clash starts, together with `Before Attack`. |
| `On Kill` | When a hit leaves its target at 0 HP. |
| `On Ally Death` | When an ally falls, for any reason, once per fallen ally. Passives and granted triggers of the other living allies (field and support), with the **fallen ally** as the target. Use [Gain](Gain) here: an [Inflict](Inflict) would go to the fallen ally. |
| `On Ally Kill` | When **another** ally leaves an enemy at 0 HP with a hit (what the hit causes, like Rupture, counts; Burn or Bleed at Turn End do not, and neither does an ally killed with Indiscriminate). Passives, custom statuses and granted triggers of the other living allies (field and support), with the dead enemy as the target. After the killer's `On Kill`. |
| `Attack End` | When the skill's attack ends (not if the unit falls or is staggered halfway). On coins too: once, for each coin that was tossed in that attack (not the ones broken in the clash), before the skill's own. |
| `Ally Attack End` | When the attack of **another** ally's skill ends (when its `Attack End` fires). Passives, custom statuses and granted triggers of the other living allies (field and support), with the targets of that attack as targets (the main one first). The [ForEach](ForEach) group `attacked` is the units it hit. |
| `Enemy Attack End` | When the attack of an **enemy** skill ends. Passives, custom statuses and granted triggers of the units on the other side (field and support), with the **attacker** as the target. The group `attacked` is the units it hit. After `Ally Attack End`. |

### During coin usage

| Trigger | When it fires |
|---|---|
| `Coin Start` | Before each coin of the attack is tossed (not in the clash rounds). |
| `On Hit` | After the damage of each hit. |
| `Heads Hit` | After the damage of each hit with Heads, after `On Hit`. |
| `Tails Hit` | After the damage of each hit with Tails, after `On Hit`. |
| `Hit after Clash Win` | After the damage of each hit of a skill that won its clash. |
| `Hit after Clash Lose` | **Never fires:** the loser of a clash does not hit. |
| `On Hit without Cracking` | **Never fires (not implemented yet).** |
| `On Crit` | On each critical hit (Poise), after `On Hit`, `Heads Hit` / `Tails Hit` and `Hit after Clash Win`. |
| `On Crit - Heads Hit` | A critical hit with the coin on Heads, after `On Crit`. |
| `On Crit - Tails Hit` | A critical hit with the coin on Tails, after `On Crit`. |
| `On Crit Kill` | A critical hit that kills, after `On Kill`. |
| `On Crit Kill Against Enemy` | A critical hit that kills an enemy, after `On Crit Kill`. |
| `Current Coin Attack End` | After each coin has hit all its targets. |
| `Heads Attack End` | After the hits of each coin that lands Heads. |
| `Tails Attack End` | After the hits of each coin that lands Tails. |
| `On Evade` | When an Evade dodges a coin. |
| `On Assist Defense` | When the unit helps an ally with [Assist Defense](AssistDefense): on the skill it helps with, its passives, custom statuses and granted triggers, with the **attacker** as the target. After that skill's `Before Use` and `On Use` (what it gives doesn't count for them), before `Clash Start`. "When activating the Assist Defense effect". |
| `On Assist Attack End` | When an [Assist Attack](AssistAttack) this unit ordered is complete: the ally it gave the status to attacked, its attack ended and it can still act (after any Counters that answered it). On the skill whose end set it off, the unit's passives, custom statuses and granted triggers, with the **enemy attacked** as the target. `trigger status` tells which status it was. Not for `at="combat start"`. "After Exalted Command is complete". |
| `On Assist Attack Fail` | Like `On Assist Attack End`, when the Assist Attack fails: the ally didn't get to attack (it can't act or is not on the field), or it fell or was staggered before finishing. "If the combo Identity is Staggered or defeated before Exalted Command is complete". |
| `On Stagger` | When a hit of the skill staggers its target (or raises its Stagger level: Stagger+, Stagger++), with that target as the target. What the hit's own effects do counts too (Rupture, an [ExtraDamage](ExtraDamage) or a Tremor [Burst](Burst) in its On Hit); hitting a unit that was already staggered does not. After `On Hit`, `Heads Hit` / `Tails Hit`, `Hit after Clash Win` and the `On Crit`s. |

### Stagger and fatal damage

On the unit itself: its passives, custom statuses and granted triggers.

| Trigger | When it fires |
|---|---|
| `When Staggered` | When the unit **itself** is Staggered (or its Stagger level rises), by a hit, by an effect's damage or by a raised threshold; not when a [PreventStagger](PreventStagger) stops it. With the unit that hit it as the target, if a hit did it. It fires right before the log line that carries the `STAGGER` (after the attacker's `On Stagger`), so what it does goes on that line. The value `stagger by damage` says whether damage did it ([Values](Values)). See [RecoverStagger](RecoverStagger). |
| `On Fatal Damage` | When damage (a hit or an effect) is about to leave the unit **itself** at 0 HP, before it is applied. With the attacker as the target, if it is a hit. What it does counts for that damage already: [NullifyDamage](NullifyDamage) nullifies it and [MinimumHP](MinimumHP) leaves the unit at 1 HP. |

### Tremor Burst

Each Tremor Burst ([Burst](Burst)) on a unit that has Tremor, or a variant of it ([Statuses](Statuses#variants)), fires these two triggers, in this order. They run on the passives, custom statuses and granted triggers of each unit. In both, `threshold raised` is how much the Burst raised the Stagger Threshold ([Values](Values)). They fire even if there were no thresholds left to raise (with 0).

| Trigger | When it fires |
|---|---|
| `On Tremor Burst` | When the unit **itself** is bursted, after its threshold goes up. The target is **the unit itself**: an [ExtraDamage](ExtraDamage) or a [Reduce](Reduce) here hits the unit that has it. Each variant's own `On Tremor Burst` runs here too. *"On Tremor Burst, take Wrath damage equal to (Tremor + Burn) / 2"* (Tremor - Scorch). |
| `On Trigger Tremor Burst` | When the unit bursts another one, after that unit's `On Tremor Burst`. The target is the unit bursted. `threshold raised` also counts what its `On Tremor Burst` raised. *"Upon triggering Tremor Burst on an enemy"*. |

A `<Burst/>` inside one of these triggers bursts, but does not fire them again.

### Retreat

See [Retreat](Retreat).

| Trigger | When it fires |
|---|---|
| `On Retreat` | When the unit retreats, at the end of the turn (after `Turn End` and the deaths), before it leaves: its passives, custom statuses and granted triggers. "Upon Retreat". |
| `On Ally Retreat` | When **another** ally retreats, after its `On Retreat`: the other living allies (field and support), with the **retreating ally** as the target. |
| `On Substitute` | At the start of the turn in which the unit enters from the reserve, before `Turn Start`: its passives, custom statuses and granted triggers. Nothing shows in the combat log. "On the turn this unit Substituted or Returned": `<When condition="On Substitute" or="On Return">`. |
| `On Ally Substitute` | At the start of the turn in which **another** ally enters from the reserve: the other allies (field and support), with the **entering ally** as the target. |
| `On Return` | At the start of the turn in which the unit comes back after retreating, before `Turn Start`. Its statuses with `retreat="keep"` are back by then. |
| `On Ally Return` | At the start of the turn in which **another** ally comes back after retreating, with that ally as the target. |

### Discard

See [Discard](Discard). In both, `discarded rank` is the rank (1-3) of the discarded skill.

| Trigger | When it fires |
|---|---|
| `On Discard` | When the unit discards a skill with `<Discard>`, once per card, right then: the Effect of the **discarded** skill ("If this Skill is Discarded", the only thing a discarded skill does), then its passives, custom statuses and granted triggers ("When Discarding a Skill"). No target. Not in a coin. |
| `On Ally Discard` | When **another** ally discards a skill: the passives, custom statuses and granted triggers of the other living allies (field and support), with the **discarding ally** as the target. "When other allies Discard a Skill". Not in a skill or a coin. |

### Field statuses

See [Field](Field). Passives, custom statuses and granted triggers of the other living allies (field and support), with that ally as the target.

| Trigger | When it fires |
|---|---|
| `On Ally Status Damage` | When **another** ally on the field takes HP damage from a status (Bleed, Burn, a custom status...), after the damage. `damage dealt` is that damage, and the condition `trigger status` tells which status it was. What the Shield stops doesn't count. *"When other units among allies take Bleed damage"*. |
| `On Ally Consume` | When **another** ally consumes some of a field status with `<Consume>`. `trigger status` tells which one. *"When other units among allies consume Bloodfeast"*. |

### On Gain

| Trigger | When it fires |
|---|---|
| `On Gain` | When the unit gains a status (more than 0) with a [Gain](Gain) of its **own** skills or coins, right after it: its passives, custom statuses and granted triggers, with no target. Not a Gain of a passive, a status, a granted trigger or an E.G.O, and not the skill or the coin itself, so a `Gain` inside doesn't fire it again. Only in combat (not in `Turn Start`, nor with `next-turn`). `trigger status` tells which status, and `gained potency` / `gained count` how much. |

"When gaining Poise Potency/Count using this unit's own Skills and Coin effects: Gain 1 more of each" (Blade Lineage Mentor Meursault):
```xml
<When condition="On Gain">
    <If condition="trigger status" status="poise" equals="1"><Then>
        <If condition="gained potency" more-than="0"><Then><Gain status="poise" potency="true">1</Gain></Then></If>
        <If condition="gained count" more-than="0"><Then><Gain status="poise" count="true">1</Gain></Then></If>
    </Then></If>
</When>
```
**In game:** When gaining Poise using this unit's own Skills or Coin effects, if it gives Potency, gain 1 Poise and if it gives Count, gain +1 Poise Count

"Give 1 Poise Potency and +1 Count to 2 other Blade Lineage allies that have the least Poise":
```xml
<When condition="On Gain">
    <If condition="trigger status" status="poise" equals="1"><Then>
        <ForEach group="other allies" order="potency:poise" maxOccurs="2">
            <If condition="ally trait" trait="Blade Lineage" equals="1"><Then>
                <Inflict status="poise" potency="true">1</Inflict>
                <Inflict status="poise" count="true">1</Inflict>
            </Then></If>
        </ForEach>
    </Then></If>
</When>
```

## Examples

On a coin:
```xml
<When condition="On Hit">
    <Inflict status="bleed">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict 2 Bleed

Two triggers on one coin, each on its own line:
```xml
<When condition="Heads Hit">
    <Inflict status="sinking">2</Inflict>
</When>
<When condition="Tails Hit">
    <Inflict status="sinking" count="true">1</Inflict>
</When>
```
**In game:**<br>
[Heads Hit] Inflict 2 Sinking<br>
[Tails Hit] Inflict +1 Sinking Count

On a passive, with a limit (Vying Spirit, E.G.O Bodysack):
```xml
<When condition="On Ally Kill" max-times="3">
    <Gain status="attack power up" next-turn="true">1</Gain>
    <Gain status="haste" next-turn="true">1</Gain>
</When>
```
**In game:** On Ally Kill: Gain 1 Attack Power Up next turn and 1 Haste next turn (max 3 times per turn)

Once per battle, on a passive:
```xml
<When condition="Combat Start" max-times="1" limit="per battle">
    <Gain status="protection">3</Gain>
</When>
```
**In game:** Combat Start: Gain 3 Protection (once per battle)

Once per coin, on a coin of an area skill (it would fire once per target hit otherwise):
```xml
<When condition="On Hit" max-times="1" limit="per coin">
    <Heal sp="3"/>
</When>
```
**In game:** [On Hit] Heal 3 SP (once per coin)

Several triggers with `or`, on a passive:
```xml
<When condition="Attack End" or="Ally Attack End" max-times="1">
    <Gain status="poise" count="true">1</Gain>
</When>
```
**In game:** Attack End or Ally Attack End: Gain +1 Poise Count (once per turn)

On a coin, the same reads `[Attack End] or [Ally Attack End] Gain +1 Poise Count (once per skill)`: the default `limit` depends on where it is.

`Always` in a skill's own Effect (For Justice!, LCB Sinner Don Quixote):
```xml
<When condition="Always">
    <If condition="user speed" more-than="9"><Then><CoinPower>2</CoinPower></Then></If>
</When>
```
**In game:** At 10+ Speed, Coin Power +2

`Always` with a `label` (Slay, coin 4, LCB Sinner Rodion):
```xml
<When condition="Always" label="On Hit">
    <If condition="target status" status="bleed" more-than="5">
        <Then><DamageBonus>20</DamageBonus></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has 6+ Bleed, +20% Damage

## Always

`<When condition="Always">` is a permanent effect. It works on passives, on a skill's own Effect and on coins.

- **It is checked again at every check:** when the combat phase starts and **before every roll** of the unit (each clash round, the attack, a Guard or an Evade, and before each coin is tossed). In an attack there is one more check after each coin is tossed and before its hits, so a [DamageBonus](DamageBonus) can depend on `coin heads`, and another one when a coin turns out critical, before that hit's damage (`coin crit`).
- **Before each check, what it did is undone,** and then it runs again. So it **never stacks**, and it stops as soon as its conditions stop holding.
- **Only these are undone:** [DamageBonus](DamageBonus), [DamageTaken](DamageTaken), [CritDamage](CritDamage), [CritDamageTaken](CritDamageTaken), [CritChance](CritChance), the four [Power](Power)s (`CoinPower`, `BasePower`, `FinalPower`, `ClashPower`), [AttackWeight](AttackWeight), [Speed](Speed) (and `MinSpeed`/`MaxSpeed`), [InflictBonus](InflictBonus), [Rival](Rival) and [Grant](Grant). Anything else (a [Gain](Gain), an [Inflict](Inflict)...) loads, but runs again on every check without being undone: don't use it in an `Always`.
- **On a skill**, it only counts while that skill is being used.
- **On a coin**, it only counts while that coin is the current one: from the check before its toss until the end of its hits (on all its targets). Each coin counts on its own: two coins with `+30%` give `+30%` each, never `+60%`.
- **On a passive**, while the passive is active. At Turn End all of them are switched off.
- The check uses the unit's **main target** as the target, not each hit's target.

### label

An `Always` has no trigger tag in its description. With `label`, it gets that tag, like a normal trigger. It is for texts like *"[On Hit] If target has 6+ Bleed, deal +20% damage"*: a `DamageBonus` can't go in an `On Hit`, because that trigger fires **after** the damage.

> [!WARNING]
> It is still an `Always`. The condition is checked before the coin is tossed, against the main target, not hit by hit: in an area skill, every target gets the bonus that the main target allows. And `label="Heads Hit"` would still give the bonus on Tails. Use it only when the `Always` does the same thing.

## Limits: max-times and limit

`max-times="N"` makes the `When` fire at most N times for each unit that has it, until the count goes back to 0. `limit` says when that happens:

| `limit` | The count goes back to 0 | Default |
|---|---|---|
| `per turn` | At the start of each turn. | On passives and custom statuses. |
| `per coin` | At the start of each coin of the attack, for the attacker and its targets. An `On Hit` of an area skill fires once per coin, not once per target; a `Before Getting Hit`, once per coin of the attacker. | |
| `per skill` | Each time a skill is used, for its user and its targets (and at the start of the turn). Two slots with the same skill in one turn each have their own N. | On skills and coins. |
| `per battle` | Never: once for the whole combat. | |

The description ends with `(once per turn)`, `(once per coin)`... with `max-times="1"`, and `(max 3 times per turn)` with more.

## Details

- `condition` is required, and must be written exactly as in the tables (capitals and spaces). A typo fails to load:
  `The 'condition' attribute is invalid - The value 'On Hti' is invalid according to its datatype 'http://bingus/schemas/code:whenEnum' - The Enumeration constraint failed.`
- **Where the effects come from.** When a trigger of a skill fires, it runs, in this order: the coin's `When`s (for the coin triggers), the skill's own Effect, the active passives of its unit, its custom statuses and what was given to it with [Grant](Grant). Unit triggers (`Before Getting Hit`, `On Ally Death`, `On Ally Kill`, `On Ally Status Damage`, `On Ally Consume`, `On Ally Discard`, `On Gain`, `Ally Attack End`, `Enemy Attack End`, `On Tremor Burst`, `On Trigger Tremor Burst`) run only passives, custom statuses and granted triggers; `On Discard`, the discarded skill's own Effect first and then those. Turn triggers (`Turn Start`, `Combat Start`, `Turn End`) run on every living unit on the field and in support, with no target.
- Several `When`s with the same `condition` in one Effect all run, one after the other.
- **What `target` is** depends on the trigger: the unit being hit in the hit triggers, the attacker in `Before Getting Hit` and `Enemy Attack End`, the fallen ally in `On Ally Death`, the dead enemy in `On Ally Kill`, the ally that took the damage or consumed in `On Ally Status Damage` and `On Ally Consume`, the enemy attacked in `On Assist Attack End` and `On Assist Attack Fail`, the discarding ally in `On Ally Discard`, the unit itself in `On Tremor Burst`, the unit bursted in `On Trigger Tremor Burst`. In `Turn Start`, `Combat Start`, `Turn End`, `On Discard` and `On Gain` there is no target: an [Inflict](Inflict) outside a [ForEach](ForEach) does nothing.
- **`max-times` only counts when the `When` did something.** An [If](If) that is false or a [Chance](Chance) that fails does not use up a time, so the limit can be shared between the branches of an `If`.
- `or` takes trigger names separated by `|`, and they share the `max-times` (there is one count for the whole `When`). The description joins the tags: `[Clash Win] or [Clash Lose] or [On Evade] Heal 3 SP`.
- **What fails to load:**
  - `max-times` on an `Always`: `max-times does not work on <When condition="Always">.`
  - `limit` without `max-times`: `limit="per turn" needs max-times="...".`
  - `max-times` below 1: `max-times="0" must be 1 or more.`
  - `label` on a `When` that is not `Always`: `label="Heads Hit" only works on <When condition="Always">, with another trigger as its value.` (also `label="Always"`).
  - `or` with `Always`, in it or in `condition`: `or does not work with Always: an Always is not fired, it is checked.`
  - A name in `or` that is not a trigger: `or="On Hti": 'On Hti' is not a trigger (...)`.
  - A [DamageBonus](DamageBonus) outside an `Always`, a `Clash Win` or a [NextCoin](NextCoin): `<DamageBonus> only works inside <When condition="Always"> (or <Grant condition="Always">), <When condition="Clash Win"> or <NextCoin>. For an on-hit bonus with its tag in the text, use <When condition="Always" label="On Hit">.`
- In a `Clash Win`, a `DamageBonus` counts for all the hits of the skill that won, and goes away when that skill ends: `[Clash Win] Deal +10% damage`.
- `Hit after Clash Lose` and `On Hit without Cracking` load and show in the description, but never fire.

## See also

- [Effects](Effects) · [If](If) · [ForEach](ForEach) · [Grant](Grant) · [DamageBonus](DamageBonus) · [Values](Values) · [Passives](Passives) · [Statuses](Statuses)
