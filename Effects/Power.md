# Power

Four elements that add power to (or, with a negative number, take power from) the skill being used: `<CoinPower>`, `<BasePower>`, `<FinalPower>` and `<ClashPower>`.

## Syntax

The four are written the same way:

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the amount, a [value](Values): a number (`2`, `-2`) or an expression (`target sinking`, `clash count`). Required.

## What each one adds to

| Element | Adds to | In game |
|---|---|---|
| `<CoinPower>` | What each Heads coin adds (the skill's coin power). | Coin Power +N |
| `<BasePower>` | The skill's base power, the starting point of every roll. | Base Power +N |
| `<FinalPower>` | The result of every roll, in clashes and in attacks. | Final Power +N |
| `<ClashPower>` | The result of every roll, **only in clashes**. The attack's hits don't get it. | Clash Power +N |

## Examples

### CoinPower

In a skill's own Effect (For Justice!, LCB Sinner Don Quixote):
```xml
<When condition="Always">
    <If condition="user speed" more-than="9">
        <Then><CoinPower>2</CoinPower></Then>
    </If>
</When>
```
**In game:** At 10+ Speed, Coin Power +2

On a coin, for the coins that come after:
```xml
<When condition="Heads Hit">
    <CoinPower>1</CoinPower>
</When>
```
**In game:** [Heads Hit] Coin Power +1

Only for the next coin (Upheaval, LCB Sinner Heathcliff):
```xml
<When condition="Heads Hit">
    <NextCoin><CoinPower>2</CoinPower></NextCoin>
</When>
```
**In game:** [Heads Hit] Next Coin has +2 Power

With a minimum (Swordplay of the Homeland, Blade Lineage Mentor Meursault):
```xml
<When condition="Always">
    <If condition="skill rank" more-than="0" less-than="3">
        <Then><CoinPower min="1">3 / skill coins</CoinPower></Then>
    </If>
</When>
```
**In game:** If the skill is Skill 1 or 2, Coin Power +(3 / # of Coins) (minimum 1; rounded down)

### BasePower

In a skill's own Effect (Slay, LCB Sinner Rodion):
```xml
<When condition="Always">
    <If condition="user sp" less-than="0">
        <Then><BasePower>1</BasePower></Then>
    </If>
</When>
```
**In game:** If this unit has less than 0 SP, Base Power +1

### FinalPower

With an expression and a cap (Enjamb Enjamb, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="On Use">
    <FinalPower max="10">target sinking</FinalPower>
</When>
```
**In game:** [On Use] Final Power +(Sinking on target) (max 10)

### ClashPower

In a passive (Last-ditch Struggle, LCB Sinner Ishmael):
```xml
<When condition="Always">
    <If condition="user hp%" less-than="25">
        <Then><ClashPower>1</ClashPower></Then>
    </If>
</When>
```
**In game:** If this unit has less than 25% HP, Clash Power +1

A negative amount, on a skill:
```xml
<When condition="Clash Start">
    <ClashPower>-2</ClashPower>
</When>
```
**In game:** [Clash Start] Clash Power -2

## Details

- **Which skill:** always the skill being used when the effect runs. In a passive, that is the unit's skill of the moment; in a [Grant](Grant), the skill of the unit that has it. With no skill in use, they do nothing: a passive's `Turn Start`, `Combat Start` or `Turn End` has no skill, so use an `Always` there.
- **Outside an `Always`** (On Use, Clash Start, Heads Hit...), the power is added once each time the trigger fires, and it **stays for the rest of that skill's use this turn**. A `<CoinPower>1</CoinPower>` on Heads Hit adds +1 to every coin that comes after, and adds up with each Heads hit. Each use of a skill is separate: two slots with the same skill don't share it.
- **Inside an `Always`** (see [When](When)), it is **undone and done again at every check** (at the start of combat and before every roll). So it never adds up, and it goes away as soon as its condition stops being true.
  - In a passive, it counts for every skill of the unit while the condition holds.
  - In a skill's own Effect, only while that skill is in use.
  - In a coin's Effect, only while that coin is the current one.
- **`coin heads` / `coin tails` come too late for power.** The coin's power is worked out before it is flipped, so a `<CoinPower>` that depends on `coin heads` doesn't count for that coin. For an effect that depends on the side of the coin, use [DamageBonus](DamageBonus).
- **Inside a [NextCoin](NextCoin)**, the amount is worked out when the trigger fires (with that hit's target), and it counts **only on the unit's next coin** of that skill. Then it goes away. With no next coin (the last coin, or the skill is cut short), it is lost. Inside a `NextCoin`, only these four and [DamageBonus](DamageBonus) are allowed (with `If` and `Chance` around them):
  ```xml
  <When condition="Heads Hit">
      <NextCoin>
          <FinalPower>1</FinalPower>
          <DamageBonus>10</DamageBonus>
      </NextCoin>
  </When>
  ```
  **In game:** [Heads Hit] Next Coin: Final Power +1 and deal +10% damage
- **Fails to load:**
  - a `NextCoin` inside an `Always`: `<NextCoin> does not work inside an Always: it would be queued on every check.`
  - anything else in a `NextCoin` (an `<Inflict>`...): `<Inflict> does not work inside <NextCoin>: only CoinPower, BasePower, FinalPower, ClashPower and DamageBonus (with If and Chance around them).`
- **`max`** only caps the amount from above: `max="10"` turns 14 into 10.

## See also

- [Effects](Effects) · [Values](Values) · [When](When) · [If](If) · [NextCoin](NextCoin) · [Grant](Grant) · [DamageBonus](DamageBonus) · [AttackWeight](AttackWeight) (written the same way) · [Rival](Rival) (the opponent's power) · [Skills](Skills)
