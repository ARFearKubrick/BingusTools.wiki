# InflictBonus

While it is on, every [Inflict](Inflict) of that status made by the unit's **skills and coins** gives N more: *"this unit inflicts +2 more Bleed Potency using its Skills"*.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `status` | Yes | The status it adds to (`bleed`). Only one. An `Inflict` with `random="true"` counts when it picks this one. |
| `count` | No | `true`: it adds to the Count they give ("+1 more Rupture Count"), not to the Potency. Without it, to the Potency. |
| `max-times` | No | It adds at most this many times (1 or more) per period of `limit`: each time it gives N more to a unit, it uses up one. *"(6 times per turn)"*. |
| `limit` | No | Only with `max-times`: when the count goes back to 0. `per turn` (default), `per coin`, `per skill` or `per battle`, as in [When](When#limits-max-times-and-limit). |
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number. |

**Content:** how much more, a [value](Values): a number (`2`) or an expression. Required.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`. Anywhere else it fails to load.

## Examples

The First Mate's Harpoon (The Pequod First Mate Yi Sang):
```xml
<When condition="Always">
    <If condition="coin crit" equals="1">
        <Then><InflictBonus status="bleed" max-times="6">2</InflictBonus></Then>
    </If>
</When>
```
**In game:** On Crit, inflict +2 more Bleed Potency using its Skills (max 6 times per turn)

The First Mate's Acumen, its support passive, with a [Grant](Grant) (it counts on the skills of the ally that has it):
```xml
<When condition="Always">
    <ForEach group="all allies" order="-potency:poise" maxOccurs="1">
        <Grant condition="Always">
            <If condition="coin crit" equals="1">
                <Then><InflictBonus status="bleed" max-times="6">2</InflictBonus></Then>
            </If>
        </Grant>
    </ForEach>
</When>
```
**In game:** For the ally with the highest Poise: on Crit, inflict +2 more Bleed Potency using its Skills (max 6 times per turn)

To the Count:
```xml
<When condition="Always">
    <InflictBonus status="rupture" count="true">1</InflictBonus>
</When>
```
**In game:** Inflict +1 more Rupture Count using its Skills

## Details

- **Only skills and coins.** What the unit's passives, its custom statuses and the triggers granted to it inflict doesn't get it, and neither does a [Gain](Gain) (it says "inflicts").
- **Only when the Inflict gives something** (more than 0) of that part: an `Inflict` of Bleed Count doesn't get a Potency bonus. It adds to each unit the `Inflict` reaches, after its `max-per-target`, and also with `next-turn`.
- **With `coin crit`:** the `Always` is checked again right after the crit roll and before that hit's damage (see [When](When#always)), and stays on during that hit's `On Hit`, so the `Inflict` of the `On Hit` already sees it.
- **`max-times`** is counted by the unit that has the bonus, one per unit and `Inflict` it adds to. Once used up, it adds nothing until its `limit` comes back to 0. It only counts when it adds: an `If` that is false doesn't use one.
- **It is checked** like any `Always`, and it never adds up with itself. Two different `InflictBonus` of the same status do add up.
- **What fails to load:**
  - Outside an `Always`: `<InflictBonus> only works inside <When condition="Always"> (or <Grant condition="Always">) ...`
  - `limit` without `max-times`: `<InflictBonus limit="per coin"> needs max-times="...".`
  - `max-times` below 1: `<InflictBonus max-times="0"> must be 1 or more.`
  - Several statuses (`bleed|burn`) or a field status.
  - Inside a [Rival](Rival) or a [NextCoin](NextCoin).

## See also

- [Effects](Effects) · [Inflict](Inflict) · [When](When) · [Grant](Grant) · [Values](Values)
