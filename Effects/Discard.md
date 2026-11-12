# Discard

The unit deletes skills from its dashboard, so it goes through its deck faster (Molar Office, Dieci Association, Jeong's Office...). Each discarded skill fires its own `On Discard` ("If this Skill is Discarded, ..."), and the unit's passives and statuses can react to it.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `rank` | No | Which rank goes first: `lowest` (default; Skill 1 before 2 and 3) or `highest`. |
| `amount` | No | How many skills: a number (default 1) or `all`, every one it can. |
| `random` | No | `true`: among skills of the same rank, at random ("Randomly Discard ..."). Without it, left to right by slot and, in each slot, the front card first. |
| `slot` | No | `same`: instead of by rank, the **other** card of the slot of the skill being used, if it is a different skill. Only in a skill (not in its coins or a passive), and without `rank`, `amount` or `random`. |
| `skill` | No | With `slot="same"`: only if the other card is the skill with that `name`. |

It has no content: `<Discard/>`.

## Which cards it can take

- Only the cards the unit **keeps for the next turn**: never the card chosen in a slot, nor the front card of a slot with a defense or an E.G.O (it goes with them). Defense and E.G.O skills are never discarded.
- The rank is Skill 1, 2 or 3: the skill's place among the Identity's attack skills (an extra skill with `equivalence` takes the rank of its skill).
- The slot is refilled from the deck at the start of the next turn, like a used card. The upcoming skills list doesn't change.
- A discarded skill does nothing else: only its `On Discard`.
- It never discards in the damage estimates shown while choosing.

## Triggers

| Trigger | When it fires |
|---|---|
| `On Discard` | When the unit discards a skill, once per card, right then: first the Effect of the **discarded** skill ("If this Skill is Discarded"), then the unit's passives, custom statuses and granted triggers ("When Discarding a Skill"). No target. |
| `On Ally Discard` | When **another** ally discards a skill: the passives, custom statuses and granted triggers of the other living allies (field and support), with the discarding ally as the target. "When other allies Discard a Skill". |

In both, the value `discarded rank` is the rank (1-3) of the discarded skill. See [When](When) and [Values](Values).

## Examples

The skill that discards and the skills that give something when discarded (Gamble, Molar Office Fixer Yi Sang):
```xml
<Effect>
    <When condition="On Discard"><Gain status="tremor" count="true">4</Gain></When>
    <When condition="On Use"><Discard/></When>
</Effect>
```
**In game:** If this Skill is Discarded, gain +4 Tremor Count<br>[On Use] Discard 1 Skill of the lowest rank in all of this unit's Skill Slots

Two at once (Excruciating Study, Dieci Assoc. South Section 4 Rodion):
```xml
<When condition="On Use"><Discard amount="2"/></When>
```
**In game:** [On Use] Discard 2 Skills of the lowest ranks in all of this unit's Skill Slots

The highest rank first (Fixated Study, Dieci Assoc. South Section 4 Rodion):
```xml
<When condition="On Use"><Discard rank="highest"/></When>
```
**In game:** [On Use] Discard 1 Skill of the highest rank in all of this unit's Skill Slots

At random among the same rank (Unveil, Dieci Assoc. South Section 4 Hong Lu):
```xml
<When condition="On Use"><Discard amount="2" random="true"/></When>
```
**In game:** [On Use] Randomly Discard 2 of this unit's Skills in ascending order of ranks from all of its Skill Slots

Every card it can (Daring Decision, Molar Office Fixer Outis):
```xml
<When condition="On Use"><Discard amount="all" rank="highest"/></When>
```
**In game:** [On Use] Discard this unit's Skills in descending order of ranks from all its Skill Slots

The other card of the same slot (Tsuru-giri, Jeong's Office Rep Ishmael):
```xml
<When condition="On Use"><Discard slot="same"/></When>
```
**In game:** [On Use] If the other Skill in the same Skill Slot is a different Skill, Discard that Skill

Only if it is a given skill (Sparking Spear, Wedge Office Rep Outis):
```xml
<When condition="On Use"><Discard slot="same" skill="High-speed Stabbing"/></When>
```
**In game:** [On Use] If the other Skill in the same Skill Slot is "High-speed Stabbing", Discard that Skill

Insight, "the rank of the last Skill Discarded", as a [custom status](Statuses) (Dieci Association):
```xml
<Status id="insight" name="Insight" kind="neutral" display="potency" max-potency="3">
    <Effect><When condition="On Discard"><Potency set="true">discarded rank</Potency></When></Effect>
</Status>
```
**In game** (its explanation): When Discarding a Skill, set Potency to (Discarded Skill Rank)

A passive that reacts to its own discards and to its allies' (Peering Through a Key, Dieci Assoc. South Section 4 Hong Lu):
```xml
<When condition="On Discard"><Gain status="damage up">discarded rank</Gain></When>
<When condition="On Ally Discard">
    <If condition="discarded rank" more-than="this insight">
        <Then><Gain status="insight">1</Gain></Then>
    </If>
</When>
```
**In game** (passive): When Discarding a Skill, gain Damage Up equal to the Discarded Skill Rank<br>When other allies Discard a Skill, if the Discarded Skill Rank is higher than (Insight on self), gain 1 Insight

## Details

- **Order.** With several cards, they go one by one, and each one fires its `On Discard` and `On Ally Discard` before the next. The discarded skill's `On Discard` runs before the unit's statuses, so it reads the value they had before (with Insight: "Insight x N%" uses the old Insight).
- **In the log** there is no line of its own: what it gives goes with the line of the skill that discards.
- **`discarded rank`** only works inside `On Discard` and `On Ally Discard`.

## Errors when loading

- In an `Always`: `<Discard> does not work inside an Always: it would discard again on every check.`
- At `Turn Start`: `<Discard> does not work at Turn Start: the cards are still being chosen.`
- In an E.G.O: `<Discard> does not work in an E.G.O.`
- `slot="same"` outside a skill's own Effect: `<Discard slot="same"> only works in the <Effect> of a skill (not of a coin, a passive or a status): it is about the slot of that skill.`
- `slot="same"` with `rank`, `amount` or `random`: `<Discard slot="same"> does not take rank, amount or random: it discards the other card of the slot.`
- `skill` without `slot="same"`: `<Discard skill="..."> only works with slot="same": the other card of the slot has to be that skill.`
- A wrong `amount`: `<Discard amount="0">: a number, 1 or more, or "all".`
- `On Discard` in a coin: `On Discard does not work in a coin (nor in a <Use>'s Effect): it fires in the skill discarded, its passives and its statuses.`
- `On Ally Discard` in a skill or a coin: `On Ally Discard does not work in a skill or a coin: it fires in passives and statuses.`
- `discarded rank` in another trigger: `'discarded rank' only works in <When condition="On Discard"> or "On Ally Discard": the rank of the skill discarded.`

## See also

- [When](When): the triggers.
- [Values](Values): `discarded rank`.
- [Potency and Count](Potency-and-Count): `<Potency set="true">`.
- [Use](Use): the dashboard cards at `Turn Start`.
