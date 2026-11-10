# Heal

Heals HP, SP or both. With a negative amount it does the opposite: the unit takes damage or loses SP.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `hp` | No | HP to heal, a [value](Values): a number (`5`, `-5`) or an expression (`damage dealt * 30 / 100`). |
| `sp` | No | SP to heal, a [value](Values), like `hp`. |

It has no content: `<Heal hp="5"/>`. Write `hp`, `sp` or both. Without either, it loads but does nothing.

## Examples

On a coin (Chop Up, LCB Sinner Gregor):
```xml
<When condition="Heads Hit">
    <Heal hp="damage dealt * 30 / 100"/>
</When>
```
**In game:** [Heads Hit] Heal by 30% of damage dealt

In a passive (Entertainment, LCB Sinner Hong Lu):
```xml
<When condition="Turn End">
    <Heal sp="6"/>
</When>
```
**In game:** Turn End: Heal 6 SP

Both at once:
```xml
<When condition="On Hit">
    <Heal hp="4" sp="4"/>
</When>
```
**In game:** [On Hit] Heal 4 HP and 4 SP

Negative amounts, on a skill:
```xml
<When condition="On Use">
    <Heal sp="-5"/>
</When>
```
**In game:** [On Use] Lose 5 SP

```xml
<When condition="On Hit">
    <Heal hp="-3"/>
</When>
```
**In game** (on a coin): [On Hit] Take 3 damage

Mixed signs:
```xml
<When condition="On Hit">
    <Heal hp="5" sp="-3"/>
</When>
```
**In game:** [On Hit] Heal 5 HP and lose 3 SP

Another unit, with a [ForEach](ForEach) (Gene Code G-0, LCB Sinner Gregor, a support passive):
```xml
<When condition="Combat Start">
    <ForEach group="all allies" maxOccurs="1" where="min hp">
        <Heal hp="5"/>
    </ForEach>
</When>
```
**In game:** Combat Start: For 1 ally with the lowest HP: heal 5 HP

The targets lose SP:
```xml
<When condition="On Hit">
    <ForEach group="targets">
        <Heal sp="-5"/>
    </ForEach>
</When>
```
**In game:** [On Hit] For each target: lose 5 SP

## Details

- **Who is healed:** the unit of the [ForEach](ForEach), if there is one. If not, the owner of the effect (inside a [Grant](Grant), the unit that has the granted trigger). Never the target on its own: `<Heal sp="target sp / 2"/>` heals **you**, by half the target's SP. To heal or hurt the targets, wrap it in `<ForEach group="targets">`.
- **Limits:** HP never goes above Max HP. SP stays between -45 and 45.
- **`damage dealt`** is the damage of the current hit. `damage dealt * 30 / 100` reads "Heal by 30% of damage dealt". Other expressions read as they are, with "(rounded down)" when there is a division: `sp="target sp / 2"` reads "Heal SP by (the target's SP / 2) (rounded down)".
- **Negative HP is damage from an effect**, not a hit:
  - the Shield takes it first;
  - it counts as HP lost (for `hp-lost-last` next turn);
  - it can leave the unit Staggered (not while it has Shield);
  - it does not trigger On Hit and does not spend Sinking or Rupture.
- **Negative SP** can go down to -45 (Panic).
- The text says "Take N damage" and "Lose N SP" only with a plain negative number. A negative expression still reads "Heal ...".
- **A typo in a stat is not an error.** `hp="this spd"` loads, but `spd` is read as a status called "spd" (worth 0): "Heal by (Spd on self)". Check the description.

## See also

- [Effects](Effects) · [Values](Values) · [ForEach](ForEach) · [Grant](Grant) · [ExtraDamage](ExtraDamage) · [Passives](Passives)
