# CritDamageTaken

The unit takes N% more damage from **critical hits** (with a negative number, less) while the effect is on. It is a [DamageTaken](DamageTaken) that only counts when the hit is critical.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the percentage, a [value](Values): a number (`50`, `-20`) or an expression. Required.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`. Anywhere else it fails to load.

## Examples

In a passive:
```xml
<When condition="Always">
    <CritDamageTaken>50</CritDamageTaken>
</When>
```
**In game:** Take +50% damage on Critical Hit

In the Effect of a custom status (Red Plum Blossom: "take +(value x 3)% damage on Critical Hit"):
```xml
<When condition="Always">
    <CritDamageTaken>status potency * 3</CritDamageTaken>
</When>
```
**In game:** Take +(X * 3)% damage on Critical Hit

## Details

- **Dynamic modifier,** like [DamageTaken](DamageTaken), Fragile or Protection: it adds up with them, only on critical hits.
- **Who gets it:** the owner of the effect (the holder, in a status). In a `<Grant condition="Always">`, the unit that has the grant.
- **Put it in a passive or a status.** An `Always` of a skill or a coin is only on while that skill or coin is in use.
- **It is checked** like any `Always` (see [When](When#always)), and it never adds up with itself.

## See also

- [Effects](Effects) · [Values](Values) · [DamageTaken](DamageTaken) · [CritDamage](CritDamage) · [CritChance](CritChance) · [Statuses](Statuses)
