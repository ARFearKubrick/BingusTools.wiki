# Reduce

Takes Potency or Count away from a status of the target. It never goes below 0, and if the reduced number reaches 0, the status goes away.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The status id, in lowercase: `tremor`, `sinking`, `haste`... Only one. |
| `potency` | No | `true`: reduces the Potency. |
| `count` | No | `true`: reduces the Count. |
| `value` | No | The amount, if you don't write it as content. If both are there, `value` wins. |
| `max` | No | The amount never goes above this number. |

**Content:** the amount, a [value](Values): a number (`2`) or an expression (`target bleed`). You need either the content or `value`.

`random` and `next-turn` are not allowed (see Details). `turns` is accepted but does nothing.

## Examples

On a coin:
```xml
<When condition="On Hit">
    <Reduce status="tremor" count="true">2</Reduce>
</When>
```
**In game:** [On Hit] Reduce Tremor Count by 2

Without `count`, on a status that shows both numbers:
```xml
<When condition="On Hit">
    <Reduce status="sinking">2</Reduce>
</When>
```
**In game:** [On Hit] Reduce Sinking Potency by 2

On a status that only shows Count:
```xml
<When condition="On Hit">
    <Reduce status="haste">1</Reduce>
</When>
```
**In game:** [On Hit] Reduce Haste by 1

A calculated amount, with a cap:
```xml
<When condition="On Hit">
    <Reduce status="bleed" value="target bleed" max="3"/>
</When>
```
**In game:** [On Hit] Reduce Bleed Potency by (Bleed on target) (max 3)

On every enemy, from a passive (a [ForEach](ForEach)):
```xml
<When condition="Turn End">
    <ForEach group="all enemies">
        <Reduce status="sinking" count="true">1</Reduce>
    </ForEach>
</When>
```
**In game:** Turn End: For each enemy: reduce Sinking Count by 1

## Details

- **Who loses it:** the target of the trigger. Inside a [ForEach](ForEach), the unit of the loop. It never reduces your own status: for that, use a negative [Gain](Gain) (`<Gain status="poise">-2</Gain>`, "Lose 2 Poise").
- **Triggers without a target** (Combat Start, Turn Start, Turn End): there is nobody to reduce, so outside a `ForEach` it does nothing.
- **Potency or Count, when you write neither:** the same rule as [Inflict](Inflict): a status that only shows Count (Haste, Protection, Fragile...) loses Count; one that only shows Potency (Bind, Paralyze...) or both (Sinking, Tremor...) loses Potency.
- **If the unit does not have the status,** nothing happens.
- **After a [Burst](Burst)** of the same status, a `<Reduce ... count="true">` is joined to it in the text: "Trigger Tremor Burst; then, reduce target's Tremor Count by 1". This is how Limbus spends Tremor after a Burst.
- **After an [Activate](Activate)** of Burn: Burn does not spend Count when activated, so put a Reduce behind it if it should.
- **Fails to load:**
  - `random`: `<Reduce status="bleed|sinking"> can't be random.` (also a list of statuses without `random`)
  - `next-turn`: `<Reduce status="bleed"> can't be next-turn.`
  - `skill` (it only works on [Gain](Gain) and [Inflict](Inflict), for [Assist Defense](AssistDefense)): `<Reduce status="assist defense"> can't have skill: ...`
  - No amount: `<Reduce status="bleed"> has no amount: write it as content or in value="...".`

## See also

- [Effects](Effects) · [Values](Values) · [Inflict](Inflict) · [Gain](Gain) · [Burst](Burst) · [Activate](Activate)
