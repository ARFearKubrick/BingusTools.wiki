# CritChance

Adds N points to the unit's chance of a critical hit (with a negative number, takes them off). Poise gives (Potency × 5)%; this is added to it.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the points, a [value](Values): a number (`10`, `-100`) or an expression. Required.

**Where it goes:** only inside `<When condition="Always">`, `<Grant condition="Always">` or a [Rival](Rival). Anywhere else it fails to load.

## Examples

"Double the crit chance" (Poise already gives Potency × 5):
```xml
<When condition="Always">
    <If condition="target status" status="bleed" more-than="0">
        <Then><CritChance>this poise * 5</CritChance></Then>
    </If>
</When>
```
**In game:** If target has Bleed, +(Poise on self * 5)% Crit chance

"+10% chance for this unit to be Critically hit", in a [Rival](Rival) (it is the chance of whoever hits this unit):
```xml
<When condition="Always">
    <Rival><CritChance>10</CritChance></Rival>
</When>
```
**In game:** +10% chance for this unit to be Critically hit

## Details

- **Poise is still needed.** Without Poise with Count, there is no critical hit, whatever the bonus. With Poise 1 (5%) and `<CritChance>100</CritChance>`, every coin is critical (and uses up a Count, as usual).
- **When it is rolled:** once per coin, at its first hit that lands. The attacker's `CritChance` and the `<Rival><CritChance>` of that first target are added.
- **Who gets it:** the owner of the effect; in a `<Grant condition="Always">`, the unit that has the grant; inside a [Rival](Rival), whoever hits the owner.
- **It is checked** like any `Always` (see [When](When#always)), and it never adds up with itself.

## See also

- [Effects](Effects) · [Values](Values) · [Rival](Rival) · [CritDamage](CritDamage) · [CritDamageTaken](CritDamageTaken) · [DamageBonus](DamageBonus)
