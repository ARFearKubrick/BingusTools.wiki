# Retreat

The unit recovers from Stagger and leaves the field at the end of the turn, without dying (the game's *Battlefield Retreat*). It comes back later.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `place` | No | Where it waits to come back: `back` (default), `front` or `priority`. See [Where it waits](#where-it-waits). |
| `hp` | No | HP it heals when it retreats, a [value](Values). Worked out then, with the retreating unit as `ally`: `hp="ally maxhp * 10 / 100"` is 10% of its Max HP. |

It has no content: `<Retreat/>`.

## Examples

Once per combat, at the end of the turn (Strategic R&R Mode, Devyat' Assoc. North Section 3 Sinclair and Rodion):
```xml
<When condition="Turn End">
    <If condition="user retreats" equals="0">
        <Then><Retreat/></Then>
    </If>
</When>
```
**In game** (passive): Turn End: If this unit has not Retreated this Encounter, Recover from Stagger and Retreat at Turn End (does not count as death)

Making an ally retreat, healing them, ahead in the return line (Heishou Keenclaw, The Lord of Hongyuan Hong Lu):
```xml
<When condition="Combat Start">
    <If condition="backup allies" more-than="0">
        <Then>
            <ForEach group="other allies" order="hp%" maxOccurs="1">
                <If condition="ally trait" trait="Heishou" equals="1">
                    <Then><Retreat place="priority" hp="ally maxhp * 10 / 100"/></Then>
                </If>
            </ForEach>
        </Then>
    </If>
</When>
```
**In game** (passive): Combat Start: If there are Backup units, for the other ally with the lowest HP: if they are Heishou, they Recover from Stagger and Retreat at Turn End, healing 10% of their Max HP upon Retreating (does not count as death); placed earlier in the Return line

To the front of the reserve (Adept Evasion, Family Hierarch Candidate Ishmael):
```xml
<When condition="Turn End">
    <If condition="user status" status="launcher" more-than="2">
        <Then><Retreat place="front"/></Then>
    </If>
</When>
```
**In game** (passive): Turn End: If this unit has 3+ (Launcher), Recover from Stagger and Retreat at Turn End (does not count as death); upon Retreat, move to the frontmost place in the Backup order

When it comes back, with the turns it spent away:
```xml
<When condition="On Substitute" or="On Return">
    <Gain status="ready" value="user away-turns"/>
</When>
```
**In game** (passive): On Substitute or On Return: Gain (this unit's turns spent in Retreat or as a Backup unit) (Ready)

## What happens

1. **`<Retreat>` only marks the unit.** It retreats at the end of the turn, after `Turn End`, the end-of-turn statuses and the deaths. So you can mark it at `Turn Start`, `Combat Start` or in an `On Hit`. If it falls before, it does not retreat. Two marks in one turn: the first counts.
2. **When it retreats:** it recovers from Stagger, heals `hp`, and loses its statuses with `retreat="expire"` and the next-turn ones that are not `retreat="keep"` (see [Statuses](Statuses#retreat)). Its `On Retreat` fires, and the `On Ally Retreat` of its allies (see [When](When#retreat)).
3. **Away from the field** it is a support unit: its support passive counts. Its statuses stay still: they neither run nor wear off.
4. **When it comes back:** with the HP and SP it had (negative SP becomes 0; no Entry SP like a Backup unit). It loses the statuses that are not `retreat="keep"`. Its `On Return` fires at the start of that turn.

## Where it waits

The reserve (Backup units) always goes first. Units that retreated wait in the **return line**, after the reserve:

| `place` | Where |
|---|---|
| `back` | At the end of the return line. |
| `priority` | In the return line, before the units that retreated without `priority` (in the order they retreated), but after the reserve. |
| `front` | Before the whole reserve: it comes back before any Backup unit. |

- **Its own slot goes to another unit that is waiting**, even if it is in front (`front`). It only comes back in the same turn if nobody else is waiting.
- **If the team started the combat without a reserve,** the unit leaves for good. Its slot stays empty, and its action slots go to the other units. If every unit leaves, the team loses.
- **If the team had a reserve but it has run out,** the unit comes back at once to its slot (its triggers fire and its statuses are cleaned anyway).

## Details

- **Who retreats:** the unit of the [ForEach](ForEach), if there is one. If not, the owner of the effect (inside a [Grant](Grant), the unit that has the granted trigger).
- **Not inside an `Always`**: it would mark the unit on every check. It fails to load.
- **"!Retreat!" on the chosen card:** a `<Retreat>` of the unit itself (not inside a ForEach) in a skill, its Effect or its coins, shows "!Retreat!" above the card once that skill is chosen in a slot, while its `If`s allow it. The `If`s about the unit itself (its stats and statuses) and about the teams (`turn`, `alive allies`, `backup allies`…) are checked at the start of the turn; the rest (the target, the coin, the clash, a [Chance](Chance)) can't be known yet and count as met.
- **Values for it:** `retreats` (how many times the unit has retreated in this combat), `away-turns` (the turns of its last absence, in the reserve or retreated) and `backup allies` / `backup enemies` (the units waiting to enter). See [Values](Values).
- **To change a status when the unit comes back,** do it inside the status, with `On Return`: a [Reduce](Reduce) goes to the targets, and `On Return` has none. Courier Trunk, halved rounding up: `<When condition="On Return" max-times="1" limit="per battle"><Count set="true">(status count + 1) / 2</Count></When>` (see [Potency and Count](Potency-and-Count)).
- No encounter forbids retreating yet, and there is no forced Stagger: Retreat always recovers from Stagger.

## See also

- [Effects](Effects) · [When](When) · [Values](Values) · [ForEach](ForEach) · [Statuses](Statuses) · [Heal](Heal)
