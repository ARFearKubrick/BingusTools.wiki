# Use

Uses one more coin or one more skill. In **coin mode** it adds an extra toss of a coin at the end of the skill ("Reuse this Coin"). In **skill mode** it uses a skill of the Identity as an extra attack, instead of the current skill, as an extra defense, or swaps the cards of the dashboard for the turn.

## Syntax

| Attribute | Required | Meaning |
|---|---|---|
| `coin` | No | **Coin mode.** The coin of the current skill to use again, from 1 (`coin="2"`: "Coin 2"). In a coin, `<Use/>` with neither `coin` nor `skill` is that same coin. |
| `skill` | No | **Skill mode.** The `name` of a skill of the same Identity, or `this` (the skill being used). In a skill's own `<Effect>`, `<Use/>` with nothing is `this`. |
| `replace` | No | Skill mode. `true`: the skill is used **instead of** the current one. |
| `targets` | No | Skill mode. Who the skill attacks: `random` (default: a random living enemy), `target` (the target of the trigger; in Enemy Attack End, the attacker) or `selected` (the unit of the current [ForEach](ForEach)). |
| `animation-id` | No | Coin mode. The animation of the extra coin (one of `sprites.json`). Without it, the original coin's. |
| `as` | No | Skill mode. The type of skill it is used as, whatever its own: `attack`, `guard`, `evade` or `counter`. |
| `max-times` | No | Only with `as="counter"` (without `replace`): how many times that Counter can activate this turn. Default 1. |
| `from` | No | Only at Turn Start, with `replace`: the `name` of the skill whose dashboard cards are swapped. |
| `slot` | No | Only at Turn Start, with `replace`: `leftmost`, only the cards of the leftmost slot. |

**Content:** optionally, an `<Effect>` with more `<When>`s. They only apply to that extra coin, or to that use of the skill. Their lines are marked `Reuse - `: "[Reuse - On Hit] ...".

`coin` and `skill` can't go together. `replace`, `targets`, `as`, `max-times`, `from` and `slot` are only for skill mode; `animation-id` only for coin mode.

## Examples

### Coin mode

Reuse this coin:
```xml
<When condition="Heads Hit">
    <Use/>
</When>
```
**In game:** [Heads Hit] Reuse this Coin

A chain, up to 9 more tosses (Fishrioso, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="On Hit" max-times="9">
    <If condition="user status" status="fish" more-than="0">
        <Then><Gain status="fish">-1</Gain><Use/></Then>
    </If>
</When>
```
**In game:** [On Hit] If this unit has Fish, lose 1 Fish and reuse this Coin (max 9 times per skill)

Two coins of the skill, from the skill's own `<Effect>` (on a skill with 2 coins):
```xml
<When condition="On Use">
    <Use coin="1"/>
    <Use coin="2"/>
</When>
```
**In game:** [On Use] Use Coin 1 and 2 an additional time

With an `<Effect>` of its own, only for the extra toss:
```xml
<When condition="Heads Hit">
    <Use>
        <Effect>
            <When condition="On Hit"><Inflict status="bleed">2</Inflict></When>
        </Effect>
    </Use>
</When>
```
**In game:** [Heads Hit] Reuse this Coin<br>[Reuse - On Hit] Inflict 2 Bleed

With another animation (Deflect, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="On Hit" max-times="99">
    <If condition="user status" status="readiness" more-than="0">
        <Then><Use animation-id="s5c1"/></Then>
    </If>
</When>
```
**In game:** [On Hit] If this unit has Readiness, reuse this Coin (max 99 times per skill)

### Skill mode

Another skill as an extra attack (End-stop Stab, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="Heads Hit">
    <Use skill="Deflect" targets="target"/>
</When>
```
**In game:** [Heads Hit] Use 'Deflect' as an Unopposed Attack against the target

(Without `targets`: "Use 'Deflect' as an Unopposed Attack", on a random enemy.)

The same skill again, from the skill's own `<Effect>`:
```xml
<When condition="Attack End">
    <Use/>
</When>
```
**In game:** [Attack End] Use this Skill 1 more time

Instead of the current skill, before the clash (Enjamb, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="Before Use">
    <If condition="user status" status="readiness" more-than="0">
        <Then><Use skill="Enjamb Enjamb" replace="true"/></Then>
    </If>
</When>
```
**In game:** [Before Use] If this unit has Readiness, activate as 'Enjamb Enjamb'

Instead of the current skill, in the middle of the attack:
```xml
<When condition="Heads Hit">
    <Use skill="Deflect" replace="true"/>
</When>
```
**In game:** [Heads Hit] Activate 'Deflect' instead

From a passive, once per battle (passive "Start", John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="Combat Start" max-times="1" limit="per battle">
    <Use skill="Starting Thrust" targets="random"/>
</When>
```
**In game:** Combat Start: Use 'Starting Thrust' as an Unopposed Attack (once per battle)

An extra Counter for the turn:
```xml
<When condition="Combat Start">
    <Use skill="Deflect" as="counter" max-times="2"/>
</When>
```
**In game** (in a passive): Combat Start: Use 'Deflect' as Counter (Activates from the leftmost Skill Slot. Activates 2 times per turn.)

On a unit picked by a [ForEach](ForEach):
```xml
<When condition="Combat Start">
    <ForEach group="all enemies" order="random" maxOccurs="1">
        <Use skill="Deflect" targets="selected"/>
    </ForEach>
</When>
```
**In game** (in a passive): Combat Start: For a random enemy: use 'Deflect' as an Unopposed Attack on them

### Turn Start: swapping the dashboard cards

Swap the cards of one skill (passive "Ready", John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="Turn Start">
    <If condition="user status" status="readiness" more-than="0">
        <Then><Use skill="Delete" replace="true" from="Guard" as="attack"/></Then>
    </If>
</When>
```
**In game:** Turn Start: If this unit has Readiness, turn 'Guard' into 'Delete' this turn

Swap the front card of the leftmost slot, whatever it is (passive "Fish", John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<When condition="Turn Start">
    <Use skill="Fishrioso" replace="true" slot="leftmost"/>
</When>
```
**In game:** Turn Start: Turn the Skill in this unit's leftmost Slot into 'Fishrioso' this turn

Without `slot`: "Turn the Skill in each of this unit's Slots into 'Fishrioso' this turn". With `from` and `slot`: "Turn 'Deflect' in this unit's leftmost Slot into 'Fishrioso' this turn".

## Details

### Coin mode

- The coin is added **at the end** of the coins of this use of the skill. Other uses of the same skill (another slot) are not affected.
- **When it is tossed depends on the trigger:**
  - from Before Use or On Use: before the clash, so the extra coin also clashes (and can be broken);
  - from Before Attack: only in the attack;
  - from a hit (On Hit, Heads Hit...): **once per toss** of that coin, even if it hits several units, and only if some target is still alive. The text does not say this; it is implied.
- The extra coin has the effects of its coin **plus** the `<When>`s of the `<Effect>` of the `<Use>`, only on that toss.
- The Attack End of the coins fires once per coin, even if it was tossed twice.
- Only in a skill or a coin. In a passive it fails to load: `<Use coin="..."> only works in a skill or a coin: it uses a coin of the skill being used.`
- `coin` must exist: `<Use coin="3">: "Downward Slash" has coins 1 to 1.`

### Skill mode

- **Without `replace`** (and without a defensive `as`): an unopposed attack **after** the current step (after its Attack End and its Counters), from the slot that asked for it (from a passive, the first slot), if the unit can act and is on the field. It runs its own Before Use, On Use and On Unopposed Attack.
  - It always counts as an **attack**, whatever its type ("the Skill activated with this effect counts as an Attack Skill").
  - It is not a card: it is not discarded and does not count for Resonance.
  - With Attack Weight, it hits more units: with `random`, that many random enemy slots; with `target` or `selected`, that unit plus the ones the game would pick.
  - If the unit in `targets` is no longer alive, nothing happens.
- **With `replace="true"`**, instead of the current skill:
  - at Combat Start, Before Use or On Use: the slot changes skill before the clash ("activate as 'X'"). If it changed in Before Use, the On Use that runs is the new skill's;
  - in an attack trigger (Before Attack, a hit...): the current skill stops (no more coins, no Attack End) and the other one is used after the step ("Activate 'X' instead").
- **`as`:** the skill is used as that type, and everything that looks at the type follows it (whether it attacks, Counters, Bleed, Attack/Defense Power Up...). Without `as`: with `replace`, the new skill's type; without it, `attack`.
- **`as="guard"`, `"evade"` or `"counter"` without `replace`:** only at Combat Start. The unit has that defense for the turn, in its leftmost slot, and it defends against any attack on the unit. It is not a card. `max-times` sets how many times that Counter can activate this turn, once per enemy skill that hits the unit (default 1).
- **An E.G.O can only use itself** (`skill="this"`) or its own coins.
- In a passive, `skill` is required, and `this` is not allowed (a passive has no skill of its own).

### Turn Start

- `<Use skill="X" replace="true">` in a `<When condition="Turn Start">` changes the **dashboard cards for this turn**: they are shown and used as X. The deck does not change; the swap ends with the turn. When chosen, X is used and the original card is discarded.
- **With `from="Y"`:** the cards of skill Y (front, back and defense cards; with `slot="leftmost"`, only those of the leftmost slot).
- **Without `from`:** the front card (the bottom one) of each slot, whatever skill it is (with `slot="leftmost"`, only the leftmost slot). Never the back card or the defense card.
- If X is an attack placed on the defense card (`from="Guard"` with `as="attack"`, like "Delete" above), it is played as an attack: it attacks and clashes.
- It works in a passive, and also in the `<Effect>` of a [custom status](Statuses) (the only `<Use>` allowed there).
- At Turn Start nothing else is allowed: `replace="true"` is required, and the `<When>` must be Turn Start alone (no `or`).

### Extra skills (`equivalence`)

A skill that only appears through `<Use>` (like "Enjamb Enjamb" or "Delete" above) has `equivalence="..."` in its `<Skill>`: the `name` of the Identity skill it goes with. It is shown under that skill on the Identity page and has its level (an extra skill of S3 is an S3). It does not decide which cards a Turn Start `<Use>` swaps (that is `from`). An `equivalence` that is not the name of another skill fails to load. See [Skills](Skills).

### "Does not activate on Reuse"

What an extra coin or a used skill does:

- **never uses another skill**, so two skills can't use each other forever;
- **reuses coins as usual** inside a used skill: a skill used this way can reuse its own coins (once per toss);
- **an extra coin reuses a coin again only if its `<When>` has `max-times`**: that makes a chain, up to `max-times` ("Reuse this Coin (max 5 times)"). Without `max-times`, "reuse this Coin" happens once and the extra coin does not reuse itself.
- At most **10 extra coins** per use of a skill, and at most 10 used skills per step, whatever the XML says.

### When choosing skills

If a `replace` of the chosen skill would already happen against its target (from its Combat Start, Before Use or On Use), the card glows and the damage estimate is the one of the other skill. The estimates do not see the extra coins.

### Fails to load

- Inside an `Always`: `<Use> does not work inside an Always: it would be used again on every check.`
- Inside the `<Effect>` of another `<Use>`: `<Use> does not work inside the <Effect> of another <Use>: what an extra coin or a used skill does doesn't use anything.`
- `coin` and `skill` together: `<Use> takes coin or skill, not both.`
- `animation-id` in skill mode: `<Use animation-id="..."> is for a coin (coin="..."): a skill has its own.`
- Coin mode with skill attributes: `<Use coin="..."> does not take replace, as, max-times, from, slot or targets: those are for a skill.`
- A skill that does not exist: `<Use skill="Nothing">: there is no skill with that name ("Downward Slash", "Upward Slash", "Drilling Stab", "Evade").`
- In a passive without `skill`: `<Use> in a passive needs skill="...": the name of the skill it uses.`
- `targets="selected"` outside a ForEach: `<Use targets="selected"> only works inside a <ForEach>: it attacks the unit of the loop.`
- `max-times` without `as="counter"`: `<Use max-times="..."> is for as="counter" without replace, 1 or more: how many times that Counter can activate this turn.`
- A defensive `as` outside Combat Start: `<Use as="counter"> without replace only works at Combat Start: the unit has that defense for the turn.`
- At Turn Start without `replace`: `<Use> at Turn Start only changes the dashboard cards: replace="true", in a <When condition="Turn Start"> alone.`
- `from` or `slot` outside Turn Start: `<Use from="..."> and slot="..." only work at Turn Start with replace="true": they are about the dashboard cards.`

## See also

- [Effects](Effects) · [When](When) · [ForEach](ForEach) · [Skills](Skills) · [Passives](Passives) · [EGO](EGO) · [Statuses](Statuses) · [Assist Attack](AssistAttack)
