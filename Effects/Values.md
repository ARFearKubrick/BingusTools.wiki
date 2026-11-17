# Values

A **value** is a number the game works out when the effect runs: a plain number (`2`) or an expression (`target sinking / 3`, `this speed`, `clash count`). This page lists everything you can write where a value is expected, and every `condition` of an [If](If).

Values go in:

- the amount of [Inflict](Inflict), [Gain](Gain) and [Reduce](Reduce) (as content or in `value`);
- `hp` and `sp` of [Heal](Heal), the amount of [ExtraDamage](ExtraDamage) and of the [Power](Power)s (`CoinPower`, `BasePower`, `FinalPower`, `ClashPower`), [AttackWeight](AttackWeight), [DamageBonus](DamageBonus), [DamageTaken](DamageTaken) and [Speed](Speed);
- `more-than` and `less-than` of an [If](If);
- the amount of a [Field](Field) and the `max` of a [Consume](Field);
- inside a custom status, the amount of `<Potency>` and `<Count>` ([Potency-and-Count](Potency-and-Count)).

## Syntax

A value is one of these:

| Form | Example | Meaning |
|---|---|---|
| A number | `2`, `-5` | That number. |
| `<unit> <stat>` | `this speed`, `target sp`, `selected sp-prev` | A [stat](#stats) of a [unit](#units). |
| `<unit> <status>` | `target sinking`, `this poise` | The Potency of that status on the unit, 0 if it doesn't have it. For a status that only shows a Count (Haste, Protection, a custom status with `display="count"`), its Count. |
| `<unit> <status> count` | `target burn count`, `this poise count` | The Count of that status on the unit. |
| `field <status>`, `field <status> consumed` | `field bloodfeast` | A [field status](Field): its value (0 if it isn't active), or what every unit has consumed of it this combat. |
| `<unit> <status> consumed` | `this bloodfeast consumed` | What that unit has consumed of a [field status](Field) this combat. |
| `consumed` | `consumed / 5` | **Only inside the `<Then>` of a [Consume](Field):** how much it consumed. |
| `targeting <unit>` | `targeting this`, `targeting target`, `targeting ally` | How many Skills of **other** units target that unit this turn (main target or extra; each slot counts once; defenses count too). |
| A battle value | `highest resonance`, `clash count`, `damage dealt` | A value that is not about a unit. See the [battle values](#battle-values). |
| `status potency`, `status count` | `status count / 2` | **Only in the Effect of a custom status:** the Potency / Count of that status on its holder. The description shows them as X and Y. See [Statuses](Statuses). |
| Several of the above joined with `+`, `-`, `*` and `/`, and parentheses | `target sinking / 3`, `turn + 1`, `this poise + target tremor`, `target tremor * target tremor count`, `(this poise + target tremor) / 6` | Arithmetic between numbers and values: two statuses of different units, the Potency and the Count of one status... **Spaces around the operator.** `*` and `/` go before `+` and `-`; use parentheses for anything else. Division rounds down. See [Arithmetic](#arithmetic). |

### Units

| Unit | Who it is |
|---|---|
| `this`, `user` | The owner of the effect (the unit with the skill, coin or passive; the holder of a custom status). |
| `ally`, `selected` | The unit of the current [ForEach](ForEach) loop. Nothing outside a ForEach. |
| `target` | The target of the trigger: the unit being hit, the attacker in `Before Getting Hit`... (see [When](When)). If there are several, the first one. |

### Stats

| Stat | Meaning |
|---|---|
| `hp` | Current HP. |
| `hp%` | HP as a % of Max HP (0-100). |
| `maxhp` | Max HP. |
| `hp-prev` | HP at the start of the turn. |
| `hp-lost-last` | HP lost during the previous turn (hits and effects; what the Shield stopped doesn't count). 0 on the first turn. |
| `sp` | Current SP (-45 to 45). |
| `sp-prev` | SP at the start of the turn. |
| `speed` | The Speed rolled this turn. |
| `negatives` | How many different negative statuses it has. |
| `shield` | Its Shield. |
| `staggered` | 1 if it is Staggered, 0 if not. |
| `panic` | 1 if it is in Panic, 0 if not. |
| `reson` | Its highest Resonance this turn (how many skills of that sin its side chose). 0 in `Turn Start`. |
| `a-reson` | Its highest Absolute Resonance this turn (the length of its streak, 3 or more); 0 if none, and 0 in `Turn Start`. |
| `attack-damage` | The damage it took from the attack being resolved (back to 0 when each attack on it starts). |
| `retreats` | How many times it has retreated in this combat ([Retreat](Retreat)). |
| `away-turns` | The turns of its last absence from the field, in the reserve or retreated; 0 if it was never away. It keeps the value once back. |
| `targeting` | Only in `where` and `order` of a [ForEach](ForEach): how many Skills of other units target it this turn. As a value, write `targeting <unit>`. |
| `team trait:<trait>`, `alive trait:<trait>`, `defeated trait:<trait>` | How many allies have that `<Trait>` (see `team trait` and the others under [Condition values](#condition-values)), as a value: `alive trait:blade lineage / 3` reads "(# of Blade Lineage allies on the field / 3)". Without the `:` and the trait, it fails to load. |
| `count:<status>`, `potency:<status>` | Only in `where` and `order` of a [ForEach](ForEach): the Count or the Potency of that status on the unit (0 if it doesn't have it): `count:unrelenting storm`. Unique statuses of that kind count too. As a value, write `<unit> <status> count` or `<unit> <status>` (see [above](#syntax)). |

### Battle values

| Value | Meaning |
|---|---|
| `highest resonance` | The highest Resonance of this side this turn. |
| `turn` | The turn number (the first is 1). |
| `clash count` | The clash rounds of the skill in use: during the clash, the current round; when attacking afterwards, how many it had; unopposed, 0. |
| `clash won` | 1 while the skill in use attacks after winning its clash, 0 otherwise. |
| `stagger by damage` | Only in `When Staggered` ([When](When)): 1 if damage staggered the unit (a hit or an effect's damage), 0 if a raised threshold did (Tremor Burst, a winning Clashable Guard, [StaggerThreshold](StaggerThreshold)). |
| `discarded rank` | Only in `On Discard` and `On Ally Discard` ([Discard](Discard)): the rank (1-3) of the discarded skill. `<Gain status="damage up">discarded rank</Gain>` reads "gain Damage Up equal to the Discarded Skill Rank". |
| `threshold raised` | Only in `On Tremor Burst` and `On Trigger Tremor Burst` ([When](When#tremor-burst)): how much the Tremor Burst raised the Stagger Threshold (0 if there were no thresholds left). `value="threshold raised / 4"` reads "for every 4 Stagger Threshold raised". |
| `gained potency`, `gained count` | Only in `On Gain` ([When](When#on-gain)): the Potency / Count the unit has just gained. |
| `unopposed` | 1 while the skill in use attacks without a clash, 0 otherwise. |
| `skill pierce`, `skill slash`, `skill blunt` | 1 if the skill in use is of that attack type, 0 otherwise. |
| `alive allies` | Living units on the field on this unit's side, itself included. |
| `alive enemies` | Living units on the field on the other side. |
| `backup allies` | Units of this side waiting to enter: the reserve and the ones that retreated and will come back. |
| `backup enemies` | The same, on the other side. |
| `coin heads`, `coin tails` | 1 if the coin being resolved landed Heads / Tails, 0 otherwise. |
| `coin crit` | 1 if the coin being resolved is a Critical Hit (Poise), 0 otherwise. |
| `prev-coin heads`, `prev-coin tails` | 1 if the previous coin of this skill's attack landed Heads / Tails. |
| `prev-coin hit` | 1 if the previous coin hit at least one target. |
| `damage dealt` | The damage of the hit being resolved. 0 outside a hit. |
| `target weak` | 1 if the target is Weak or Fatal to the skill's attack type or sin. |
| `target main` | 1 if the target is the main target of the skill in use, 0 if it is a sub-target. |
| `skill targets` | How many different targets the skill in use has. |
| `skill rank` | The rank of the skill in use: 1, 2 or 3 (Skill 1, 2, 3). |
| `skill coins` | How many Coins the skill in use has. |
| `win rate` | The clash win rate of the skill in use, 0-100. |

See the [condition table](#condition-values) for exactly when each one is set.

## Examples

A number:
```xml
<When condition="On Hit">
    <Inflict status="sinking">2</Inflict>
</When>
```
**In game:** [On Hit] Inflict 2 Sinking

A status on the target, divided, with a cap (`x / N` reads "for every N"):
```xml
<When condition="On Hit">
    <Inflict status="burn" value="target sinking / 3" max="5"/>
</When>
```
**In game:** [On Hit] Inflict 1 Burn for every 3 Sinking on target (max 5)

Two statuses of different units, added up (Sparking Spear, Wedge Office Rep Outis):
```xml
<When condition="On Use">
    <CoinPower max="2">(this poise + target tremor) / 6</CoinPower>
</When>
```
**In game:** [On Use] Coin Power +1 for every 6 (Poise on self + Tremor on target) (max 2)

The Potency times the Count of one status (Transpierce, Wedge Office Rep Outis):
```xml
<When condition="Always" label="On Use">
    <DamageBonus max="100">target tremor * target tremor count</DamageBonus>
</When>
```
**In game:** [On Use] Deal +(Tremor on target x Tremor Count on target)% damage (Max 100%)

The Count of a status:
```xml
<When condition="On Hit">
    <Inflict status="burn">target burn count</Inflict>
</When>
```
**In game:** [On Hit] Inflict (Burn Count on target) Burn

A stat of the target:
```xml
<When condition="On Hit">
    <Heal sp="target sp / 2"/>
</When>
```
**In game:** [On Hit] Heal SP by (the target's SP / 2) (rounded down)

A percentage of the damage (`* N / 100` reads as "N% of"):
```xml
<When condition="On Hit">
    <Heal hp="damage dealt * 30 / 100"/>
</When>
```
**In game:** [On Hit] Heal by 30% of damage dealt

```xml
<When condition="On Hit">
    <ExtraDamage type="slash">damage dealt * 20 / 100</ExtraDamage>
</When>
```
**In game:** [On Hit] Deal 20% of damage dealt as extra Slash damage

A battle value, on a passive:
```xml
<When condition="Combat Start">
    <Gain status="poise" value="highest resonance" max="7"/>
</When>
```
**In game:** Combat Start: Gain (highest Resonance) Poise (max 7)

A battle value in a power, in a skill's own Effect:
```xml
<When condition="Before Attack">
    <FinalPower>clash count</FinalPower>
</When>
```
**In game:** [Before Attack] Final Power +(Clash Count)

Skills targeting this unit, on a passive:
```xml
<When condition="Combat Start">
    <Gain status="protection" value="targeting this"/>
</When>
```
**In game:** Combat Start: Gain (the number of Skills targeting this unit) Protection

The unit of a [ForEach](ForEach), on a passive:
```xml
<When condition="Turn End">
    <ForEach group="all allies">
        <Heal sp="ally negatives"/>
    </ForEach>
</When>
```
**In game:** Turn End: For each ally: heal SP by (their negative status effects)

A value on the right of an [If](If):
```xml
<When condition="On Hit">
    <If condition="target hp" less-than="this hp / 2">
        <Then><Inflict status="bleed">2</Inflict></Then>
    </If>
</When>
```
**In game:** [On Hit] If the target's HP is lower than (this unit's HP / 2), inflict 2 Bleed

## Condition values

The `condition` of an [If](If) is **one value from this fixed list** (no arithmetic, no `this`: the owner is `user`). The right side (`more-than`, `less-than`) can be any value from above. In the table, *the unit* is the target, the owner (`user`) or the unit of the ForEach (`ally`).

| Value | Meaning |
|---|---|
| `target status`, `user status`, `ally status` | The sum of the Potency (or the Count, with `count="true"`) of the statuses in `status="..."` on that unit (`status="burn+sinking"`). |
| `target hp%`, `user hp%`, `ally hp%` | HP as a % of Max HP (0-100). |
| `target maxhp`, `user maxhp`, `ally maxhp` | Max HP. |
| `target sp`, `user sp`, `ally sp` | SP (-45 to 45). |
| `target speed`, `user speed`, `ally speed` | The Speed rolled this turn. |
| `target negatives`, `user negatives`, `ally negatives` | How many different negative statuses it has. `more-than="0"` reads "has negative status effects". |
| `target hp`, `user hp`, `ally hp` | Current HP. Against `user hp-prev`: whether it lost HP this turn. |
| `target hp-lost-last`, `user hp-lost-last`, `ally hp-lost-last` | HP lost during the previous turn (what the Shield stopped doesn't count). `equals="0"` reads "took no damage last turn". |
| `target shield`, `user shield`, `ally shield` | Its Shield. |
| `target staggered`, `user staggered`, `ally staggered` | 1 if it is Staggered, 0 if not. `equals="1"` reads "is Staggered". |
| `target panic`, `user panic`, `ally panic` | 1 if it is in Panic, 0 if not. To leave out units in Panic from a ForEach, `where="panic = 0"` is simpler. |
| `target reson`, `user reson`, `ally reson` | Its highest Resonance among the skills it chose this turn; 0 without skills. Set when the combat phase starts: 0 in `Turn Start`. |
| `target a-reson`, `user a-reson`, `ally a-reson` | Its highest Absolute Resonance this turn (the length of its streak, 3 or more); 0 if none. 0 in `Turn Start`. |
| `target attack-damage`, `user attack-damage`, `ally attack-damage` | The damage it took from the attack being resolved. With `group="attacked"` and `more-than="0"`: "they took damage from the attack". |
| `target trait`, `user trait`, `ally trait` | 1 if the unit has the `<Trait>` in `trait="..."` (not case-sensitive), 0 if not. |
| `target retreats`, `user retreats`, `ally retreats` | How many times it has retreated in this combat. `equals="0"` reads "has not Retreated this Encounter": a [Retreat](Retreat) only once. |
| `target away-turns`, `user away-turns`, `ally away-turns` | The turns of its last absence from the field (in the reserve or retreated). As a value: "this unit's turns spent in Retreat or as a Backup unit". |
| `targeting target`, `targeting user`, `targeting ally` | How many Skills of other units target that unit this turn. Counted when the combat phase starts: 0 in `Turn Start`. `more-than="2"` reads "is targeted by 3+ Skills". |
| `target weak` | 1 if the target is Weak or Fatal (resistance above 1) to the attack type **or** the sin of the skill in use, 0 if not (or without a skill). |
| `target main` | 1 if the target is the main target of the skill in use, 0 if it is a sub-target (or without a skill). Useful in the On Hit of an Unfocused skill or a `<SubTargets/>` coin (see [Coin-Targeting](Coin-Targeting)). |
| `highest resonance` | The highest Resonance of the player this turn. With `is="absolute"`: whether it is Absolute. |
| `turn` | The number of the turn being played (the first is 1). |
| `clash count` | Clash rounds of the skill in use: during the clash, the current round; when attacking afterwards, how many it had; in an unopposed attack, 0. |
| `stagger by damage` | Only in `When Staggered`: 1 if damage staggered the unit, 0 if a raised threshold did. `equals="1"`: "Staggered by damage" (see [RecoverStagger](RecoverStagger)). |
| `clash won` | 1 while the skill in use attacks after winning its clash; 0 during the clash, unopposed, or without a skill. `equals="1"`: "in a won clash". |
| `unopposed` | 1 while the skill in use attacks without a clash, 0 otherwise. |
| `alive allies` | Living units on the field on the owner's side, the owner included. |
| `alive enemies` | Living units on the field on the other side. |
| `backup allies` | Units of the owner's side waiting to enter: the reserve and the ones that retreated and will come back. `more-than="0"`: "there are Backup units". |
| `backup enemies` | The same, on the other side. `equals="0"`: "the enemy has no Backup units". |
| `skill pierce` | 1 if the skill in use is Pierce, 0 if not (or without a skill). In a [Grant](Grant), the skill of the unit that has it. |
| `skill slash` | 1 if the skill in use is Slash, 0 if not. |
| `skill blunt` | 1 if the skill in use is Blunt, 0 if not. |
| `skill targets` | How many different targets the skill in use has (main and extra); 0 without a skill. `more-than="2"`: "this skill has 3+ targets". |
| `skill rank` | The rank of the skill in use among the attack skills of its Identity: 1, 2 or 3 (Skill 1, 2, 3); an extra skill with `equivalence`, the rank of its skill; a defense, an E.G.O or no skill, 0. In the Effect of a custom status, the holder's skill. `equals="1"` reads "the skill is Skill 1"; `more-than="0" less-than="3"`, "the skill is Skill 1 or 2"; `more-than="0"`, "the skill is an Attack Skill". |
| `skill coins` | How many Coins the skill in use has in its XML (not the ones a [Use](Use) adds); 0 without a skill. Reads "# of Coins": `3 / skill coins` is "(3 / # of Coins)". |
| `coin heads` | 1 if the coin of the attack being resolved landed Heads, 0 if not. Valid from its toss until `Heads Attack End` / `Tails Attack End`; 0 in `Coin Start`, `Attack End`, the clash and defenses. In an `Always` it works for [DamageBonus](DamageBonus) and [DamageTaken](DamageTaken) (checked again after the toss), not for that coin's Power, already calculated. |
| `coin tails` | The same, for Tails. |
| `coin crit` | 1 if the coin of the attack being resolved is a Critical Hit (Poise), 0 if not. The crit is rolled once per coin, at its first hit that lands, so it is valid from there until `Heads Attack End` / `Tails Attack End`; 0 in `Coin Start`, `Before Getting Hit`, `Attack End`, the clash, defenses and damage estimates. In an `Always` it works for [DamageBonus](DamageBonus) (checked again right after the crit roll, before that hit's damage): "+60% Damage on Critical Hit". |
| `prev-coin heads` | 1 if the previous coin of this skill's attack landed Heads, 0 if not. Valid from the next coin's `Coin Start` until `Attack End` (there, the last coin tossed). 0 on the first coin, in the clash, in defenses and in damage estimates. Coins broken in the clash don't count. |
| `prev-coin tails` | The same, for Tails. |
| `prev-coin hit` | 1 if the previous coin hit at least one target (if all of them evaded, 0). |
| `damage dealt` | The damage of the hit being resolved (including what the Shield stopped and the overkill). Valid in `On Hit`, `Heads Hit`, `Tails Hit`, `Hit after Clash Win`, the `On Crit`s and `On Kill`; 0 outside a hit. |
| `win rate` | The clash win rate of the skill in use, 0-100: the chance to win the first roll, without ties, the same the player sees on the card (no passives or effects). Calculated when the clash starts, before `Before Use`; 0 outside a clash. With `is`, a word: `is="favored or above"` (see [If](If#values-of-is)). |
| `field status` | The sum of the values of the [field statuses](Field) in `status="..."` (`status="bloodfeast"`); 0 if they aren't active. `more-than="0"` reads "there is 1+ Buffet on the field". |
| `discarded rank` | Only in `On Discard` and `On Ally Discard` ([Discard](Discard)): the rank (1-3) of the discarded skill. `more-than="this insight"`: "if the Discarded Skill Rank is higher than (Insight on self)". |
| `threshold raised` | Only in `On Tremor Burst` and `On Trigger Tremor Burst` ([When](When#tremor-burst)): how much the Tremor Burst raised the Stagger Threshold; in `On Trigger Tremor Burst`, also what the `On Tremor Burst` of the unit bursted raised. |
| `gained potency`, `gained count` | Only in `On Gain` ([When](When#on-gain)): the Potency / Count the unit has just gained with that `Gain` (0 the one it didn't). `more-than="0"` reads "it gives Potency" / "it gives Count". In another trigger it fails to load: `'gained count' only works in <When condition="On Gain">: what the unit has just gained.` |
| `trigger status` | Only in `On Ally Status Damage`, `On Ally Consume` ([When](When#field-statuses)), `On Gain` ([When](When#on-gain)), `On Assist Attack End` and `On Assist Attack Fail` ([Assist Attack](AssistAttack)): 1 if the status that fired it (in `On Gain`, the one gained) is one of `status="..."` (`status="bleed+burn"`, `status="exalted command"`), 0 if not. `equals="1"` reads "it comes from Bleed". |
| `ally identity` | 1 if the unit of the [ForEach](ForEach) is the Identity named in `identity="..."` (not case-sensitive), 0 if not. `equals="1"` reads "if they are Full-Stop Office Fixer Heathcliff". |
| `team identity` | 1 if an Identity named in `identity="..."` (not case-sensitive) is or was on the owner's team in this combat: field or support, alive or defeated. The owner itself counts. |
| `team trait` | How many units of the owner's side have the `<Trait>` in `trait="..."` (not case-sensitive) in this combat: field or support, alive or defeated, the owner included. `more-than="5"` reads "there are 6+ Blade Lineage allies in this Encounter". |
| `alive trait` | How many units alive on the owner's field have that `<Trait>`, the owner included (like `alive allies`). |
| `defeated trait` | How many **other** units of the owner's side with that `<Trait>` have been defeated in this combat. `more-than="2"` reads "3+ other Blade Lineage allies have been defeated". |
| `status potency` | **Only in the Effect of a custom status:** the Potency of that status on its holder. Shown as X. |
| `status count` | **Only in the Effect of a custom status:** the Count of that status on its holder. Shown as Y. |
| `value` | Any [value](#syntax), the one in `value="..."`, an expression too: `<If condition="value" value="this poise + target tremor" more-than="5">` reads "At 6+ (Poise on self + Tremor on target)". See [If](If#any-value-conditionvalue). |

## Arithmetic

- Both sides of an operator can be any value: `this hp-prev - this hp` (the HP lost this turn), `this poise + target tremor`, `target tremor * target tremor count`.
- Parentheses group: `(this poise + target tremor) / 6`, `this poise * (target tremor - 3)`.
- **` - ` inside a status name:** ` - ` is a subtraction only if what follows can start a value (a number, `(`, `this`, `user`, `target`, `ally`, `selected`, `field`, `targeting`, `consumed`, `status` or a battle value). Otherwise it is part of the name: `target tremor - decay` is a status called `tremor - decay`, and `target tremor - decay - 1` is that status minus 1.
- Dividing by a value that turns out 0 gives 0; dividing by the number `0` fails to load.
- **How the description reads it:** `x / N` (x not a number, a division nor something times a number) reads "+1 for every N x" in the Powers, [AttackWeight](AttackWeight), [Speed](Speed), [Inflict](Inflict) and [Gain](Gain): `Coin Power +1 for every 6 (Poise on self + Tremor on target)`. `*` between two values reads `x`, as in the game: `Tremor on target x Tremor Count on target`. Anything else reads as written, between parentheses, with "rounded down" when there is a division.

## Details

- **Spaces around the operator are required.** Without them, it isn't arithmetic: `target sinking/3` is read as a status called `sinking/3`, which nobody has. It doesn't fail to load; the description gives it away: `[On Hit] Inflict (Sinking/3 on target) Burn`.
- **A misspelled stat doesn't fail either:** anything after the unit that is not a stat is read as a status name. `this spd` is the Potency of a status called `spd` (0): `[On Hit] Inflict (Spd on self) Bleed`. Always read the description.
- **Precedence:** `*` and `/` go before `+` and `-`, and operations of the same level run left to right: `damage dealt * 30 / 100` is `(damage dealt * 30) / 100`, `this poise + target tremor * 2` is `this poise + (target tremor * 2)`. To halve rounding up, `(status count + 1) / 2`: without the parentheses it is `status count + 0`.
- **A unit that isn't there** (`target` at `Turn End`, `ally` outside a ForEach) makes the effect do nothing, and an [If](If) comparison false.
- A status value also adds up the **unique** statuses of that kind: with `unique="bleed"`, `target bleed` counts Nails too (see [Statuses](Statuses)). The same goes for the variants of Tremor: `target tremor` counts Tremor - Scorch. `target tremor - scorch` also counts a Tremor - Superposition that carries it ([Convert and Entangle](Amplitude)).
- `sp-prev` and `hp-prev` are not in the condition list; use them on the right side: `<If condition="user hp" less-than="user hp-prev">`.
- In the editor you can type `<` and `>` inside attribute values as they are. In a hand-written XML file they must be `&lt;` and `&gt;`.
- **What fails to load:**
  - An unknown unit: `Unknown unit 'enemy': use this, user, target, ally or selected.`
  - A division by 0: `'target sinking / 0' divides by 0.`
  - A badly written expression: `The value 'this poise + 2 +' is missing a value at the end.`, `The value '(this poise + 2' has a '(' without its ')'.`
  - `condition="value"` without `value`: `<If condition="value"> needs value="...": the value it compares, e.g. value="this poise + target tremor".`
  - No amount: `<Inflict status="bleed"> has no amount: write it as content or in value="...".`
  - `status potency` / `status count` outside a custom status: `'status potency' only works in the <Effect> of a <Status> (Status.xsd).`
  - `threshold raised` in another trigger: `'threshold raised' only works in <When condition="On Tremor Burst"> or "On Trigger Tremor Burst": how much the Tremor Burst raised the Stagger Threshold.`
  - A `condition` that is not in the list (`this speed`, `target sinking`, `user sp-prev`...): `The 'condition' attribute is invalid - The value 'this speed' is invalid according to its datatype 'http://bingus/schemas/code:conditions' - The Enumeration constraint failed.`

## See also

- [Effects](Effects) · [If](If) · [ForEach](ForEach) · [Inflict](Inflict) · [Heal](Heal) · [Power](Power) · [Statuses](Statuses) · [Potency-and-Count](Potency-and-Count) · [Assist Attack](AssistAttack)
