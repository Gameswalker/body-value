[README.md](https://github.com/user-attachments/files/36992614/README.md)# Foundry VTT: Body Value module

For D&D 5e (2024 rules). Version 0.15.3 (`module.json`), written against dnd5e 6.1.2 source. **Everything up to 0.12.12 has been tested in Foundry and is working. 0.13.0 to 0.15.3 have been fully tested in Foundry yet.** bars.mjs was written outside this chat. 0.9.0 was a clean release after the first Forge install failed because the release carried the manual-install `module.json`.

## What was asked, in order

 1. Add a Body value. Damage goes temp HP, then HP, then Body.

 2. Healing restores Body too. The first version healed HP first.

 3. Healing order changed to Body first, then HP.

 4. Unconscious at 0 Body, not at 0 HP.

 5. Only player characters have Body.

 6. Add a toggle to turn the Body rule on and off.

 7. Make the toggle per character as well.

 8. Save this chat as a `.md` file.

 9. Damage typed in the sheet's HP box should reach Body.

10. Damage from the Always HP module should reach Body.

11. No death saves while HP is 0 but Body is above 0, including the tray that pops open by itself.

12. Show a dark red damage popup when Body damage is done.

13. Build Always HP's job into the module so the Always HP module isn't needed.

14. Add a middle-mouse canvas ruler (no Ctrl/right-click interference), with distance text scaling up when zoomed out, staying up until tapped or replaced, and clearing if distance is 0.

15. Let the GM change how long pop-up notification messages stay on screen, default 0.205 seconds.

16. Fast token movement: dragged tokens jump to the destination without animating (GM setting, on by default).

17. Body states: below full but 75% or more gives -1 to attack rolls and ability checks, 50% to under 75% gives -2, under 50% makes the character incapacitated and prone.

18. Add a GM option to turn on the attack card feature; when enabled, skip pre-attack roll options.

19. Make the applied state on attack cards a toggleable **Applied ✓** button, and list each target (small icon + name, one per row) under the card contents.

20. On a miss, still show `0`–`2` damage multiplier controls (defaulting to `0`) and allow retargeting when clicking tokens, including already-selected tokens.

21. Add an **Again** button on attack cards to re-roll the attack on a new card (keeping the original targets if present), exclude the attacker from targets, add damage resistance/immunity checks (½ for resistance, 0 for immunity), and use a single card-level **Apply Damage** / **Applied ✓** button for all targets.

22. Move the attack roll to the left (green on hit, bright green on crit, red on miss) with the base damage total to the right and a hover tooltip showing the die breakdown (e.g., `1d8 (4) + 1 + 2 + 1d4 (2) = 9`).

23. Add area effect cards (`area.mjs`): auto-roll spell damage (with dice-roll hover breakdown) and per-target saving throws (Adv / Dis / Re-roll), show inline die roll and bonus, allow targeting the caster, show `0`–`2` damage multipliers, preserve existing saves on retarget (only rolling for newly added targets), guard against `NaN` totals, and apply resistance/immunity and save multipliers.

24. Simplify area effect cards: remove spell-casting/template overrides, `Region` auto-placement, and the **Remove Region** button; rely on selected/targeted tokens.

25. Add generic `damage.onSave` handling (`area.mjs`, `rolls.mjs`) verified against *Fireball* (`"half"`) and *Sacred Flame* (`"none"`), so save-for-0 spells default to `0` on a successful save instead of `½` or `¼`.

26. Make the HP panel smaller: skull left of the down arrow, heart right of the up arrow, no spacing above "Select a token", arrows and Amount bar at 2/3 size (0.12.1).

27. Fix attacks not working for players (0.12.2). Likely cause, from the code: a player with no target was blocked, and the warning vanished after the 0.205 second notification time.

28. Let players left-click any NPC to target it, and show a "Click on target" pop-up instead of a warning (0.12.3).

29. Let players apply damage for their own attacks (0.12.4).

30. Let players change targets for their own attacks (0.12.5).

31. Attack cards: add **Normal** (uses the first die) before Advantage and **Re-roll** (rolls the first die again) before Crit, with smaller text so all five fit (0.12.6).

32. Apply damage without a damage type so dnd5e doesn't halve it again, and show the resisted type (0.12.7).

33. Fix the ½ button not lighting up when damage was halved (0.12.8).

34. Give mixed damage a row of 0 to 2 buttons per damage type, and make the buttons smaller (0.12.9).

35. Attack rolls with left Alt held have advantage, with left Ctrl disadvantage (0.12.10).

36. Let players use the Normal to Crit buttons on their character's rolls (0.12.11).

37. Attack or ability use with nothing to choose goes straight to the roll and card (0.12.12).

38. When a spell is cast, recalculate the attacker's to-hit bonus and the targets' AC and resistances on the last attack card (0.13.0).

39. Add a small bonus box (-99 to 99) beside the attack total; entering a value, even 0, recalculates the chance to hit (0.13.0).

40. Fix Apply Effect doing nothing when a player casts Shield (0.13.1).

41. Fix self abilities still targeting an enemy and party buffs not reaching friendly tokens; let players change targets for abilities and spells (0.14.0).

42. Players could only target themselves with spells: left-click to change target, Shift+left-click to add, magenta hex outline on player targets, removed once applied (0.15.0).

43. Player heals (Healing Word) work on targeted tokens (0.15.1). Longstrider confirmed working.

44. Clear player targets and magenta hex outlines when another card is created; left-clicking an empty hex clears all targets and outlines; left-clicking your own token targets it (0.15.2).

45. Fix **Again** button to keep current targets without asking for a target again, and always show the usage prompt for spells with a template even if they can't be upcast (0.15.2).

46. Allow players to apply damage for spells, abilities, and area effect cards via the GM client; remember the last non-friendly target(s) with > 0 HP as a fallback for new non-buff, non-heal spells or attacks (0.15.2).

47. Show small `0`, `¼`, `½`, `1`, and `2` multiplier buttons for each damage type per target on both area effect and weapon attack cards for both GM and players, accurately highlighting the current effective multiplier (including `½` for resistance on **Again** cards) (0.15.2).

48. Turn the **Use Body rule** world setting and per-character **Body** checkbox off by default (`body.mjs`), gate **No Aura** on **Use Body rule** being enabled, and gate the player click-target cursor and magenta hex outlines (`targets.mjs`) on both **Use Body rule** and **Body Value roll cards** being enabled (0.15.2).

## Rules as built

| Situation | Result | 
| ----- | ----- | 
| Damage | Temp HP, then HP, then Body | 
| Healing | Body first, then HP | 
| 0 HP, Body above 0 | Still conscious | 
| 0 Body | Unconscious | 
| Body healed | Dark green +N floats over the token | 
| Body damaged | Dark red -N floats over the token | 
| No Aura ticked (GM only, requires Use Body rule) | Max HP equals character level | 
| 0 HP, Body above 0 | Death saves hidden (sheet and Always HP) | 
| Always HP "full" | Refills HP and Body | 
| HP panel (GM and owners) | Compact 190px window for selected tokens, one row: kill (skull), damage (down), Amount, heal (up), full heal (heart) | 
| Middle-mouse drag | Draws a canvas ruler that stays up until tapped or replaced; clears on tap or 0 distance; label scales inversely with zoom (0.75×–4×) | 
| Notification time (GM setting) | Foundry pop-up messages last 0.205 seconds by default, changeable for everyone | 
| Fast token movement (GM setting) | Moved tokens jump to the destination with no animation | 
| Body 75% to 99% | \-1 to attack rolls and ability checks (automatic effect) | 
| Body 50% to 74% | \-2 to attack rolls and ability checks | 
| Body under 50% | Incapacitated and prone | 
| Token bar (characters with Body) | One bar: Body (green, gold, red as it drops), then HP, grey missing segments, then temp HP | 
| Roll cards (GM setting) | Single-d20 cards with Advantage and Disadvantage; Crit and damage controls are on attack cards only | 
| Attack cards (GM setting) | Skips pre-attack options, left-aligned colored attack roll + right-aligned base damage with breakdown tooltip, asks players with no target to click one, excludes attacker, **Again** re-roll keeping targets without re-prompting, resistance/immunity auto-multiplier, generic `damage.onSave` handling, single card-level toggleable **Apply Damage** / **Applied ✓**, per-type `0`–`2` multipliers for GM and players (miss defaults to `0`), compact target list under the card, and retargeting | 
| Area effect cards (GM setting) | Auto-rolls spell damage (with dice-roll hover breakdown at the top of the card), adds selected/targeted tokens (or remembered living non-friendly targets) with inline saving throw die roll + bonus, Adv / Dis / Re-roll buttons, preserves existing saves on retarget, generic `damage.onSave` multiplier (`0` on `"none"`, `½` on `"half"`, `¼` with resistance + save, `0` on immunity), `NaN`-safe totals, per-type `0`–`2` multipliers for GM and players, and card-level **Apply Damage** / **Applied ✓** | 
| NPCs and monsters | Normal D&D rules | 
| World setting off (default) | Normal D&D rules for everyone; No Aura, player click-targeting, and magenta hex outlines are off | 
| Character checkbox off (default) | Normal D&D rules for that character | 

Maximum Body is the highest roll of the 1st-level class’s hit die plus the Con modifier (d10 and Con +3 gives 13). It updates when Con changes. A character with no class gets 10.

## Roll & attack cards (`rolls.mjs`)

Resistance was tested in Foundry and works correctly.

* **World setting — Body Value roll cards (`rollCards`, GM):** On by default. Rolls attacks, ability/skill/tool checks, and saving throws on a single-d20 chat card with **Advantage** and **Disadvantage**. **Crit** and damage buttons appear on attack cards only.

* **World setting — Attack cards (`attackCards`, GM):** On by default. Turns on the attack card feature (requires `rollCards` to be on).

* **No pre-attack options:** When attack cards are enabled, `dnd5e.preRollD20Test` sets `dialog.configure = false` for attacks so pre-attack option pop-ups are skipped.

* **Roll & damage header:** Attack cards align the d20 roll to the left—colored bright green (`#00e676`) for a crit, green (`#2e7d32`) for a hit, and red (`#b02a2a`) for a miss—with the base damage total to the right. Hovering the damage total shows the full die breakdown (e.g., `1d8 (4) + 1 + 2 + 1d4 (2) = 9`, plus crit extra when critting).

* **Targets & retargeting:** Players left-click to target (see **Player targeting** below). A player attacking with no target gets a **Click on target** pop-up with **Cancel**, and the attack rolls once a target is picked. The attacker's token is excluded from targets. The GM can click tokens (including already-selected tokens) to retarget the newest unlocked attack or area card until damage is applied. A compact target list (14px icon + name, one per row) renders under the card contents.

* **Remembered hostile targets (`targets.mjs`):** Remembers the last non-friendly target(s) with HP > 0 and uses them as a fallback when rolling new non-buff, non-heal spells, area effects, or attacks if nothing is currently targeted.

* **Bonus box (0.13.0):** A small box beside the attack total adds -99 to 99 to the roll. Entering a number (including 0), or clearing the box, recalculates the attacker's bonus, each target's AC, resistances and hit or miss; press Enter to recalculate with an unchanged number. The same people who can use the die buttons can use it. It is disabled once damage is applied, and **Again** starts a new card without it. Natural 1, natural 20 and Crit work as before.

* **Recalculation after a spell (0.13.0):** Casting a spell (not an attack spell, which makes its own card) recalculates the newest attack card if no damage has been applied. After that, effects added, changed or removed on the attacker or a target (such as Shield or Bless applied from the spell's card) recalculate it again. Dice already rolled keep their results; a new die such as Bless is rolled once. A GM must be connected. Effects must actually be on the creature. Damage dice are not re-rolled, and area effect cards are not affected. Cards made before 0.13.0 update AC and resistances only.

* **Self spells (0.13.1):** Spells that affect only the caster, such as Shield, record the caster's token as the target on the spell card. Before, an enemy still targeted was recorded, and a player's **Apply Effect** did nothing because they don't own it.

* **Player targeting (0.15.2, `targets.mjs`):** Active only when both **Use Body rule** (`enabled`) and **Body Value roll cards** (`rollCards`) are enabled. Left-click any visible token (including your own) to target it; Shift+left-click adds or removes any visible token. A plain left-click on an empty hex clears all targets and their outlines. The new targets go to your newest attack, area, spell, ability or healing card until it is applied or locked. This replaces the **Change target** buttons.

* **Outlines (0.15.2, `targets.mjs`):** Tokens targeted by a player have a magenta hexagon, visible to everyone, only when both **Use Body rule** and **Body Value roll cards** are enabled. Turning either setting off clears all existing outlines immediately. Targets and outlines are also cleared when that player's card is applied, when another card is created for that player, or on a plain left-click on an empty hex.

* **Buffs on allies (0.14.0):** On a spell or ability card with effects, players get **Apply (effect name)**, carried out by the GM's client, so a GM must be connected. It reaches friendly tokens and tokens the player owns; the GM applies effects to others.

* **Player damage & healing (0.15.2):** Players get **Apply Damage** on spell/ability damage cards and area effect cards as well as **Apply Healing** on healing cards, all carried out by the GM's client (so a GM must be connected). Body is healed first, as usual.

* **Self abilities (0.14.0):** Also covers abilities with range Self and no other target type, and their healing or damage rolls.

* **Die buttons:** **Normal**, **Advantage**, **Disadvantage**, **Re-roll**, **Crit**. Re-roll keeps the Advantage or Disadvantage choice and the second die, and clears a forced Crit. All are disabled once damage is applied.

* **No-choice use:** the usage pop-up is skipped unless there is more than one spell slot level available, another amount to choose, active concentration that could be replaced, or the spell has a template. Default costs are then spent without asking. Damage and healing abilities roll without their pop-up.

* **Attack keys:** Hold left Alt for advantage or left Ctrl for disadvantage when rolling an attack (including **Again**). Both together roll normally. The key is remembered through the **Click on target** pop-up. The card's die buttons can still change it.

* **Who can use the die buttons:** the GM, whoever made the roll, and owners of the rolling character (their click is carried out by the GM's client, so a GM must be connected).

* **Resistance, immunity, save-for-0 & miss damage:** Cards work out immunity (`0`), resistance (`½`) and vulnerability (`2`) for each damage type from `traits.di`, `dr` and `dv`, including bypasses such as magic weapons, then apply a plain number with no damage type so dnd5e does not adjust it again. The GM sees a **Resisted / Immune / Vulnerable** line under each target. Both GM and players get a compact row of `0`, `¼`, `½`, `1`, and `2` buttons per damage type per target, accurately highlighting the current effective multiplier (even when small damage floors to `0` on a hit). Flat damage reductions such as Heavy Armor Master are not applied. Uses `getSaveSuccessMult(activity)` reading `activity.damage.onSave` (with `_source` and `toObject()` fallbacks) so `"none"` / `"0"` / unset defaults to `0` on a save while `"half"` yields `0.5`. On a miss with damage dice, the `0`–`2` multiplier buttons still appear with the default set to `0` (unless manually overridden).

* **Card-level Apply Damage & Again:** The GM, or the player who made the attack, can apply (a player's click is carried out by the GM's client, so a GM must be connected). Only the GM can uncheck it. One **Apply Damage** / **Applied ✓** button applies damage across all targets on the card; the GM clicking **Applied ✓** unchecks it so damage can be applied again. The **Again** button re-rolls the attack onto a new card while preserving the original card's targets (refreshing AC and resistance highlights) and skipping the **Click on target** prompt.

## Area effect cards (`area.mjs`)

* **World setting — Area effect cards (`areaCards`, GM):** On by default (requires `rollCards` to be on). Does not alter spell casting, template prompts, or create Foundry `Region` documents.

* **Auto-rolled damage & header tooltip:** Automatically rolls the spell/activity's damage (falling back to evaluating damage parts directly if `activity.rollDamage` returns empty) and displays the base damage total at the top right of the card (`Dmg: 15`) with a hover tooltip showing individual die rolls and bonuses (e.g., `5d6 (1, 2, 3, 4, 5) + 1 = 15`).

* **Targets & saving throws:** Adds selected tokens (or user targets, or remembered living non-friendly targets for players), allowing the caster to be targeted. Each target row rolls its saving throw automatically and shows the die roll, bonus, and total inline (e.g., `14 + 3 = 17 (Save)`) with **Adv**, **Dis**, and **Re-roll** buttons.

* **Preserved saves on retarget:** Retargeting keeps existing targets' saving throws, modes, and manual multipliers intact; saves are only rolled for newly added targets.

* **Multipliers & `NaN` guards:** Uses `num()`, `didPassSave()`, and safe `sum()` reductions to prevent `NaN` damage totals. Uses `getSaveSuccessMult(activity)` reading `activity.damage.onSave` (`"half"` → `0.5`, `"none"` / `"0"` / unset → `0`), verified against *Fireball* (`"half"`) and *Sacred Flame* (`"none"`). Stacks with resistance (`0.25` on resistance + half-damage save) and immunity (`0`), with per-damage-type `0`, `¼`, `½`, `1`, `2` override buttons visible and usable by both GM and players.

* **Card controls:** Includes a card-level **Apply Damage** / **Applied ✓** toggle (usable by GM and card author via GM query) and GM **🔒 Locked / 🔓 Retarget** button.

## HP panel (`panel.mjs`)

* Toggle with **Alt+H**. **Show HP panel on load** is a per-user setting, on by default.

* With one token selected it shows the name, Body / HP / temp HP numbers and a health bar. It acts on every selected token the user is GM or owner of.

* Press Enter in Amount to damage; `+N` then Enter heals.

* Full heal refills HP and Body and removes Dead. Kill sets HP and Body to 0, and marks tokens without Body as Dead.

## Spell points (0.10.4, confirmed working in Foundry)

* GM-only checkbox on each character sheet, off by default.

* Maximum points = total cost of the character's spell slots (1st 2, 2nd 3, 3rd 5, 4th 6, 5th 7, 6th 9, 7th 10, 8th 11, 9th 13). Pact slots are left alone.

* Shown as a blue bar with current / maximum inside next to the label.

* 3rd-level upcast was greyed out in the cast window (no slots left). Fixed in 0.10.4, which keeps slots full for spell point characters; confirmed working in Foundry.

* Extra points box beside the bar (up to 3 digits) adds to the maximum (0.10.6, confirmed working in Foundry).

* Casting spends points instead of a slot. A long rest refills them.

* Not enforced: the DMG limit of one slot each of 6th level and higher per long rest.

* Remove any old spell points item from characters and disable dnd5e-spellpoints; a leftover item was behind the sheet still showing 4.

* Point values follow misthero's dnd5e-spellpoints module (MIT).

## Body bar (0.10.5, confirmed working in Foundry)

Short bar beside the Body label with current / maximum inside. Its colour runs from green at full Body to red at 1.

## Ctrl+click boxes (0.10.7, confirmed working in Foundry)

The Body, No Aura and Spell Points checkboxes only change, on or off, while Ctrl is held.

## How it hooks in

`Actor5e#applyDamage` takes damage from temp HP and HP and discards the excess. The `dnd5e.preApplyDamage` hook runs just before the save, so the module changes that same update. Chat card damage, token HP bar edits and Iris Rolls buttons use this path.

Two paths skip it, so the module handles them separately:

* **Sheet HP box:** `-N` and `+N` entries are sent through `applyDamage`. A plain number just sets HP.

* **Always HP:** it saves HP itself, so the module wraps its functions. An Always HP update could break this.

## Install

Default folder: `%localappdata%\FoundryVTT\Data\modules`. Restart Foundry after replacing the files.

Put all nine files (`body.mjs`, `targets.mjs`, `rolls.mjs`, `area.mjs`, `panel.mjs`, `ruler.mjs`, `bars.mjs`, `spells.mjs`, and `module.json`) in `Data/modules/body-value/`, then enable the module in the world. On The Forge, zip the folder and upload it with the Import Wizard.

### module.json

This is the release copy, with the `manifest` and `download` links The Forge needs. For a manual install into the `modules` folder, the same file without the `url`, `manifest`, `download` and `description` lines also works.

```
{
  "id": "body-value",
  "title": "Body Value",
  "version": "0.15.2",
  "compatibility": {
    "minimum": "14",
    "verified": "14"
  },
  "relationships": {
    "systems": [
      {
        "id": "dnd5e",
        "type": "system"
      }
    ]
  },
  "esmodules": [
    "body.mjs"
  ],
  "description": "Body value for D&D 5e characters: damage goes temp HP, HP, then Body.",
  "url": "https://github.com/gameswalker/body-value",
  "manifest": "https://github.com/gameswalker/body-value/releases/latest/download/module.json",
  "download": "https://github.com/gameswalker/body-value/releases/latest/download/module.zip"
}

```
