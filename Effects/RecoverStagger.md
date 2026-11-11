# RecoverStagger

"Recover from Stagger": the unit leaves Stagger right away.

## Syntax

No attributes and no content: `<RecoverStagger/>`.

**Who:** the unit of the [ForEach](ForEach) or, if there is none, the owner of the effect (in a [Grant](Grant), the unit that has it). If it isn't Staggered, nothing happens. It doesn't work inside an `Always`.

## Examples

The first time, at the end of the turn (Sealed Sword, The House of Spiders: The Middle Nursefather Outis):
```xml
<When condition="Turn End" max-times="1" limit="per battle">
    <If condition="user staggered" equals="1">
        <Then><RecoverStagger/></Then>
    </If>
</When>
```
**In game** (passive): Turn End: If this unit is Staggered, recover from Stagger (once per battle)

As soon as damage staggers it, once (Seonbae, Dawn Office Fixer Faust), with the trigger `When Staggered` and the value `stagger by damage` ([When](When), [Values](Values)):
```xml
<When condition="When Staggered" max-times="1" limit="per battle">
    <If condition="stagger by damage" equals="1">
        <Then><RecoverStagger/></Then>
    </If>
</When>
```
**In game** (passive): When Staggered: If Staggered by damage, recover from Stagger (once per battle)

In a custom status (Changing Room, Haute Couture::Boutique du Rouge Ishmael: "when Staggered, recover from Stagger"):
```xml
<Status id="changing room" kind="neutral">
    <Effect>
        <When condition="When Staggered"><RecoverStagger/></When>
    </Effect>
</Status>
```

## In combat

- **The thresholds it crossed** are used up.
- **In the log:** `RECOVER |id|`. It goes on the same line as the `STAGGER`, when it recovers right away: `HIT ... && STAGGER |id| 1 && RECOVER |id|`.
- **In `Turn Start`** it chooses skills that turn.
- **In the middle of the combat** its slots stay empty that turn.
