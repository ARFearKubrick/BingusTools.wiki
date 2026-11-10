# NextCoin

`<NextCoin>` makes its content count **only on the next coin** this unit tosses with this skill: *"Next Coin has +2 Power"*.

## Syntax

It has no attributes.

**Content:** only [CoinPower, BasePower, FinalPower, ClashPower](Power) and [DamageBonus](DamageBonus), optionally wrapped in [If](If) and [Chance](Chance).

## Examples

On a coin (Upheaval, coin 1, LCB Sinner Heathcliff):
```xml
<When condition="Heads Hit">
    <NextCoin>
        <CoinPower>2</CoinPower>
    </NextCoin>
</When>
```
**In game:** [Heads Hit] Next Coin has +2 Power

A negative amount:
```xml
<When condition="Tails Hit">
    <NextCoin>
        <CoinPower>-1</CoinPower>
    </NextCoin>
</When>
```
**In game:** [Tails Hit] Next Coin has -1 Power

Other content (anything other than a single `CoinPower`):
```xml
<When condition="On Hit">
    <NextCoin>
        <FinalPower>1</FinalPower>
        <DamageBonus>10</DamageBonus>
    </NextCoin>
</When>
```
**In game:** [On Hit] Next Coin: Final Power +1 and deal +10% damage

With an [If](If) inside:
```xml
<When condition="On Hit">
    <NextCoin>
        <If condition="target staggered" equals="1">
            <Then><DamageBonus>20</DamageBonus></Then>
        </If>
    </NextCoin>
</When>
```
**In game:** [On Hit] Next Coin: if the target is Staggered, deal +20% damage

With an [If](If) around it:
```xml
<When condition="On Hit">
    <If condition="target status" status="sinking" more-than="4">
        <Then><NextCoin><CoinPower>1</CoinPower></NextCoin></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has 5+ Sinking, Next Coin has +1 Power

An amount calculated from the target that was hit:
```xml
<When condition="On Hit">
    <NextCoin>
        <CoinPower>target sinking / 3</CoinPower>
    </NextCoin>
</When>
```
**In game:** [On Hit] Next Coin has +(Sinking on target / 3) Power (rounded down)

## Details

- **Only the next coin.** A plain `<CoinPower>` in a `Heads Hit` raises the Power of **all** the coins left; inside `<NextCoin>`, only the next one.
- **Calculated when it fires.** The content runs at the moment of the trigger, with that trigger's target and [If](If)s: `target sinking / 3` uses the Sinking of the target that was just hit. What it adds waits on the unit and is applied when the next coin is about to be tossed, before anything else it adds; it is removed when that coin ends (after its hits).
- It counts in the attack, in the clash rounds and in defenses.
- **No next coin, no bonus.** On the last coin, or if the skill is cut short, it is lost when the skill ends (and at the end of the turn). It never passes to another skill.
- **Area skills: once per hit.** An `On Hit` or `Heads Hit` fires on each target, and each time it adds its part: with 3 targets, `Next Coin has +2 Power` gives the next coin +6.
- Damage estimates on the card don't count it (they don't run the On Hit triggers).
- **What fails to load:**
  - Anything else inside: `<Inflict> does not work inside <NextCoin>: only CoinPower, BasePower, FinalPower, ClashPower and DamageBonus (with If and Chance around them).` (the same with a [ForEach](ForEach), a [Gain](Gain)...).
  - Inside an `Always`: `<NextCoin> does not work inside an Always: it would be queued on every check.`

## See also

- [Effects](Effects) · [Power](Power) · [DamageBonus](DamageBonus) · [When](When) · [If](If) · [Chance](Chance) · [Skills](Skills)
