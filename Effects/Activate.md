# Activate

Makes a status on the target do its effect right now, once or several times, as if it had been triggered: Sinking takes SP, Rupture and Bleed take HP, Burn deals its damage.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The status to activate: `sinking`, `rupture`, `bleed` or `burn`. |
| `times` | No | How many times in a row. By default, 1. |

It has no content: write it as `<Activate status="..."/>`.

## Examples

On a coin:
```xml
<When condition="On Hit">
    <Activate status="sinking"/>
</When>
```
**In game:** [On Hit] Activate Sinking on target once

Several times:
```xml
<When condition="Heads Hit">
    <Activate status="rupture" times="2"/>
</When>
```
**In game:** [Heads Hit] Activate Rupture on target twice

With more, the number: `<Activate status="bleed" times="3"/>` reads "Activate Bleed on target 3 times".

Burn, spending its Count by hand:
```xml
<When condition="On Hit">
    <Activate status="burn"/>
    <Reduce status="burn" count="true">1</Reduce>
</When>
```
**In game:** [On Hit] Activate Burn on target once and reduce Burn Count by 1

On every enemy, from a passive:
```xml
<When condition="Turn End">
    <ForEach group="all enemies">
        <Activate status="burn"/>
    </ForEach>
</When>
```
**In game:** Turn End: For each enemy: activate Burn on them once

## Details

- **Who:** the target of the trigger; inside a [ForEach](ForEach), the unit of the loop. Units that don't have the status are skipped.
- **What each status does when activated:**

  | Status | Each activation |
  |---|---|
  | Sinking | Loses SP equal to its Potency, and 1 Count. |
  | Rupture | Takes damage equal to its Potency (it can cause Stagger), and 1 Count. |
  | Bleed | Takes damage equal to its Potency (it does not cause Stagger), and 1 Count. |
  | Burn | Takes damage equal to its Potency. **It does not spend Count**: add a [Reduce](Reduce) behind it if it should. |

- **Other statuses do nothing** when activated, custom statuses included (their behaviour is their own `<Effect>`, see [Statuses](Statuses)). The XML still loads.
- For Tremor, use [Burst](Burst) instead.
- **Fails to load:**
  - No `status`: `<Activate> needs status="...".` (the schema marks it as optional, but the game requires it)
  - `times` below 1: `<Activate status="bleed"> needs times of 1 or more.`

## See also

- [Effects](Effects) · [Burst](Burst) · [Reduce](Reduce) · [Inflict](Inflict) · [ForEach](ForEach)
