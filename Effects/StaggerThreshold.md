# StaggerThreshold

Raises or lowers the next pending Stagger Threshold (the highest one).

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `self` | No | `true`: the owner of the effect (in a [Grant](Grant), the unit that has it). Without it, the unit of the [ForEach](ForEach) or, if there is none, the targets (like [ExtraDamage](ExtraDamage)). |
| `max` | No | The amount never goes above this number. |

**Content:** the amount, a [value](Values). Required.
- **Positive:** it raises the threshold, up to Max HP, like a Tremor Burst. If it reaches the unit's HP, the unit is Staggered right away, even with Shield.
- **Negative:** it lowers it, the unit being harder to stagger. It can go below 0, and then it never staggers. The thresholds are sorted again, highest first.

Without pending thresholds it does nothing. It doesn't work inside an `Always`.

## Examples

Time to Unpack! (The House of Spiders: The Middle Nursefather Outis):
```xml
<When condition="On Hit">
    <StaggerThreshold>10</StaggerThreshold>
</When>
```
**In game:** [On Hit] Raise the target's Stagger Threshold by 10

Rule Violation (The Middle Nursefather Outis), on itself:
```xml
<When condition="On Hit">
    <StaggerThreshold self="true">-10</StaggerThreshold>
</When>
```
**In game:** [On Hit] Lower user's Stagger Threshold by 10

A share of the hit's damage (Lament, Mourn, and Despair, Wild Hunt Heathcliff):
```xml
<When condition="On Hit">
    <StaggerThreshold>damage dealt * 30 / 100</StaggerThreshold>
</When>
```
**In game:** [On Hit] Raise the target's Stagger Threshold by 30% of damage dealt

## In combat

A raise shows as `DEAL |id| STAGGER n effect`, and a lowering as `HEAL |id| STAGGER n effect`. The threshold mark moves on the HP bar.
