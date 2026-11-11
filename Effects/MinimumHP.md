# MinimumHP

"Cannot fall below 1 HP": damage from the given sources doesn't take the HP of the owner of the effect (in a [Grant](Grant), the unit that has it) below a value.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `from` | No | Which damage: `all` (default), `damage`, `cost` or statuses (`bleed`, `bleed+burn`), as in [PreventStagger](PreventStagger). |

**Content:** the lowest HP it can be left at, a [value](Values). Without it, 1.

If the HP is already below it, the damage doesn't lower it any more. It lasts like [PreventStagger](PreventStagger):
- inside an `Always`, while it is on;
- in any other trigger, until the next turn starts ("for the turn").

## Examples

A status that can't be killed by Bleed (Uncontrollable Rampage, Haute Couture::The Crimson God of Le Rouge Sinclair):
```xml
<When condition="Always">
    <PreventStagger/>
    <MinimumHP from="bleed"/>
</When>
```
**In game:** Cannot be Staggered and cannot be defeated by (Bleed) damage

Saved once, for the rest of the turn, by the damage that would kill it (Noble Dignity, Le Rouge):
```xml
<When condition="On Fatal Damage" max-times="1" limit="per battle">
    <MinimumHP/>
</When>
```
**In game** (passive): On Fatal Damage: This unit's HP cannot drop below 1 for the turn (once per battle)

See also [PreventStagger](PreventStagger) (Heatproof Coat) and [NullifyDamage](NullifyDamage).

## In combat

- A hit that would go further takes only what leaves the unit at that HP: its `DAMAGE` is what it really took (plus what the Shield absorbed).
- If the damage would still kill the unit, its `On Fatal Damage` fires first ([When](When)). A `<MinimumHP/>` there already saves it from that same damage.
