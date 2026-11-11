# PreventStagger

"Cannot be Staggered": the owner of the effect (in a [Grant](Grant), the unit that has it) is not Staggered when its HP crosses a Stagger Threshold.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `threshold` | No | What happens to the threshold it crossed. `keep` (default): it stays pending, and staggers the unit with the next hit once the effect is gone (like a Shield does). `spend`: it is used up without staggering. |
| `from` | No | Which Staggers it stops. `all` (default): every one, also a threshold raised up to the unit's HP (Tremor Burst, a winning Clashable Guard, [StaggerThreshold](StaggerThreshold)). `damage`: the ones caused by damage (hits and effect damage): "by damage". One or more statuses (`burn`, `bleed+burn`): the ones caused by the damage of those statuses. `cost`: the HP the unit takes from itself with its own effects (a negative [Heal](Heal) on itself). Join them with `+`: `damage+cost`. |
| `max-times` | No | At most this many times per turn: "(once per turn)". Without it, always. |

It has no content: `<PreventStagger/>`.

**How long it lasts:**
- Inside a `<When condition="Always">` (a passive, a `<Grant condition="Always">` or the Effect of a [custom status](Statuses)), while that Always is on. A custom status keeps it while the unit has it.
- In any other trigger, until the next turn starts: "for the turn".

With several at once, one that spends the threshold wins. A prevented Stagger fires neither `On Stagger` nor `When Staggered`.

## Examples

A passive (Shock-nullifying Greatsword, Zwei Assoc. West Section 3 Ishmael):
```xml
<When condition="Always">
    <PreventStagger from="damage"/>
</When>
```
**In game** (passive): Cannot be Staggered by damage

With [MinimumHP](MinimumHP), from the same damage (Heatproof Coat, Dawn Office Fixer Faust; Fireproof, LCE E.G.O::Ardor Blossom Star Faust):
```xml
<When condition="Always">
    <PreventStagger from="burn"/>
    <MinimumHP from="burn"/>
</When>
```
**In game** (passive): Cannot be Staggered or fall below 1 HP due to (Burn) damage

HP the unit takes from itself (Handmade, Haute Couture::Le Rouge King of Needleworks Heathcliff):
```xml
<When condition="Always">
    <PreventStagger from="cost"/>
    <MinimumHP from="cost"/>
</When>
```
**In game** (passive): HP consumption effects from this unit's skills do not Stagger or reduce this unit's HP below 1

For one turn, spending the threshold, once:
```xml
<When condition="Combat Start">
    <PreventStagger threshold="spend" max-times="1"/>
</When>
```
**In game** (passive): Combat Start: Cannot be Staggered for the turn; Stagger Thresholds reached are lost (once per turn)

In a custom status (Defensive Stance):
```xml
<Status id="defensive stance" kind="positive">
    <Effect>
        <When condition="Always"><PreventStagger from="damage"/></When>
    </Effect>
</Status>
```

## In combat

- With `spend`, the thresholds it used up go in the log as `THRESHOLD |id| n`, and their marks leave the HP bar.
- With `keep`, nothing shows: the threshold mark stays.
