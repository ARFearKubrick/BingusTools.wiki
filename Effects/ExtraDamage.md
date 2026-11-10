# ExtraDamage

Deals a fixed amount of extra damage to the target, on top of the hit. It is not a hit itself.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `type` | No | Attack type of the damage: `slash`, `pierce` or `blunt`. The target's resistance to it changes the damage. |
| `sin` | No | Sin of the damage: `wrath`, `lust`, `sloth`, `gluttony`, `gloom`, `pride` or `envy`. The target's resistance to it changes the damage. |
| `max` | No | The amount never goes above this number. |

**Content:** the damage, a [value](Values): a number (`3`) or an expression (`damage dealt * 20 / 100`). Required. There is no `value` attribute: write it as content.

## Examples

Pure damage, on a coin:
```xml
<When condition="On Hit">
    <ExtraDamage>3</ExtraDamage>
</When>
```
**In game:** [On Hit] Deal 3 extra damage

With a type and a sin:
```xml
<When condition="Heads Hit">
    <ExtraDamage type="slash" sin="wrath">5</ExtraDamage>
</When>
```
**In game:** [Heads Hit] Deal 5 extra Wrath Slash damage

A share of the hit's damage:
```xml
<When condition="On Hit">
    <ExtraDamage type="pierce">damage dealt * 20 / 100</ExtraDamage>
</When>
```
**In game:** [On Hit] Deal 20% of damage dealt as extra Pierce damage

With a cap:
```xml
<When condition="On Hit">
    <ExtraDamage max="10">target bleed * 2</ExtraDamage>
</When>
```
**In game:** [On Hit] Deal (Bleed on target * 2) extra damage (max 10)

From a passive, with a [ForEach](ForEach):
```xml
<When condition="Turn End">
    <ForEach group="all enemies" maxOccurs="1" where="min hp">
        <ExtraDamage>5</ExtraDamage>
    </ForEach>
</When>
```
**In game:** Turn End: For 1 enemy with the lowest HP: deal 5 extra damage

## Details

- **Who takes it:** the unit of the [ForEach](ForEach), if there is one. If not, the targets (in an On Hit, the unit that was hit). A trigger with no targets (a passive's `Turn End`, `Turn Start`...) needs a `ForEach`, or it does nothing.
- **Pure or typed:**
  - Without `type` or `sin`, it is **pure**: exactly the amount.
  - With `type`, `sin` or both, the target's resistances change it, as they do with a hit: more against Weak or Fatal, less against Endured or Ineffective.
  - **Nothing else changes it:** no Offense Level, no Critical, no clash count, no Damage Up, Fragile, [DamageBonus](DamageBonus) or [DamageTaken](DamageTaken). (`damage dealt` already includes all of those.)
  - The result is rounded down.
- **Shield first.** Like all damage, the Shield takes it first.
- **Not a hit:**
  - it does not trigger On Hit (or any other hit trigger);
  - it does not spend the target's Sinking or Rupture;
  - it does not change `damage dealt`.
- **It can Stagger** (not a target that still had Shield). Done from an On Hit, it counts for that hit's `On Stagger`.
- **Fails to load:**
  - no amount: `<ExtraDamage> has no amount: write it as content or in value="...".` (the message mentions `value`, but `<ExtraDamage>` doesn't have it: write the amount as content.)
  - an unknown type (`type="fire"`): `The 'type' attribute is invalid - The value 'fire' is invalid according to its datatype 'http://bingus/schemas/code:attacktype' - The Enumeration constraint failed.`

## See also

- [Effects](Effects) · [Values](Values) · [ForEach](ForEach) · [Heal](Heal) · [DamageBonus](DamageBonus) · [Activate](Activate) · [Burst](Burst)
