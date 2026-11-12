# Assist Attack

**Assist Attack** is a status: *"If unit A applies this effect to unit B: Unit B follows up with an Unopposed Attack with its Skill 1 against the same enemy unit A attacked with its Skill."* Unit A is the unit that gave the status (with [Inflict](Inflict) or [Gain](Gain)); unit B is the one that has it. When A's attack ends, B spends 1 of it and attacks that enemy **one-sided**, with one of its own skills, **without using a card**. Three pieces of the XML make it:

| Piece | Where | What it does |
|---|---|---|
| `assist attack` | A game status, given with [Inflict](Inflict) | Skill 1 of the holder, at unit A's Attack End (The Pequod Captain Ishmael). |
| `<AssistAttack/>` | First in the `<Effect>` of a [custom status](Statuses) | Makes that status an Assist Attack, with the skill and the moment you choose. |
| `On Assist Attack End` / `On Assist Attack Fail` | [When](When) triggers, for unit A | Fire when the Assist Attack it ordered is complete, or when it fails. |

The game has several of them, all with the same rules; only the skill and the moment change:

| Status | Identity | B attacks with | When | Against |
|---|---|---|---|---|
| Assist Attack | The Pequod Captain Ishmael | Skill 1 | A's Attack End | A's main target |
| Target Spotted | Full-Stop Office Rep Hong Lu | Skill 2 | A's Attack End | A's main target |
| Melee Support | Full-Stop Office Fixer Heathcliff | The 'Melee Support' skill | A's Skill End | The enemy that attacked A |
| Exalted Command | The Lord of Hongyuan Hong Lu | Base Skill 3 | A's Attack End | A's main target |
| Your Will Guides My Blade | The Lord of Hongyuan Hong Lu (Heishou Keenclaw, a Clashable Counter) | Skill 1 | A's Attack End (of its counter-attack) | A's main target |

## Rules

- **Each activation spends 1** of the status. B attacks one-sided (an Unopposed Attack, a `MOVE` in the combat log), after the step in which A's attack or skill ended. It **does not use a card**: "does not affect Unit B's upcoming Skills list".
- **Only unit A sets it off.** The status remembers the last unit that gave it to B: if C gave it, A's attacks don't fire it.
- **The enemy:** the one A attacked (or the one that attacked A, with `at="skill end"`). If it is no longer alive, B attacks **another random enemy**.
- **If B can't act** when its turn comes (staggered, panicking, or it fell after A's attack ended) or is not on the field, it doesn't attack, the status is **not spent**, and A's `On Assist Attack Fail` fires. An ally that had already fallen when A's attack ended is skipped: no attack and no `On Assist Attack Fail`.
- **If no enemy is left alive**, nothing happens: no attack, the status is not spent, and no `On Assist Attack Fail`.
- **If B doesn't have the skill** (a Skill 3 not unlocked, a skill name it doesn't have), nothing happens (no attack, and no `On Assist Attack Fail` either) and the status is not spent: "Does not activate if affected ally's Skill 3 is not unlocked".
- **Several allies** with an Assist Attack from A attack in dashboard order.
- **They can chain:** B's own Attack End can set off an Assist Attack that B gave to someone else. Like [Use](Use), at most 10 per step.
- The damage estimates the player sees when choosing skills don't count them.
- Give these statuses `kind="neutral"`: they are orders, not buffs, so they must not count among the positive or negative statuses. See [Statuses](Statuses).

## Syntax

### The game status

`<Inflict status="assist attack">1</Inflict>`: Skill 1 at unit A's Attack End. Max 1, gone at the end of the turn, neutral.

**In game** (its explanation):<br>
If unit A applies this effect to unit B: Unit B follows up with an Unopposed Attack with its Skill 1 against the same enemy unit A attacked with its Skill<br>
\- Activates at unit A's Attack End<br>
\- The Skill used as an Assist Attack does not affect Unit B's upcoming Skills list<br>
\- Max Stack: 1<br>
\- Expires at Turn End

### `<AssistAttack>`

| Attribute | Required | Meaning |
|---|---|---|
| `skill` | No | The holder's skill: `1`, `2` or `3` (default `1`), the attack skill in that place, not counting extra skills (`equivalence`); the base one, not a skill swapped by `<Use replace>`. Or the `name` of one of the holder's skills (`Melee Support`, usually an extra skill). |
| `at` | No | When B attacks. `attack end` (default), `skill end` or `combat start` (see below). |

| `at` | B attacks | Against |
|---|---|---|
| `attack end` | When the attack of A's skill ends. | A's main target. |
| `skill end` | When a skill of A in which an enemy attacked it ends: a Guard or an Evade when the attack it defended against ends; a clashable defense or an attack when its clash ends; a Counter when its counter-attack ends. A one-sided attack has no Skill End (nobody attacked it). | That enemy: "against the same enemy that attacked Unit A". |
| `combat start` | Right after `Combat Start`, before the first step. It needs no unit A. | A random enemy. |

### The triggers

Both fire on **unit A**: in the skill whose end set off the Assist Attack, A's active passives, its custom statuses and the triggers granted to it. `target` is the enemy attacked (so `<Use targets="target">` goes against it), and `<If condition="trigger status" status="..." equals="1">` tells which status it was. They never fire for `at="combat start"`.

| Trigger | When it fires |
|---|---|
| `On Assist Attack End` | The Assist Attack is complete: B's attack ended and B can still act (after any Counters that answered it). "After Exalted Command is complete". |
| `On Assist Attack Fail` | B didn't get to attack (it can't act or is not on the field), or it fell or was staggered before finishing. "If the combo Identity is Staggered or defeated before Exalted Command is complete". |

## Examples

The game status, on a skill (Pursue Them to the End!, The Pequod Captain Ishmael). See [ForEach](ForEach) for `right ally` and [Chance](Chance) for a `percent` that is a value:
```xml
<Skill name="Pursue Them to the End!" base="4" coin="4" offense-mod="3" sin="pride" skillType="attack" attackType="pierce" amount="2">
    <Effect>
        <When condition="On Use">
            <ForEach group="right ally">
                <Chance percent="highest resonance * 20"><Inflict status="assist attack">1</Inflict></Chance>
            </ForEach>
        </When>
    </Effect>
    ...
</Skill>
```
**In game:** [On Use] For the ally on its immediate right (on the Dashboard): every Reson. of the highest Reson. adds 20% chance to give 1 Assist Attack

A custom status that attacks with Skill 2 (Target Spotted, Full-Stop Office Rep Hong Lu):
```xml
<Status id="target spotted" name="Target Spotted" kind="neutral" display="count" max-count="1" turns="1">
    <Effect><AssistAttack skill="2"/></Effect>
</Status>
```
Given only to one Identity, with the [If](If) condition `ally identity`:
```xml
<When condition="On Use">
    <ForEach group="other allies" maxOccurs="1">
        <If condition="ally identity" identity="Full-Stop Office Fixer Heathcliff" equals="1">
            <Then><Chance percent="highest resonance * 25"><Inflict status="target spotted">1</Inflict></Chance></Then>
        </If>
    </ForEach>
</When>
```
**In game:** [On Use] For up to 1 other ally: if they are Full-Stop Office Fixer Heathcliff, every Reson. of the highest Reson. adds 25% chance to give 1 Target Spotted

At Skill End, with a named skill (Melee Support, Full-Stop Office Fixer Heathcliff). "Melee Support" is an extra skill of Hong Lu (`equivalence="Take the Shot"`):
```xml
<Status id="melee support" name="Melee Support" kind="neutral" display="count" max-count="1" turns="1">
    <Effect><AssistAttack skill="Melee Support" at="skill end"/></Effect>
</Status>
```
**In game** (its explanation):<br>
If unit A applies this effect to unit B: Unit B follows up with an Unopposed Attack with the 'Melee Support' Skill against the same enemy that attacked Unit A<br>
\- Activates at Unit A's Skill End<br>
\- The Skill used due to this effect does not affect Unit B's upcoming Skills list

Heathcliff's defense, Combat Poise (an Evade), requests it in its own Effect:
```xml
<When condition="On Use" max-times="1" limit="per turn">
    <ForEach group="other allies" maxOccurs="1">
        <If condition="ally identity" identity="Full-Stop Office Rep Hong Lu" equals="1">
            <Then><Inflict status="melee support">1</Inflict></Then>
        </If>
    </ForEach>
</When>
```
When the attack Combat Poise evaded ends, Hong Lu attacks that enemy with Melee Support.

The triggers, on a skill (Answer Me, Heishou Packs, The Lord of Hongyuan Hong Lu). `exalted command` is `<AssistAttack skill="3"/>` (neutral, max-count 1, turns 1); `unrelenting storm` (positive, max-count 2) counts the Exalted Commands each Heishou got, so nobody gets a third. Without a Heishou to command, the [ForEach](ForEach)'s `<Else>` runs:
```xml
<When condition="Attack End" max-times="1" limit="per turn">
    <ForEach group="other allies" where="staggered = 0 and panic = 0 and count:unrelenting storm &lt; 2" order="count:unrelenting storm" maxOccurs="1">
        <If condition="ally trait" trait="Heishou Pack" equals="1">
            <Then>
                <Inflict status="unrelenting storm">1</Inflict>
                <Inflict status="exalted command">1</Inflict>
            </Then>
        </If>
        <Else><Use skill="Lonesome Stand: Sacrifice to Claim The Garden" targets="target"/></Else>
    </ForEach>
</When>
<When condition="On Assist Attack End">
    <If condition="trigger status" status="exalted command" equals="1">
        <Then><Use skill="I Carve the Path of a Lord" targets="target"/></Then>
    </If>
</When>
<When condition="On Assist Attack Fail">
    <If condition="trigger status" status="exalted command" equals="1">
        <Then><Use skill="Lonesome Stand: Sacrifice to Claim The Garden" targets="target"/></Then>
    </If>
</When>
```
**In game:**<br>
[Attack End] For the other ally not Staggered and not in Panic with less than 2 Unrelenting Storm and the lowest Unrelenting Storm: if they are Heishou Pack, give 1 Unrelenting Storm and 1 Exalted Command; if there is none, use 'Lonesome Stand: Sacrifice to Claim The Garden' as an Unopposed Attack against the target (once per turn)<br>
[On Assist Attack End] If it comes from Exalted Command, use 'I Carve the Path of a Lord' as an Unopposed Attack against the target<br>
[On Assist Attack Fail] If it comes from Exalted Command, use 'Lonesome Stand: Sacrifice to Claim The Garden' as an Unopposed Attack against the target

At Combat Start, against a random enemy (The Heishou Lord, a passive of The Lord of Hongyuan Hong Lu). Two `hidden="true"`, neutral statuses: `heishou command` is `<AssistAttack skill="1" at="combat start"/>` and `heishou command s3` is `<AssistAttack skill="3" at="combat start"/>`:
```xml
<When condition="On Ally Substitute" or="On Ally Return">
    <ForEach group="targets">
        <ForEach group="targets" max-times="2" limit="per battle">
            <If condition="ally trait" trait="Heishou Pack" equals="1">
                <Then><Heal sp="20"/><Inflict status="heishou command s3">1</Inflict></Then>
                <ElseIf condition="ally trait" trait="Jia Family" equals="1">
                    <Then><Heal sp="20"/><Inflict status="heishou command s3">1</Inflict></Then>
                </ElseIf>
            </If>
            <Else><Heal sp="10"/><Inflict status="heishou command">1</Inflict></Else>
        </ForEach>
    </ForEach>
</When>
```
**In game:**<br>
On Ally Substitute or On Ally Return: For each target: for each target (max 2 times per target):<br>
• If they are Heishou Pack, heal 20 SP and inflict 1 The Heishou Lord<br>
• Else, if they are Jia Family, heal 20 SP and inflict 1 The Heishou Lord<br>
• Otherwise, heal 10 SP and inflict 1 The Heishou Lord

The ForEach's `max-times` counts per unit, so each Heishou or Jia gets the 20 SP and Skill 3 version twice per combat, and the normal one after that. The outer ForEach is there so that the inner `<Else>` has a unit to heal.

A status with `at="combat start"` reads, in its explanation:<br>
Combat Start: use Skill 1 as an Unopposed Attack against a random enemy<br>
\- The Skill used due to this effect does not affect this unit's upcoming Skills list

## Details

- **Text:** the explanation of a custom status is generated from its `<AssistAttack>` (see the examples). The triggers read as their name: `[On Assist Attack End] ...`.
- **`skill="1"`, `"2"`, `"3"`** are the holder's attack skills in that place: extra skills (`equivalence`) don't count, and a skill swapped with `<Use replace>` doesn't either (the base one attacks).
- **A status given by another unit** replaces unit A: only the last one that gave it sets it off.
- **Kind:** Assist Attack statuses, and `hidden="true"` helper statuses like The Heishou Lord's, should be `kind="neutral"`.
- **Fails to load:**
  - `<AssistAttack>` outside a custom status: `<AssistAttack> only works in the <Effect> of a <Status> (Status.xsd): it makes that status an Assist Attack.`
  - A number other than 1-3 in `skill`: `<AssistAttack skill="4">: use 1, 2 or 3 (Skill 1, 2 or 3 of the holder), or the name of one of its skills.`
  - An `at` that is not `attack end`, `skill end` or `combat start` (a schema error).

## See also

- [Effects](Effects) · [Assist Defense](AssistDefense) · [Inflict](Inflict) · [When](When) · [Use](Use) · [ForEach](ForEach) · [Statuses](Statuses) · [Skills](Skills)
