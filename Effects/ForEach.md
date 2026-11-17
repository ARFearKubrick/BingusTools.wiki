# ForEach

`<ForEach>` runs its content once for each unit of a group: *"For up to 2 allies: ..."*, *"For each target: ..."*, *"For the ally with the lowest SP: ..."*. Inside it, the effects go to that unit.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `group` | Yes | Which units it goes through. One of the [groups](#groups) below. |
| `where` | No | Keep only some of them: `min sp`, `max maxhp`, `hp% < 50`, `panic = 0`, `count:bleed < 2`... joined with `and`. |
| `order` | No | The order to go through them: `sp` (lowest first), `-sp` (highest first), or `random`. |
| `maxOccurs` | No | At most this many units. It counts only the units the content **did something to**. A [value](Values): a number (`2`) or an expression (`this a-reson`: "(highest A-Reson.) allies"), worked out every time it runs; below 1, none. |
| `max-times` | No | Each unit can be the unit of the loop (with the content doing something) at most this many times (1 or more) per period of `limit`: "once per ally". |
| `limit` | No | Only with `max-times`: when the count goes back to 0. `per turn` (default), `per coin`, `per skill` or `per battle`, as in [When](When#limits-max-times-and-limit). |

**Content:** the effects to run for each unit, as in a [When](When). Inside it, the unit of the loop is `ally` (or `selected`) in [values](Values) and conditions.

**`<Else>`** (optional, last, after the effects): runs **once** if the effects did nothing to any unit: there were none, or the [If](If) inside was false for all of them (the same thing `maxOccurs` counts; with `max-times`, a unit that used up its times counts as "nothing done"). It runs with the scope from outside the loop: nested in another ForEach, its unit is that outer loop's unit (a [Heal](Heal) goes to it). It reads *"...; if there is none, ..."*, or, after a list of `If` branches, one more line: *"• Otherwise, ..."*.

### Groups

| `group` | The units |
|---|---|
| `targets` | The targets of the skill or the trigger. |
| `ally targets` | The targets that are allies of this unit. |
| `enemy targets` | The targets that are enemies of this unit. |
| `all allies` | The living allies on the field, **this unit included**. |
| `other allies` | The living allies on the field, **without** this unit (in a [Grant](Grant), without the unit that granted it). |
| `right ally` | The ally right after this unit in this turn's dashboard order (alive, on the field): units that can act first, then fastest first, then deployment order. None if this unit is the last. *"For the ally on its immediate right (on the Dashboard): ..."* |
| `all enemies` | The living enemies on the field. |
| `attacked` | The units hit by the attack being resolved (at least one hit not evaded), in the order they were hit, **alive or dead**. Empty outside an attack and its Attack End triggers (`Ally Attack End` and `Enemy Attack End` included). |
| `other attacked` | Like `attacked`, without this unit ("another ally"). |
| `main target` | The main target of the skill being used, if it is alive. Empty outside a skill. |
| `sub-targets` | The other targets of the skill being used (the extra ones from Attack Weight; with Unfocused, all of the skill's targets), the living ones. Empty outside a skill. |

### where

- `min <stat>` / `max <stat>`: only the units with the lowest / highest value. On a tie, all of them.
- `<stat> < N`, `<stat> > N`, `<stat> = N`: only the units below, above or exactly at N.
- Join several with `and`. **The comparisons always go first**, wherever you write them: `hp% < 50 and min hp` is "the one with the least HP among those below 50%".
- `panic = 0` reads "not in Panic" and `staggered = 0` reads "not Staggered", right after the unit: *"For the other ally not Staggered and not in Panic ..."*.

### order

- `<stat>`: from lowest to highest (`sp`). `-<stat>`: from highest to lowest (`-sp`). On a tie, by deployment order.
- `random`: a random order, drawn again each time it runs.
- Without `order`: dashboard order, fastest first (and, at the same Speed, by deployment order).

Stats for `where` and `order`: `hp`, `hp%`, `maxhp`, `hp-prev`, `hp-lost-last`, `sp`, `sp-prev`, `speed`, `negatives`, `shield`, `staggered`, `panic`, `reson`, `a-reson`, `attack-damage`, `retreats`, `away-turns` and `targeting` (how many Skills of other units target it this turn). See [Values](Values#stats) for what each one is.

**Statuses:** `count:<status>` and `potency:<status>` are the Count or the Potency of that status on the unit (0 if it doesn't have it). The status name can have spaces. In the description the status shows by its name:

| Written | Reads |
|---|---|
| `order="count:unrelenting storm"` | the lowest Unrelenting Storm |
| `where="count:unrelenting storm < 2"` | with less than 2 Unrelenting Storm |
| `order="-count:assist defense"` | prioritizes targets that have Assist Defense |

The steps are always: `group` → `where` → `order` → `maxOccurs`. So `order="sp" maxOccurs="2"` is "the 2 allies with the lowest SP", which `where="min sp"` can't do (it only keeps the ones tied at the lowest).

## Examples

On a passive (Information Relay, LCB Sinner Yi Sang):
```xml
<When condition="Combat Start">
    <ForEach group="all allies" maxOccurs="2">
        <If condition="ally speed" less-than="this speed">
            <Then><Inflict status="damage up">1</Inflict></Then>
        </If>
    </ForEach>
</When>
```
**In game:** Combat Start: For up to 2 allies: if their Speed is lower than this unit's, give 1 Damage Up

With `where` (Information Neutralization, LCB Sinner Yi Sang):
```xml
<When condition="Turn End">
    <ForEach group="all allies" where="min sp" maxOccurs="1">
        <If condition="ally sp" less-than="ally sp-prev">
            <Then><Heal sp="10"/></Then>
        </If>
    </ForEach>
</When>
```
**In game:** Turn End: For 1 ally with the lowest SP: if their SP is lower than at the start of the turn, heal 10 SP

Two conditions in `where`, on a passive:
```xml
<When condition="Turn End">
    <ForEach group="all allies" where="hp% < 50 and min hp" maxOccurs="1">
        <Heal hp="10"/>
    </ForEach>
</When>
```
**In game:** Turn End: For 1 ally with the lowest HP and less than 50% HP: heal 10 HP

With `order`, on a coin (E.G.O Representation Emitter):
```xml
<When condition="Attack End">
    <ForEach group="all allies" order="sp" maxOccurs="4">
        <Heal sp="12"/>
    </ForEach>
</When>
```
**In game:** [Attack End] For the 4 allies with the lowest SP: heal 12 SP

`where` and `order` together, on a passive (Ripple, E.G.O Land of Illusion):
```xml
<When condition="Combat Start">
    <ForEach group="all allies" where="panic = 0" order="sp" maxOccurs="1">
        <Heal sp="this a-reson"/>
    </ForEach>
</When>
```
**In game:** Combat Start: For the ally not in Panic with the lowest SP: heal SP by (this unit's highest A-Reson.)

Highest first, on a passive:
```xml
<When condition="Turn End">
    <ForEach group="all allies" order="-hp" maxOccurs="1">
        <Inflict status="protection">2</Inflict>
    </ForEach>
</When>
```
**In game:** Turn End: For the ally with the highest HP: give 2 Protection

A random ally, on a coin (E.G.O To Pathos Mathos):
```xml
<When condition="On Kill">
    <ForEach group="other allies" order="random" maxOccurs="1">
        <Inflict status="damage up">1</Inflict>
    </ForEach>
</When>
```
**In game:** [On Kill] For a random other ally: give 1 Damage Up

Every target, in a skill's own Effect:
```xml
<When condition="On Use">
    <ForEach group="targets">
        <Inflict status="sinking">2</Inflict>
    </ForEach>
</When>
```
**In game:** [On Use] For each target: inflict 2 Sinking

Once per ally, on a passive:
```xml
<When condition="Enemy Attack End">
    <ForEach group="other attacked" maxOccurs="1" max-times="1">
        <If condition="ally attack-damage" more-than="0">
            <Then><Heal hp="5"/></Then>
        </If>
    </ForEach>
</When>
```
**In game:** Enemy Attack End: For up to 1 other attacked ally (once per ally): if they took damage from the attack, heal 5 HP

Less damage to sub-targets, in a skill's own Effect:
```xml
<When condition="Always">
    <ForEach group="sub-targets">
        <DamageBonus>-50</DamageBonus>
    </ForEach>
</When>
```
**In game:** Deal -50% damage against sub-targets

The ally on the right, on a skill (Pursue Them to the End!, The Pequod Captain Ishmael):
```xml
<When condition="On Use">
    <ForEach group="right ally">
        <Chance percent="highest resonance * 20"><Inflict status="assist attack">1</Inflict></Chance>
    </ForEach>
</When>
```
**In game:** [On Use] For the ally on its immediate right (on the Dashboard): every Reson. of the highest Reson. adds 20% chance to give 1 Assist Attack

A status in `where` and `order`, and an `<Else>` when there is nobody (Answer Me, Heishou Packs, The Lord of Hongyuan Hong Lu; see [Assist Attack](AssistAttack)):
```xml
<When condition="Attack End" max-times="1" limit="per turn">
    <ForEach group="other allies" where="staggered = 0 and panic = 0 and count:unrelenting storm &lt; 2" order="count:unrelenting storm" maxOccurs="1">
        <If condition="ally trait" trait="Heishou Pack" equals="1">
            <Then>
                <Inflict status="unrelenting storm">1</Inflict>
                <Inflict status="exalted command">1</Inflict>
            </Then>
        </If>
        <Else><Use skill="Lonesome Stand: Sacrifice to Claim The Garden" targets="target"/></Else>
    </ForEach>
</When>
```
**In game:** [Attack End] For the other ally not Staggered and not in Panic with less than 2 Unrelenting Storm and the lowest Unrelenting Storm: if they are Heishou Pack, give 1 Unrelenting Storm and 1 Exalted Command; if there is none, use 'Lonesome Stand: Sacrifice to Claim The Garden' as an Unopposed Attack against the target (once per turn)

An `<Else>` in a nested ForEach, after a list of `If` branches (The Heishou Lord, The Lord of Hongyuan Hong Lu). `max-times` counts per unit: each Heishou or Jia gets the first branches twice per combat, then the `<Else>`. The outer ForEach gives the `<Else>` a unit to heal:
```xml
<When condition="On Ally Substitute" or="On Ally Return">
    <ForEach group="targets">
        <ForEach group="targets" max-times="2" limit="per battle">
            <If condition="ally trait" trait="Heishou Pack" equals="1">
                <Then><Heal sp="20"/><Inflict status="heishou command s3">1</Inflict></Then>
                <ElseIf condition="ally trait" trait="Jia Family" equals="1">
                    <Then><Heal sp="20"/><Inflict status="heishou command s3">1</Inflict></Then>
                </ElseIf>
            </If>
            <Else><Heal sp="10"/><Inflict status="heishou command">1</Inflict></Else>
        </ForEach>
    </ForEach>
</When>
```
**In game:**<br>
On Ally Substitute or On Ally Return: For each target: for each target (max 2 times per target):<br>
• If they are Heishou Pack, heal 20 SP and inflict 1 The Heishou Lord<br>
• Else, if they are Jia Family, heal 20 SP and inflict 1 The Heishou Lord<br>
• Otherwise, heal 10 SP and inflict 1 The Heishou Lord

A number of units worked out in battle: "Apply 1 Poise to (highest A-Reson.) other Blade Lineage allies, slowest first":
```xml
<When condition="Combat Start">
    <ForEach group="other allies" order="speed" maxOccurs="this a-reson">
        <If condition="ally trait" trait="Blade Lineage" equals="1">
            <Then><Inflict status="poise">1</Inflict></Then>
        </If>
    </ForEach>
</When>
```
**In game:** Combat Start: For the (this unit's highest A-Reson.) other allies with the lowest Speed: if they are Blade Lineage, give 1 Poise

A cap ("2 times max") goes in an `If`/`Else` around it: values have no `min`.

## Details

- **Who is who inside a ForEach:**
  - `ally` and `selected` are the unit of the loop (the same thing, two names).
  - `this` and `user` are still the owner of the effect.
  - `target` is still the target of the trigger, not the unit of the loop.
- **Where each effect goes:** [Inflict](Inflict), [Reduce](Reduce), [Heal](Heal), [ExtraDamage](ExtraDamage), [Activate](Activate) and [Burst](Burst) go to the unit of the loop. [Gain](Gain) always goes to the owner: `For each attacked enemy: ... gain 2 Poise` gives the Poise to this unit. [Grant](Grant) gives the trigger to the unit of the loop. The [Power](Power)s and [AttackWeight](AttackWeight) still go to the skill in use.
- **"give" instead of "inflict".** An [Inflict](Inflict) inside a ForEach of allies (`all allies`, `other allies`, `right ally`, `ally targets`) reads **give** in the description: `For each ally: give 1 Protection`. With the other groups it reads **inflict**.
- **`maxOccurs` counts only the units the content did something to.** If an [If](If) inside is false (or a [Chance](Chance) fails) for a unit, it doesn't count and the loop goes on to the next one. With `order="random" maxOccurs="1"`, if the content does nothing to the drawn unit, it tries the next one.
- **`max-times`** is counted by the owner of the effect, per unit and per ForEach. The default `limit` is always `per turn`.
- `attacked` keeps the units that died: "killed" is `<If condition="ally hp" equals="0">`.
- In `Always`, `<ForEach group="sub-targets">` with only a [DamageBonus](DamageBonus) inside is a bonus **against** those units.
- In the editor you can type `<` and `>` in `where` as they are (`where="hp% < 50"`). In a hand-written XML file they must be `&lt;` and `&gt;`.
- **What fails to load:**
  - `order="random"` in an `Always`: `order="random" does not work inside an Always: it would pick again on every check.`
  - `max-times` in an `Always`: `<ForEach max-times> does not work inside an Always: it is checked again and again.`
  - `limit` without `max-times`: `<ForEach limit="per battle"> needs max-times="...".`
  - A stat that doesn't exist in `order`: `order="spd": use a stat (hp, hp%, maxhp, hp-prev, hp-lost-last, sp, sp-prev, speed, negatives, shield, staggered, panic, reson, a-reson, attack-damage, retreats, away-turns, targeting, count:<status>, potency:<status>), with a - before it for the highest first ("-sp"), or "random".`
  - A status name alone (or anything that is not a stat) in `where`: `Unknown stat 'bleed': use hp, hp%, maxhp, ...`. To filter by a status, write `count:bleed` or `potency:bleed`, or use an [If](If) inside: `<If condition="ally status" status="bleed" more-than="0">`.
  - `count:` or `potency:` with no status after it: the same errors.

## See also

- [Effects](Effects) · [If](If) · [Grant](Grant) · [Values](Values) · [Inflict](Inflict) · [Gain](Gain) · [Heal](Heal) · [Coin-Targeting](Coin-Targeting) · [Assist Attack](AssistAttack)
