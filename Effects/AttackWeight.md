# AttackWeight

`<AttackWeight>` adds to the **Atk Weight** of the skill being used (or, with a negative number, takes from it). Atk Weight is how many targets the skill hits. It works like the [Power](Power)s: same syntax, same skill, same rules in an `Always`.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the amount, a [value](Values): a number (`1`, `-1`) or an expression (`this poise / 4`). Required.

## When it counts

**Only in combat.** While choosing, the skill aims with its fixed **Atk Weight** (the `attackWeight` of the skill, see [Skills](Skills)): the extra arrows you see are those of the fixed value.

In combat, the targets are readjusted to the Atk Weight the skill has at two moments:

1. **Right after its `On Use`.**
2. **When its attack starts**, after its `Always` effects are checked. This is where an `Always` of a passive counts, and also anything that changed it after the `On Use` (a `Clash Win`...).

When it is readjusted:

- **If it went up**, more targets are added. Slots that no other skill of its side targets come first, from the slowest unit to the fastest: the same rule the game uses to pick the extra targets while choosing. If there are no more slots to hit, nothing is added.
- **If it went down**, the last targets are left out. The main target always stays.
- **The targets you chose stay.** On a skill that already has Atk Weight, nothing is picked again: the extra targets you chose (after redirections) keep their place, and targets are only added after them or taken off the end of that list.
- With no `<AttackWeight>`, nothing is readjusted, even if the skill has fewer targets than its Atk Weight.
- What changes later (`Coin Start`, `On Hit`...) doesn't move the targets.
- It never goes below 1.

**The skill keeps its kind.** A skill with Atk Weight 1 that gains weight still counts as a **single-target** skill. Only its fixed Atk Weight says whether it is single-target or multi-target.

## Examples

Atk Weight from a status, capped (as in Memorial Procession, Wild Hunt Heathcliff, here with Poise):
```xml
<When condition="On Use">
    <AttackWeight max="2">this poise / 4</AttackWeight>
</When>
```
**In game:** [On Use] Atk Weight +1 for every 4 Poise on self (max 2)

With 3 Poise it hits only its main target; with 4, one more; with 8 or more, two more.

A plain number:
```xml
<When condition="On Use">
    <AttackWeight>1</AttackWeight>
</When>
```
**In game:** [On Use] Atk Weight +1

A negative amount, on a skill with Atk Weight 3: it only hits its main target.
```xml
<When condition="On Use">
    <AttackWeight>-2</AttackWeight>
</When>
```
**In game:** [On Use] Atk Weight -2

In a passive, for every skill of the unit:
```xml
<When condition="Always">
    <AttackWeight>1</AttackWeight>
</When>
```
**In game:** Atk Weight +1

## Details

- **Which skill:** the skill being used when the effect runs, as with the [Power](Power)s. With no skill in use (a passive's `Turn Start`, `Combat Start` or `Turn End`), it does nothing. Use an `Always` there.
- **Outside an `Always`** it is added once each time the trigger fires, and it stays for the rest of that skill's use this turn. **Inside an `Always`** it is undone and done again at every check, so it never adds up.
- Each use of a skill is separate: two slots with the same skill don't share it.
- The value `skill targets` ([Values](Values)) counts the readjusted targets from then on: in the `On Use` that changes the weight it still sees the old ones.
- Defenses don't use it: only attack skills are readjusted.
- **Fails to load** inside a [NextCoin](NextCoin): `<AttackWeight> does not work inside <NextCoin>: only CoinPower, BasePower, FinalPower, ClashPower and DamageBonus (with If and Chance around them).`
- **`max`** only caps the amount from above.

## See also

- [Effects](Effects) · [Power](Power) · [Coin targeting](Coin-Targeting) · [Values](Values) · [When](When) · [Skills](Skills)
