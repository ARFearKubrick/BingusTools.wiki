# Creating a new Identity or E.G.O

**New…** in the top bar creates an Identity or an E.G.O, depending on the kind chosen next to it (**ID** or **E.G.O**).

## A new Identity

1. Choose **ID** in the top bar and press **New…**.
2. Write the **folder name**, which is also the Identity's name: for example `LCB Sinner Hong Lu`.
3. Choose the **sinner**. It is filled in from the open Identity, or from the end of the name.

The editor copies the template to `Identities/<Sinner>/<Name>/` and opens it.

The template comes with three attack skills, a Guard and a passive, all with empty names and zero stats, so it is **not valid yet** and has no zip. Fill it in; the status bar says what is still missing. The zip is created the first time you save it while it is valid (see [Saving](Saving)).

## A new E.G.O

1. Choose **E.G.O** in the top bar and press **New…**.
2. Write the **folder name**, which is also the E.G.O's name (the name of its Awakening): for example `Crow's Eye View`.
3. Choose the **sinner** and the **grade** (ZAYIN, TETH, HE, WAW or ALEPH).

The editor copies the template to `EGO/<Sinner>/<Name>/`, fills in the name, sinner and grade, and opens it.

The E.G.O template is **already valid**, so it is saved with its zip straight away. It has:

- one Awakening with one coin;
- a cost of 1 Wrath and 10 SP;
- one passive with an empty `Combat Start`;
- no Corrosion and no abnormality.

## Names must be unique

The name cannot be repeated, not in another sinner and not between Identities and E.G.O: the game serves the files of both by their name. If it is taken, the editor says *There is already an identity or E.G.O called X.*

## Next steps

1. **Images:** put the pictures in the package's `images/` folder, or drag them into the [Images](Images) panel, and give each slot its picture.
2. **Data:** HP, speed, defense, resistances and traits ([Editing an Identity](Editing-an-Identity)), or the cost, grade and resistances of an E.G.O ([EGO](EGO)).
3. **Skills and passives:** [Skills](Skills), [Passives](Passives), and their logic in [Effects](Effects).
4. **Animations:** in the [Animator](Animator).
5. **Save.**

## See also

- [Saving](Saving) · [Images](Images) · [Animator](Animator)
