# Speed

Three elements that change the unit's Speed: `<Speed>` adds to the Speed it rolls, `<MinSpeed>` and `<MaxSpeed>` move the lowest and highest Speed it can roll. Negative numbers take away.

## Syntax

The three are written the same way:

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the amount, a [value](Values): a number (`2`, `-1`) or an expression (`clash count`). Required.

| Element | Changes | In game |
|---|---|---|
| `<Speed>` | The Speed after the roll. | Speed +N |
| `<MinSpeed>` | The lowest Speed of the roll. | Min Speed +N |
| `<MaxSpeed>` | The highest Speed of the roll. | Max Speed +N |

## Examples

This turn, from a passive:
```xml
<When condition="Turn Start">
    <MaxSpeed>2</MaxSpeed>
</When>
```
**In game:** Turn Start: Max Speed +2

Both ends of the roll:
```xml
<When condition="Turn Start">
    <MinSpeed>1</MinSpeed>
    <MaxSpeed>1</MaxSpeed>
</When>
```
**In game:** Turn Start: Min Speed +1 and Max Speed +1

Next turn, from a coin:
```xml
<When condition="On Hit">
    <Speed>-1</Speed>
</When>
```
**In game:** [On Hit] Speed -1

While a condition holds, in a passive:
```xml
<When condition="Always">
    <If condition="user hp%" less-than="50">
        <Then><Speed>1</Speed></Then>
    </If>
</When>
```
**In game:** If this unit has less than 50% HP, Speed +1

With an expression and a cap, on a skill:
```xml
<When condition="Clash Win">
    <Speed max="3">clash count</Speed>
</When>
```
**In game:** [Clash Win] Speed +(Clash Count) (max 3)

## Details

- **When it counts.** Speed is rolled once per turn, at the start of the turn, after the `Turn Start` triggers.
  - **From `Turn Start`:** this turn's roll, because the roll comes right after.
  - **From any other trigger** (On Hit, Clash Win, Turn End...): this turn's Speed is already rolled, so it counts on **next turn's** roll. Then it is used up.
  - **Inside an `Always`:** while it is on. The `Always` of passives is checked right before the roll, so the condition is checked then. Each check undoes it and does it again, so it never adds up.
- **Use a passive for `Turn Start` and `Always`.** At the start of the turn no skill is chosen yet, so a skill's or a coin's `Turn Start` or `Always` has no effect on the roll. Passives that need Resonance aren't on yet either: only passives with no requirement or an `owned` one count at `Turn Start`.
- **Whose Speed:** the owner of the effect, **even inside a [ForEach](ForEach)**: `<ForEach group="all allies"><Speed>1</Speed></ForEach>` reads "For each ally: Speed +1", but it gives the owner +1 once per ally. Inside a [Grant](Grant), the unit that has the grant.
- **Limits:**
  - The Speed never goes below 1.
  - The highest Speed never goes below the lowest one: a `<MaxSpeed>-5</MaxSpeed>` that would leave it under Min Speed leaves it at Min Speed.
- **Haste and Bind** are statuses and work on top of this. They change the Speed live, not the roll: see [Statuses](Statuses).
- In the text the sign is always written: "Speed +2", "Min Speed -1".

## See also

- [Effects](Effects) · [Values](Values) · [When](When) · [Grant](Grant) · [Passives](Passives) · [Statuses](Statuses) · [Gain](Gain)
