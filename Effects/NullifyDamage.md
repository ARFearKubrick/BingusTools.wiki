# NullifyDamage

"Nullify that damage": the damage that fired `On Fatal Damage` is left at 0, Shield included.

## Syntax

No attributes and no content: `<NullifyDamage/>`.

It only works inside `<When condition="On Fatal Damage">` ([When](When)). Anywhere else, the Identity fails to load.

## Example

Self-destructive Dedication (The Priest of La Manchaland Gregor):
```xml
<When condition="On Fatal Damage" max-times="1" limit="per battle">
    <NullifyDamage/>
    <MinimumHP/>
</When>
```
**In game** (passive): On Fatal Damage: Nullify that damage; then, this unit's HP cannot drop below 1 for the turn (once per battle)

## In combat

A nullified hit shows as `DAMAGE 0` and its On Hit effects still fire. With a [MinimumHP](MinimumHP) after it, the next hits of the turn can't take the unit below 1 HP.
