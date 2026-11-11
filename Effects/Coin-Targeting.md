# Coin Targeting

By default, each coin of a skill with Attack Weight hits **all** its living targets (the main target first). Four empty tags change who each coin hits: `<Unfocused/>` for the whole skill, and `<SingleTarget/>`, `<SubTargets/>` or `<AllTargets/>` for one coin.

## Syntax

They have no attributes and no content. They go **first** in the `<Effect>`, before its `<When>`s (an `<Effect>` can have only the tag). Their text is the first line of the description.

| Tag | Where | Each coin hits |
|---|---|---|
| `<Unfocused/>` | The `<Effect>` of a skill | One random living target of the skill |
| `<SingleTarget/>` | The `<Effect>` of a coin | Only the main target |
| `<SubTargets/>` | The `<Effect>` of a coin | Every target except the main one |
| `<AllTargets/>` | The `<Effect>` of a coin | Every target |

They only matter for skills with an Attack Weight above 1. With a single target, they change nothing.

## Unfocused

Unfocused Volley: each coin hits **one** random target among the living targets of the skill (the main one included). The first coin tossed in the attack hits the main target, if it is alive.

### Examples

On a skill (Fishrioso, John Limbus Yi Sang, a test Identity not included in BingusTools):
```xml
<Unfocused/>
<When condition="Always">
    <ClashPower>this fish * 2</ClashPower>
</When>
```
**In game:** Unfocused Volley<br>Clash Power +(Fish on self * 2)

In game, "Unfocused Volley" is shown as a keyword, with its icon and its tooltip.

### Details

- The damage and the On Hit of the coin only go to the unit it hit.
- "First coin tossed" means the first one that is actually tossed in the attack: if coin 1 broke in the clash, coin 2 hits the main target.
- A coin with its own tag (`<SingleTarget/>`, `<SubTargets/>` or `<AllTargets/>`) does its own thing, even in an Unfocused skill. `<AllTargets/>` is the way to have one coin of an Unfocused skill hit everybody.
- Coin Start, Current Coin Attack End and Attack End still see all the living targets.
- **Fails to load** in a coin, a passive or a status: `<Unfocused/> only works in the <Effect> of a skill (not of a coin, a passive or a status).`

## SingleTarget

The coin hits only the main target. If the main target is no longer alive, it hits one of the other targets at random.

### Examples

On a coin:
```xml
<SingleTarget/>
<When condition="On Hit">
    <Inflict status="bleed">2</Inflict>
</When>
```
**In game:** This Coin hits only a single Target (prioritizes the main target)<br>[On Hit] Inflict 2 Bleed

## SubTargets

The coin hits every living target of the skill except the main one.

### Examples

On a coin:
```xml
<SubTargets/>
<When condition="On Hit">
    <Inflict status="bleed">2</Inflict>
</When>
```
**In game:** This Coin hits all targets other than the main target<br>[On Hit] Inflict 2 Bleed

### Details

- **With no other target alive,** the coin is still tossed (its power counts for the next coins), but it hits nobody: no damage and no On Hit. Its Current Coin Attack End still fires, and `prev-coin hit` is 0 for the next coin.
- The damage estimate shown when choosing a skill (against the main target) does not count the damage of these coins.

## AllTargets

The coin hits every living target of the skill. This is what coins already do without `<Unfocused/>`, so it is only useful inside an Unfocused skill.

### Examples

On a coin:
```xml
<AllTargets/>
```
**In game:** This Coin hits all targets

An Unfocused skill whose last coin hits everybody:
```xml
<Skill name="..." attackWeight="3" ...>
    <Effect><Unfocused/></Effect>
    <Coin animation-id="s3c1"/>
    <Coin animation-id="s3c2"><Effect><AllTargets/></Effect></Coin>
</Skill>
```

## Details

- **One per coin:** a coin can only have one of `<SingleTarget/>`, `<SubTargets/>` and `<AllTargets/>`. Two fail to load: `A coin can only have one of <SingleTarget/>, <SubTargets/> and <AllTargets/> (it has <SingleTarget/> and <AllTargets/>).`
- **Only in a coin:** the three coin tags fail to load in a skill, a passive or a status: `<SubTargets/> only works in the <Effect> of a coin (not of a skill, a passive or a status).`
- **Before the `<When>`s:** written after a `<When>`, the schema rejects it: `The element 'Effect' has invalid child element 'SubTargets'. List of possible elements expected: 'When'.`
- Only one of each: `<Unfocused/>` can't be repeated in the same `<Effect>`.
- To change the damage against the sub-targets ("Deal -50% damage against sub-targets"), use a [DamageBonus](DamageBonus) inside `<ForEach group="sub-targets">`, in an `Always`.
- In the game, a coin that hits another target is seen moving to that target.

## See also

- [Effects](Effects) · [Skills](Skills) · [When](When) · [ForEach](ForEach) · [DamageBonus](DamageBonus) · [AttackWeight](AttackWeight)
