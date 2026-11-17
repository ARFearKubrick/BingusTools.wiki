# If

`<If>` runs its `<Then>` only when a condition holds, and optionally an `<ElseIf>` or an `<Else>` when it doesn't: *"If the target has less than 0 SP, ..."*.

## Syntax

```xml
<If condition="..." more-than="...">
    <Then>...</Then>
    <ElseIf condition="..." less-than="...">
        <Then>...</Then>
        <Else>...</Else>
    </ElseIf>
</If>
```

| Attribute | Required | Meaning |
|---|---|---|
| `condition` | Yes | The left side of the comparison: what is checked (`target sp`, `user hp%`, `target status`, `clash won`...). One of the values of the [condition table](Values#condition-values). |
| `value` | With `value` | With `condition="value"`: the [value](Values) to compare, any expression (`this poise + target tremor`, `target tremor * target tremor count`). See [below](#any-value-conditionvalue). |
| `more-than` | No | True if `condition` is greater than this [value](Values): a number (`9`) or an expression (`this maxhp`, `this hp / 2`, `this poise + this poise count`). |
| `less-than` | No | True if `condition` is lower than this [value](Values). |
| `equals` | No | True if `condition` is exactly this whole number. Yes/no conditions are 1 or 0: `equals="1"` is "yes", `equals="0"` is "no". |
| `status` | With `... status` | With `condition="target status"`, `user status` or `ally status`: the status ids to add up, separated by `+` (`bleed`, `burn+sinking`). |
| `count` | No | `true`: with `... status`, compare the Count instead of the Potency. |
| `trait` | With `... trait` | With `condition="target trait"`, `user trait` or `ally trait`: the `<Trait>` to look for, not case-sensitive (`The Middle`). With `team trait`, `alive trait` or `defeated trait`: the `<Trait>` to count (`Blade Lineage`). |
| `identity` | With `team identity` or `ally identity` | The name of the Identity to look for, not case-sensitive (`LCB Sinner Faust`): on this unit's team (`team identity`), or as the unit of the [ForEach](ForEach) (`ally identity`). |
| `is` | No | A comparison in words: the lowest or highest of a group, an Absolute Resonance, or a win-rate word (see below). |

You need **at least one** of `more-than`, `less-than`, `equals` and `is`. With several, **all** of them must hold.

**Content:**

- `<Then>` (required): the effects that run when the condition holds.
- `<ElseIf>` (optional): another `If`, with the same attributes and its own `<Then>`, `<ElseIf>` and `<Else>`, checked only when this one is false.
- `<Else>` (optional): the effects that run when nothing above holds.

They go in that order: `<Then>`, then `<ElseIf>`, then `<Else>`.

> [!WARNING]
> With an `<ElseIf>`, the `<Else>` that counts is the one **inside the last `<ElseIf>`** of the chain. An `<Else>` written next to the `<ElseIf>` (directly in the first `<If>`) is ignored, without any error: it neither runs nor shows in the description.

### Values of `is`

| `is` | True when | Works with |
|---|---|---|
| `min all` / `max all` | The unit has the lowest / highest value of that stat among **all units** in combat. | A unit stat (`user speed`, `ally sp`...) |
| `min allies` / `max allies` | The lowest / highest among **its allies**. | A unit stat |
| `min targets` / `max targets` | The lowest / highest among **the targets**. | A unit stat |
| `absolute` | The highest Resonance is an Absolute Resonance. | Only `highest resonance` |
| `hopeless` | The clash win rate is Hopeless (below 10%). | Only `win rate` |
| `struggling` | Struggling (10% to below 40%). | Only `win rate` |
| `neutral` | Neutral (40% to 60%). | Only `win rate` |
| `favored` | Favored (above 60% up to 90%). | Only `win rate` |
| `dominating` | Dominating (above 90%). | Only `win rate` |
| `struggling or above` / `neutral or above` / `favored or above` | That word or a better one. | Only `win rate` |
| `struggling or below` / `neutral or below` / `favored or below` | That word or a worse one. | Only `win rate` |

### Any value: `condition="value"`

The left side can be any [value](Values), written in `value="..."`: two statuses of different units, the Potency times the Count of one status, a division... Without `value`, with `is`, or with `value` on another condition, it fails to load.

| XML | In game |
|---|---|
| `<If condition="value" value="this poise + target tremor" more-than="5">` with only a `<Then>` | At 6+ (Poise on self + Tremor on target), ... |
| `less-than="10"`, `equals="3"`, a `more-than` that is not a number, or with an `<Else>` | If (Tremor on target x Tremor Count on target) is less than 10, ... / is exactly 3 / is higher than (...) |

## Examples

On a coin (Enjamb, coin 3, LCB Sinner Yi Sang):
```xml
<When condition="On Hit">
    <If condition="target sp" less-than="0">
        <Then><Inflict status="fragile" next-turn="true">1</Inflict></Then>
    </If>
</When>
```
**In game:** [On Hit] If the target has less than 0 SP, inflict 1 Fragile next turn

With `<Else>`:
```xml
<When condition="On Hit">
    <If condition="target hp%" less-than="50">
        <Then><Inflict status="bleed">3</Inflict></Then>
        <Else><Inflict status="bleed">1</Inflict></Else>
    </If>
</When>
```
**In game:** [On Hit] If the target has less than 50% HP, inflict 3 Bleed; otherwise, inflict 1 Bleed

With `<ElseIf>` and `<Else>` (the `<Else>` goes inside the last `<ElseIf>`):
```xml
<When condition="On Hit">
    <If condition="target sp" less-than="0">
        <Then><Inflict status="fragile">2</Inflict></Then>
        <ElseIf condition="target sp" less-than="10">
            <Then><Inflict status="fragile">1</Inflict></Then>
            <Else><Inflict status="sinking">1</Inflict></Else>
        </ElseIf>
    </If>
</When>
```
**In game:**<br>
[On Hit]<br>
• If the target has less than 0 SP, inflict 2 Fragile<br>
• Else, if the target has less than 10 SP, inflict 1 Fragile<br>
• Otherwise, inflict 1 Sinking

Win-rate words, on a passive (Compulsion, E.G.O Snagharpoon):
```xml
<When condition="Clash Start">
    <If condition="win rate" is="favored or above">
        <Then><ClashPower>2</ClashPower></Then>
        <ElseIf condition="win rate" is="struggling or below">
            <Then><ClashPower>-2</ClashPower></Then>
        </ElseIf>
    </If>
</When>
```
**In game:**<br>
Clash Start:<br>
• If win rate is Favored or above, Clash Power +2<br>
• Else, if win rate is Struggling or below, Clash Power -2

Statuses added up:
```xml
<When condition="On Hit">
    <If condition="target status" status="burn+sinking" more-than="9">
        <Then><Inflict status="burn">2</Inflict></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has 10+ (Burn + Sinking), inflict 2 Burn

"Has the status at all" is `more-than="0"`:
```xml
<When condition="On Hit">
    <If condition="target status" status="bleed" more-than="0">
        <Then><Heal hp="3"/></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has Bleed, heal 3 HP

"Doesn't have it" is `equals="0"` (Dawn Office Fixer Faust):
```xml
<When condition="On Hit">
    <If condition="target status" status="tremor - scorch" equals="0">
        <Then><Convert into="tremor - scorch"/></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has no Tremor - Scorch, trigger Amplitude Conversion into Tremor - Scorch

The Count of a status:
```xml
<When condition="Coin Start">
    <If condition="user status" status="poise" count="true" more-than="4">
        <Then><CoinPower>1</CoinPower></Then>
    </If>
</When>
```
**In game:** [Coin Start] If this unit has 5+ Poise Count, Coin Power +1

Against another value, on a passive (Ressentiment, LCB Sinner Heathcliff):
```xml
<When condition="Always">
    <If condition="target maxhp" more-than="this maxhp">
        <Then><DamageBonus>10</DamageBonus></Then>
    </If>
</When>
```
**In game:** If the target's Max HP is higher than this unit's, deal +10% damage

A yes/no value with `equals`, on a passive:
```xml
<When condition="Turn Start">
    <If condition="user hp-lost-last" equals="0">
        <Then><Gain status="poise">2</Gain></Then>
    </If>
</When>
```
**In game:** Turn Start: If this unit took no damage last turn, gain 2 Poise

Two comparisons (both must hold):
```xml
<When condition="On Hit">
    <If condition="target hp%" more-than="20" less-than="50">
        <Then><Inflict status="bleed">2</Inflict></Then>
    </If>
</When>
```
**In game:** [On Hit] If the target has less than 50% HP and the target has 21%+ HP, inflict 2 Bleed

The lowest of a group, on a passive:
```xml
<When condition="Turn End">
    <If condition="user sp" is="min allies">
        <Then><Heal sp="10"/></Then>
    </If>
</When>
```
**In game:** Turn End: If this unit's SP is the lowest among allies, heal 10 SP

Absolute Resonance, on a passive:
```xml
<When condition="Combat Start">
    <If condition="highest resonance" is="absolute">
        <Then><Gain status="poise">3</Gain></Then>
    </If>
</When>
```
**In game:** Combat Start: If the highest Resonance is Absolute, gain 3 Poise

A trait, inside a [ForEach](ForEach), on a passive:
```xml
<When condition="Combat Start">
    <ForEach group="other allies">
        <If condition="ally trait" trait="The Middle" equals="1">
            <Then><Inflict status="damage up">1</Inflict></Then>
        </If>
    </ForEach>
</When>
```
**In game:** Combat Start: For each other ally: if they are The Middle, give 1 Damage Up

An Identity, inside a [ForEach](ForEach) (Full-Stop Office Rep Hong Lu). With `other allies` (the allies alive on the field) it means "If Full-Stop Office Fixer Heathcliff is on the field":
```xml
<When condition="On Use">
    <ForEach group="other allies" maxOccurs="1">
        <If condition="ally identity" identity="Full-Stop Office Fixer Heathcliff" equals="1">
            <Then><Chance percent="highest resonance * 25"><Inflict status="target spotted">1</Inflict></Chance></Then>
        </If>
    </ForEach>
</When>
```
**In game:** [On Use] For up to 1 other ally: if they are Full-Stop Office Fixer Heathcliff, every Reson. of the highest Reson. adds 25% chance to give 1 Target Spotted

An Identity on the team, on a passive:
```xml
<When condition="Combat Start">
    <If condition="team identity" identity="LCB Sinner Faust" equals="1">
        <Then><Gain status="protection">2</Gain></Then>
    </If>
</When>
```
**In game:** Combat Start: If LCB Sinner Faust is either defeated or participating in the Encounter, gain 2 Protection

How many allies have a trait (In Memoriam, Blade Lineage Mentor Meursault):
```xml
<When condition="Combat Start">
    <If condition="defeated trait" trait="Blade Lineage" more-than="2">
        <Then><Gain status="remembrance">1</Gain></Then>
    </If>
</When>
```
**In game:** Combat Start: If 3+ other Blade Lineage allies have been defeated, gain 1 Remembrance

Two statuses of different units (High-speed Stabbing, Wedge Office Rep Outis):
```xml
<When condition="On Use">
    <If condition="value" value="this poise + target tremor" more-than="5">
        <Then><CoinPower>1</CoinPower></Then>
    </If>
</When>
```
**In game:** [On Use] At 6+ (Poise on self + Tremor on target), Coin Power +1

The Potency times the Count of one status:
```xml
<When condition="On Use">
    <If condition="value" value="target tremor * target tremor count" less-than="10">
        <Then><CoinPower>1</CoinPower></Then>
    </If>
</When>
```
**In game:** [On Use] If (Tremor on target x Tremor Count on target) is less than 10, Coin Power +1

## Details

- **`more-than` with a number reads as "N+1 or more"**, like in the game: `more-than="9"` is "10+". For "N or more", write N-1.
- `more-than` and `less-than` take any [value](Values), also expressions (`this hp / 2`, `user hp-prev`). `equals` takes only a whole number.
- **`condition` is one value from a fixed list** (the [condition table](Values#condition-values)): no arithmetic, and the unit is `user`, not `this`. `user sp-prev` and `user hp-prev` don't exist as a `condition`; use them on the other side: `<If condition="user hp" less-than="user hp-prev">` ("this unit's HP is lower than at the start of the turn").
- **A status without `count`** compares its Potency, except a status that only shows a Count (Haste, Protection, Damage Up, or a custom status with `display="count"`): then it is already its Count.
- **Inside a [ForEach](ForEach)**, `ally` is the unit of the loop: `<If condition="ally hp%" less-than="50">`.
- If the unit in the condition doesn't exist (`target` in a `Turn End`, `ally` outside a `ForEach`), the comparison is false.
- **`win rate`** is the clash win rate the player sees on the card, from 0 to 100, calculated once when the clash starts (no passives or effects). Outside a clash it is 0 and none of the words hold.
- An `If` that is false counts as "did nothing": it doesn't use up a `max-times` of its [When](When) and doesn't count for the `maxOccurs` of a [ForEach](ForEach).
- In the editor you can type `<` and `>` inside attribute values as they are. In a hand-written XML file they must be `&lt;` and `&gt;`.
- **What fails to load:**
  - No comparison: `<If condition="target sp"> has nothing to compare against: set more-than, less-than, equals or is.`
  - `... status` without `status`: `<If condition="target status"> needs status="..." with the statuses to add up, e.g. status="burn+sinking".`
  - `... trait` without `trait`: `<If condition="user trait"> needs trait="...": the trait it looks for, e.g. trait="The Middle".` (the same for `team identity` without `identity`, and for `team trait`, `alive trait` and `defeated trait` without `trait`: `<If condition="team trait"> needs trait="...": the trait it counts, e.g. trait="Blade Lineage".`). `ally identity` without `identity`: `<If condition="ally identity"> needs identity="...": the name of the identity.`
  - A win-rate word with another condition: `is="favored" only works with condition="win rate".`
  - `absolute` with another condition: `is="absolute" only works with condition="highest resonance".`
  - `min`/`max` with `highest resonance`: `is="max allies" does not apply to highest resonance: use is="absolute".`
  - `min`/`max` with a battle value: `is="max all" does not apply to turn: it is not about a unit.`
  - A `condition` that is not in the list: `The 'condition' attribute is invalid - The value 'user sp-prev' is invalid according to its datatype 'http://bingus/schemas/code:conditions' - The Enumeration constraint failed.`

## See also

- [Effects](Effects) · [Values](Values) · [When](When) · [ForEach](ForEach) · [Chance](Chance) · [DamageBonus](DamageBonus) · [Power](Power)
