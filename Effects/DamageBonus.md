# DamageBonus

The unit deals N% more damage with its hits (with a negative number, less) while the effect is on.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `max` | No | The amount never goes above this number. |
| `min` | No | The amount never goes below this number: "Coin Power +(3 / # of Coins, minimum 1)" is `<CoinPower min="1">3 / skill coins</CoinPower>`. With `max` too, first the minimum, then the maximum. |

**Content:** the percentage, a [value](Values): a number (`10`, `-50`) or an expression (`target bleed * 5`). Required.

**Where it goes:** only inside `<When condition="Always">` or `<Grant condition="Always">`. Two more places also work: a `Clash Win` trigger and a [NextCoin](NextCoin). Anywhere else it fails to load.

## Examples

In a passive (Analytic Eye, LCB Sinner Faust):
```xml
<When condition="Always">
    <If condition="target negatives" more-than="0">
        <Then><DamageBonus>10</DamageBonus></Then>
    </If>
</When>
```
**In game:** Deal +10% damage to targets that have negative status effects

On a coin, with the On Hit tag in the text (Slay, LCB Sinner Rodion):
```xml
<When condition="Always" label="On Hit">
    <If condition="target status" status="bleed" more-than="5">
        <Then><DamageBonus>20</DamageBonus></Then>
    </If>
</When>
```
**In game:** [On Hit] If target has 6+ Bleed, +20% Damage

Only with Heads, on a coin:
```xml
<When condition="Always">
    <If condition="coin heads" equals="1">
        <Then><DamageBonus>15</DamageBonus></Then>
    </If>
</When>
```
**In game:** Deal +15% damage with Heads Coins

Only on Critical Hits (Acupuncture, Blade Lineage Mentor Meursault):
```xml
<When condition="Always">
    <If condition="coin crit" equals="1">
        <Then><DamageBonus>60</DamageBonus></Then>
    </If>
</When>
```
**In game:** Deal +60% damage on Critical Hit

For an ally, from a support passive (Spite-driven, LCB Sinner Heathcliff):
```xml
<When condition="Always">
    <ForEach group="all allies" where="min maxhp" maxOccurs="1">
        <Grant condition="Always">
            <If condition="skill blunt" equals="1">
                <Then><DamageBonus>10</DamageBonus></Then>
            </If>
        </Grant>
    </ForEach>
</When>
```
**In game:** For 1 ally with the lowest Max HP: deal +10% Blunt damage

After winning the clash, on a skill:
```xml
<When condition="Clash Win">
    <DamageBonus>15</DamageBonus>
</When>
```
**In game:** [Clash Win] Deal +15% damage

Less damage against some units:
```xml
<When condition="Always">
    <ForEach group="sub-targets">
        <DamageBonus>-50</DamageBonus>
    </ForEach>
</When>
```
**In game:** Deal -50% damage against sub-targets

## Details

> [!WARNING]
> **A DamageBonus in an On Hit does not work.** On Hit fires **after** the hit's damage, so the bonus would always come too late. It fails to load with:
> `<DamageBonus> only works inside <When condition="Always"> (or <Grant condition="Always">), <When condition="Clash Win"> or <NextCoin>. For an on-hit bonus with its tag in the text, use <When condition="Always" label="On Hit">.`
>
> The same happens in Heads Hit, Tails Hit, Coin Start and every other trigger.

**The Fix button.** When the editor rejects an `On Hit` with a `DamageBonus`, a **Fix: use Always with label="On Hit"** button appears under the message. It turns this:

```xml
<When condition="On Hit">
    <If condition="target status" status="bleed" more-than="5">
        <Then><DamageBonus>20</DamageBonus></Then>
    </If>
</When>
```

into `<When condition="Always" label="On Hit">` with the same content (the Slay example above). The game still writes "[On Hit]" in the text, but the bonus is now on **before** the coin hits.

The button is **not** offered when:
- the `On Hit` has anything else inside besides `If`, `Then`, `ElseIf`, `Else`, `DamageBonus` and `DamageTaken`. An `<Inflict>` would run again at every check of the `Always`, and a `<Chance>` would roll again. Move the `DamageBonus` to its own `Always` by hand, and leave the rest in the `On Hit`.
- the trigger is not `On Hit` (`Heads Hit`...). An `Always` with `label="Heads Hit"` would also count on Tails. Write `<When condition="Always">` with `<If condition="coin heads" equals="1">` instead ("Deal +N% damage with Heads Coins").
- the `<When>` has other attributes (`max-times`...).
- the fixed version would not load either.

**What the labelled Always still is.** `label` only changes the text. The condition is checked before the coin is flipped, against the **main** target: in a skill that hits several units, all of them get the bonus or none. What this same coin inflicts doesn't count for its own hit.

**When it counts:**
- **In a passive's `Always`:** for every hit of the unit while the condition holds. It is checked at the start of combat and again before every roll.
- **In a skill's `Always`:** only while that skill is in use. **In a coin's `Always`:** only during that coin, on all its hits. Two coins with +30% each give +30% each, not +60% on the second one.
- **`coin heads` / `coin tails` work.** In an attack, there is one more check after the coin is flipped, before its hits.
- **`coin crit` works.** When a coin of the attack turns out critical (at its first hit that lands), there is one more check before that hit's damage, so the bonus counts on it and on the rest of that coin's targets. Like in the game, it is a dynamic bonus (same as Damage Up), not a change to the +20% of the crit itself.
- **In a `Clash Win`** (on the skill, or in a `<Grant condition="Clash Win">`): it counts on every hit of the skill that won, and ends with that skill. The amount is worked out once, when the clash is won.
- **In a [NextCoin](NextCoin):** only on the hits of the unit's next coin ("Next Coin: deal +20% damage").
- **It never adds up with itself** inside an `Always`: each check undoes it and does it again.

**Who gets it:**
- the owner of the effect;
- in a `<Grant condition="Always">`, the unit that has the grant (the Spite-driven example);
- inside a [ForEach](ForEach) without a `Grant`, it is "against them": the owner deals that much more (or less) damage **to the units of the loop** only (the sub-targets example). This only works inside an `Always`.

**Special wordings.** With a lone `If` (no `Else`) and a lone `DamageBonus`, some conditions read like the game:

| Condition | In game |
|---|---|
| `target negatives` `more-than="0"` | Deal +10% damage to targets that have negative status effects |
| `coin heads` `equals="1"` (or `coin tails`) | Deal +15% damage with Heads Coins |
| `coin crit` `equals="1"` | Deal +60% damage on Critical Hit |
| `skill pierce` `equals="1"` (or `slash`, `blunt`) | Deal +10% Pierce damage |
| `clash won` `equals="1"` | Deal +10% damage in a won clash |
| `target status` with a number | If target has 6+ Bleed, +20% Damage |
| `target status` `more-than="0"` | If target has Rupture, +10% Damage |

Other conditions read normally: "If this unit's Speed is higher than the target's, deal +20% damage".

**With [DamageTaken](DamageTaken)** in the same block, the text joins them (Indiscriminate Art, LCB Sinner Ryoshu):
```xml
<When condition="Always">
    <DamageBonus>25</DamageBonus>
    <DamageTaken>25</DamageTaken>
</When>
```
**In game:** Deal +25% damage and take +25% more damage

## See also

- [Effects](Effects) · [Values](Values) · [When](When) · [If](If) · [Grant](Grant) · [NextCoin](NextCoin) · [ForEach](ForEach) · [DamageTaken](DamageTaken) · [Power](Power) · [Rival](Rival) (the opponent's)
