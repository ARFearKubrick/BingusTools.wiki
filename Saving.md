# Saving

**Save** (or **Ctrl+S**) writes your changes. Until then nothing touches the disk, and the window title shows a `*`.

## What it writes

1. **The folder:** `identity.xml` (or `EGO.xml`), and the images you renamed, moved or copied in [Images](Images).
2. **The zip**, if the Identity or E.G.O is **valid**: `<Identity>.zip` (or `<E.G.O>.zip`), the file the game loads.
   - Only the files you changed are replaced in it; the rest stays as it was (the Animator does the same with `sprites.json`).
   - It is written to a temporary file first and then put in place, so a failure never leaves a half-written zip.
   - If there was no zip yet, it is created with the whole folder (except `animator.json` and the file types a package does not accept).

The status bar then says **Saved in the folder and in X.zip**.

## When it is not valid

If the Identity or E.G.O does not validate (the status bar is red), the editor warns you first and offers **Save only the folder**:

- **Why:** the game loads every zip when it starts, and a broken one would stop it from loading (an E.G.O would break the combat when it is equipped).
- **The zip** stays at its last valid version. The status bar says **Saved only in the folder (not valid: the zip was not touched)**.
- **When it is valid again,** the next save brings the zip up to date: the XML, the images that changed, and the files you deleted meanwhile.

> [!TIP]
> You can save a half-finished Identity as often as you like: the game keeps using the last version that worked.

## Your XML stays as you wrote it

The editor only changes what you edit. It keeps:

- comments, indentation and line endings;
- the `id:` prefix;
- the order and spacing of the attributes;
- how each empty element was closed (`<Coin/>` or `<Coin></Coin>`), while its attributes do not change.

Saving without changes leaves the file identical, byte for byte. What you do edit is written cleanly:

- an effect you rewrite comes out with one line per element;
- a new element gets the same indentation as its siblings.

So you can keep editing the XML by hand in another editor too, and the Identity editor will not mess it up.

## Reload

**Reload** reads the Identity or E.G.O again from disk. If there are unsaved changes, it asks first: **Save**, **Discard** or **Cancel** (see [Window overview](Window-Overview#unsaved-changes)).

## See also

- [Window overview](Window-Overview) (the status bar) · [Images](Images) · [Creating a new Identity or E.G.O](Creating-New)
