# DamageTaken

The unit takes N% more damage from hits (with a negative number, less) while the effect is on. It works like Fragile or Protection, but it is not a status: no icon, no Count, and no cap.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the percentage, a [value](Values): a number (`25`, `-10`) or an expression. Required.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`. Anywhere else it fails to load.

## Examples

In a passive:
```xml
<When condition="Always">
    <If condition="user hp%" less-than="50">
        <Then><DamageTaken>-20</DamageTaken></Then>
    </If>
</When>
```
**In game:** If this unit has less than 50% HP, take -20% damage

For an ally, from a support passive (Backup, LCB Sinner Meursault):
```xml
<When condition="Always">
    <ForEach group="all allies" where="max maxhp" maxOccurs="1">
        <Grant condition="Always">
            <DamageTaken>-10</DamageTaken>
        </Grant>
    </ForEach>
</When>
```
**In game:** For 1 ally with the highest Max HP: take -10% damage

Together with [DamageBonus](DamageBonus) (Indiscriminate Art, LCB Sinner Ryoshu):
```xml
<When condition="Always">
    <DamageBonus>25</DamageBonus>
    <DamageTaken>25</DamageTaken>
</When>
```
**In game:** Deal +25% damage and take +25% more damage

## Details

- **Who gets it:** the owner of the effect. In a `<Grant condition="Always">`, the unit that has the grant.
- **Put it in a passive.** An `Always` of a skill or a coin is only on while that skill or coin is in use, and a unit is rarely hit then: a skill that loses its clash is switched off before the winner hits. A passive's `Always` is on all the time its condition holds.
- **It is checked** at the start of combat and before each roll of the unit, and it never adds up with itself (each check undoes it and does it again). A support passive's grant already counts before the first roll, so it protects from the first hits of the turn.
- **It adds up with the statuses** of damage taken (Fragile +10% per Count, Protection -10% per Count) in the same step of the damage formula.
- **The On Hit trap.** Like [DamageBonus](DamageBonus), it can't go in an `On Hit` (that trigger fires after the damage). It fails to load with:
  `<DamageTaken> only works inside <When condition="Always"> (or <Grant condition="Always">). For an on-hit bonus with its tag in the text, use <When condition="Always" label="On Hit">.`
  The editor's **Fix** button turns it into `<When condition="Always" label="On Hit">`, with the same rules as for [DamageBonus](DamageBonus#details).
- **Unlike DamageBonus**, it does not work in a `Clash Win` or in a [NextCoin](NextCoin). In a `NextCoin` it fails with: `<DamageTaken> does not work inside <NextCoin>: only CoinPower, BasePower, FinalPower, ClashPower and DamageBonus (with If and Chance around them).`
- **No special wordings:** with `coin heads` it reads "If this coin is Heads, take -10% damage".

## See also

- [Effects](Effects) · [Values](Values) · [When](When) · [Grant](Grant) · [DamageBonus](DamageBonus) · [Rival](Rival) (the opponent's) · [Statuses](Statuses) · [Passives](Passives)
