# Passives

The **Passives** tab lists the Identity's passives, one under another.

![The Passives tab, with its parts numbered](images/passives.png)

| # | Part | How to edit it |
|---|---|---|
| 1 | **Name plate** | Double-click: rename it. |
| 2 | **Requirements**: the resources needed to activate it (sin icon, `xN` and **Resonance** / **Owned**) | Double-click one to edit it: sin (or none), amount and activation (resonance, owned or none). Right-click deletes it. The `+` button (**+ Requirement** when it has none) adds one with one click. |
| 3 | **Support** | Faded when it is not a support passive. Double-click to switch it. |
| 4 | **✕** | Deletes the passive. |
| 5 | **Its effect** | Click to write it. See [Effects](Effects). |
| 6 | **+ Passive** | Adds a passive with an empty `<When condition="Combat Start"/>`. |

## When a passive is active

At the start of each turn's combat, with the skills already chosen, a passive is active if **all** its requirements are met:

- **Resonance** `xN`: your side chose at least N skills of that sin this turn. Without a sin, the sin with the most skills counts.
- **Owned** `xN`: your side has at least N of that sin in its resources. Without a sin, the sin you have the most of.
- With no requirement, it is always active.

And it depends on where the unit is:

- A normal passive only works while the unit is **on the field**.
- A **Support** passive only works while the unit is **in support**.

## Writing a passive's effect

A passive's effect is written like any other (see [Effects](Effects)), with two differences:

- It reads **"On Hit: …"** instead of **"[On Hit] …"**.
- It cannot be empty: a passive always needs its `<Effect>`.

Its triggers only fire while the passive is active. The list of triggers, and who each one fires for, is in [When](When).

For example, the first passive in the picture (Analytic Eye, needs Resonance x2 Pride) is:

```xml
<When condition="Always">
    <If condition="target negatives" more-than="0">
        <Then>
            <DamageBonus>10</DamageBonus>
        </Then>
    </If>
</When>
```
**In game:** Deal +10% damage to targets that have negative status effects

## See also

- [Effects](Effects) · [When](When) · [Statuses](Statuses)
