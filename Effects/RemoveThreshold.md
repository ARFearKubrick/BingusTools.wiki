# RemoveThreshold

Removes pending Stagger Thresholds without staggering the unit.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `which` | No | `next` (default): the next pending one (the highest). `all`: every pending one. |
| `self` | No | `true`: the owner of the effect (in a [Grant](Grant), the unit that has it). Without it, the unit of the [ForEach](ForEach) or, if there is none, the targets. |

It has no content. It doesn't work inside an `Always`.

## Examples

```xml
<When condition="On Hit">
    <RemoveThreshold/>
</When>
```
**In game:** [On Hit] Remove the target's next Stagger Threshold

"Immediately after gaining this effect, remove Stagger Thresholds" (Changing Room, Haute Couture::Boutique du Rouge Ishmael), written on the skill that gives it:
```xml
<When condition="On Use">
    <Gain status="changing room" count="true">2</Gain>
    <RemoveThreshold which="all" self="true"/>
</When>
```

## In combat

It shows as `THRESHOLD |id| n` in the log, and the marks of those thresholds leave the HP bar.
