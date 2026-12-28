# Sephiria QoL Mod

- README and patch notes are available in the GitHub repository and are not included in release ZIPs.

[한국어](README_ko.md) · [English](README_en.md) · [日本語](README_jp.md) · [中文](README_zh.md)

## 1.58.0 — 2026-12-26

- A new **Dash attack key** row has been added to the `General` tab, under *Auto dash-attack chain*. While you hold the bound key, you dash and dash attack in turn.
- If no dash is left, it waits until one is ready. It does nothing with weapons that have no dash attack.

## 1.57.2 — 2026-12-20

- Fixed talents bought with *Extra talent points* being removed after restarting the game.
- Fixed the wish fountain window not opening and the Fruit Skewer window showing a raw `{VAL}` for guests when the host has items the guest does not.
- Guests now see a notice when their items differ from the host's.
- When a player without QoL is removed, the host is now told which setting lets them play together.

## 1.57.1 — 2026-11-29

- Updated for Sephiria 1.1.4.
- Fixed buttons of other mods that register options through the game's mod options feature showing up in every tab of the QoL settings window.
- With one-hand controls on keyboard and mouse, *Hold to keep dashing* and *Auto dash-attack chain* now dash toward the mouse cursor, as the game does. The character also no longer keeps walking to the click-to-move destination after such a dash.

## 1.57.0 — 2026-11-02

- Removed the run log. *Keep a run log* in the `Display` tab, *QoL Run Log* in the ESC menu and the `/qol runs` command are gone.
- Run records saved so far (`SephiriaQoL.runs.json`) are left in place and not deleted.

## 1.56.1 — 2026-11-01

- Updated for Sephiria 1.1.1.
- Fixed *Gain EXP and leaves instantly (skip drops)* and *Spread drop creation and processing across frames* doing nothing on game 1.1.1.
- Fixed the slots shown by *Preview the slots the Mystic combo will double* sometimes not matching the slots that actually double on game 1.1.1.
- With *Enable journal bans* on, artifact reward choices now follow game 1.1.1's rules: advanced artifacts whose combo requirement isn't met yet and unique artifacts already at max level no longer appear.
- Fixed miracle choices sometimes coming up short when many miracles are banned with *Enable journal bans*.
- Fixed *Stack picks at the wish fountain* letting you put in artifacts that game 1.1.1 does not allow in the wish fountain.
- Fixed *Auto dash-attack chain* and *Auto special-then-basic attack* sending a dash or special attack when the attack button is used to interact in one-hand controls.
- Rewards from the fountain where you pick EXP, leaves or dice are not affected by *EXP gain multiplier*, *Leaf gain multiplier* or *Gain EXP and leaves instantly (skip drops)*.

## 1.56.0 — 2026-10-18

- Fixed the training dummy's damage meter and the floating damage numbers turning negative when a single hit dealt more than about 2.1 billion. A single hit now stops at `2147483647`, and the meter's total damage and DPS keep climbing past 2.1 billion.
- Also fixed damage numbers turning negative on enemies whose HP goes past 2.1 billion with a large enemy HP multiplier.
- **Training dummy damage scale** has been added to the `Enemies` tab, right under *Keep training dummies from breaking*. Pick x0.1 – x0.000001 and the damage dealt to dummies is shown scaled down by that much on the meter and in the damage numbers. It can be changed during a run.
- The single-hit fix and the display scale follow the host's setting for the whole room, and guests without the mod see the same numbers. The total-damage fix applies on the screen of anyone using the mod.

## 1.55.0 — 2026-09-27

- A new **Reset zoom to 100% key** row has been added to the `Display` tab, right under *Zoom out key*. Pressing the bound key puts the screen zoom straight back to 100% (the game's default).

## 1.54.0 — 2026-09-21

- **Keep training dummies from breaking** has been added to the `Enemies` tab, right under *Ease Blood Festival*. With it on, the dummies in the training ground and at floor entrances / boss doors no longer shatter from a single hit. Hitting them and the damage meter work exactly as before.
- A single hit above 100,000 used to read `99999` on the meter; with this on it shows the real number.
- The host's setting applies to everyone in the room, including guests without the mod.
- The settings file and the run records are now also saved to `Documents\Saved Games\Sephiria`. Both survive an update done by deleting the mod folder and unzipping a new one, and they are restored from that spare copy if the one in the mod folder is damaged.

## 1.53.0 — 2026-09-20

- The `Relief` tab has a new "Ease quest artifact goals" row, just below "Fix the enchant count". It lowers the goal of artifacts that turn into a finished version once their condition is met — Discarded Golden Ring, Rusty Tsuba, Trainee Duelist's Epaulette, Faded Shield Crest, Stiff Crank and Dull Resonance Stone.
- "Complete instantly" turns them into the finished version as soon as they go into your bag. x0.1 to x0.9 multiplies the required count (at least 1), and the artifact's description shows the lowered count. For Dull Resonance Stone, only the part of the required move speed above 100% is lowered.
- An artifact that has already made progress turns into the finished version right away if it has reached the lowered goal.
- Applies to everyone in the room when the host turns it on. Guests with the mod also see the host's count in the artifact description, and even guests without the mod get the host's progress counter and actual goal.

## 1.52.0 — 2026-09-19

- Fixed being thrown outside the map after visiting the shop through the portal from "Guarantee the pocket dimension". Instead of placing a portal on the spot, the mod now makes the floor generate the game's own pocket dimension room. It shows up on the minimap, and the return trip lands you where it should.
- The `Run rules` tab has a new "Guarantee the altar of luck" row below the other encounter guarantees. The chosen floor always gets a room with an altar of luck.
- Below it there is a new "Ban hidden room reward types" checkbox. Turning it on unfolds five rows — EXP chest, breakable pile, money chest, dice, mystic pot — and whatever you check will not appear in hidden rooms. You cannot check all five.
- "Ban hidden room reward types" applies to everyone in the room when the host turns it on. It cannot choose which hidden room appears, only what is placed inside it.
- Added a safety net for floor travel: when the game cannot find a landing spot it used to drop you outside the map, and now it sends you to that floor's starting point instead. This also covers runs that were started on 1.51.0 or earlier.

## 1.51.0 — 2026-09-18

- The `Relief` tab has a new "Free rerolls on the first level-up choice" checkbox, just above "Free miracle rerolls". With it on, the first level-up choice of a run can be rerolled without dice. Later level-up choices cost dice as usual.
- Only available when the QoL mode is `On`. When the host turns it on, it applies to everyone in the room.

## 1.50.1 — 2026-09-17

- Fixed items and tablets in the extra bottom slots added by "Extra inventory slots" disappearing when you quit the game and continued the run.
- Items and tablets already lost in an earlier save cannot be restored.

## 1.50.0 — 2026-09-16

- Fixed "Preview the slots the Mystic combo will double" pointing at the wrong slots after your inventory grew. In a room whose host has it on, Mystic slots are now fixed when the run starts, so they no longer move when you gain slots, and guests see the same slots.
- In the `Convenience only` tier only the preview runs, so the shown slots can still move when you gain slots.

## 1.49.2 — 2026-09-16

- Fixed "Auto special-then-basic attack" repeating only the special attack. The basic attack is now sent 0.1 seconds after the special and the button is held until that attack starts, so the two strictly alternate.

## 1.49.1 — 2026-09-16

- "Auto dash-attack chain" now actually produces dash attacks. While a dash is available no basic attack is let out and [dash → dash attack] repeats; basic attacks carry on only while no dash is left.
- "Auto special-then-basic attack" now keeps chaining while left click is held: [special → basic] repeats for as long as the special attack is available.

## 1.49.0 — 2026-09-16

- The `General` tab has a new "Auto dash-attack chain" checkbox. With it on, holding left click slips a dash in whenever one is ready, so dashes and basic attacks alternate.
- The `General` tab has a new "Auto special-then-basic attack" checkbox. With it on, every left click fires the special attack first. Weapons whose special sets up the next basic attack now run off a single button.
- Both are off by default, and MP, ammo and cooldowns are still checked exactly as the game checks them.

## 1.48.0 — 2026-09-16

- The `Relief` tab has a new "Enable stone tablet engraving from the start" checkbox. With it on, you can engrave tablets in your bag from the start of a run without reaching level 20 of the Survival talent.
- Only the host needs it on, and guests without the mod get it too.

## 1.47.5 — 2026-09-16

- The [General] tab's "Check for updates" row is now a single "Automatic updates" checkbox. With it on (the default) the mod checks for a new version every time you enter the game; with it off nothing is checked on launch and no update window appears. You can still check yourself with `/qol update`.

## 1.47.2 — 2026-09-15

- Release update history is available in the `patchlog` files.
- [Open patch notes] in the settings opens the patchlog for the game language.

## 1.47.1

- Fixed an issue where cleanup could delete a newly installed version and prevent the mod from loading.
- Failed update checks no longer report that the mod is up to date.
- Restart is postponed if a run starts during the countdown. It also waits for other mod downloads.
- Automatic updates now refresh the README and update history.
- Update prompts from multiple mods no longer overwrite each other.

1.46.0: The mod now tells you in game when a new version is out, and lets you pick between **Install now / Later / Skip this version**. What you download takes effect the next time you start the game. The default is "ask, then install", and the `Libs` folder is never touched. In-game verification is pending.

1.45.3: Odner explosion warnings are now a full-QoL setting chosen by the host before a run and locked during the run. Guests wait for host rules; missing rules from older hosts default to off. Update both host and guests to 1.45.3 or later for consistent behavior. Warning colors remain personal settings.

1.45.2: Removed ItemBan scans of all pending rewards on level-up and floor changes. Each reward is checked against current candidates when opened or rerolled; Mind Burden padding still protects against insufficient candidates. No new setting is required. In-game performance gains have not yet been measured.

1.45.1: Odner warnings now follow the actual ground position of each bomb every frame, including sliding after landing. Host target coordinates are no longer required. In-game verification is pending.

1.45.0: Fixed `/gd` and `/givedice` being blocked when dice cheats were allowed but unused. Update the host and both trading players; active cheats or pending cheat rollback block transfers.
Added **Show Odner's explosion range** under Difficulty Relief (off by default). Vanilla warning visuals show the cross explosions, stop at walls, and clear as explosions occur. Since 1.45.3, visibility follows host rules; colors remain personal settings. In-game visuals and live multiplayer have not yet been verified.

1.43.0: Shows which inventory slots the Mystic combo will double, from the moment a run starts and without picking up a single Mystic artifact. Pending slots are written in grey as `x2 (2)` / `x2 (4)`, where the number in brackets is the artifact count that turns that slot on. Nothing is drawn in the lobby and it clears when the run ends. Off by default. In-game validation is pending.

1.42.0: Added run-history inventory scrolling, one-row PgUp/PgDn inventory movement, per-reward reroll limits, typed spawn/health/damage multipliers up to 10000x, split-key HUD hints, and lines to pings from other players. Full-mode-only option titles are yellow. Removed the town talent mirror; mod-granted slots containing items are no longer reclaimed until empty. The reported leftover-state bug remains unconfirmed; in-game validation is pending. Convenience + host uses vanilla lobbies; On uses separate QoL lobbies.

1.41.0: `Hold to keep dashing` now only keeps dashing in combat; outside combat, holding the key gives you the game's normal run. 1.40.2 stops the `Friendly allies` option from removing the vampire bat, which made the blood donation event disappear. 1.40.1 fixes party status panels showing raw color and line-spacing tags for some players.

1.38.0 makes the key-binding rows behave exactly like the game's own `Keyboard` options tab. It also carries everything added in 1.34.0-1.37.0: rooms hidden from players without the mod, the remaining level-up picks counter, merged EXP orbs, separate level-up/potion keys, ignoring the game's zoom effects, and the performance work. Existing settings and run history carry over.

1.40.0 adds three independent checkboxes. All default to off and are set by the host before a run.
* Enemy settings: Keep concurrent enemy limit unscaled — preserves total spawns and retains the original concurrent limit for random waves.
* Run settings: Gain EXP and leaves instantly — preserves distribution and bonuses while skipping drops. Level-ups also happen immediately.
* Run settings: Spread drop creation and processing across frames — creates at most 32 drops/about 2 ms per frame. Health and damage application timing stays unchanged.

**Sephiria QoL** is a comprehensive mod that adds various **quality-of-life features, difficulty adjustments, and other cheat-like features** not natively supported by Sephiria. It is designed for single-player or **multiplayer with other users of the same QoL mod**.

When all features are disabled, the game is designed to behave exactly like the vanilla version.

> **Multiplayer Notice**
> Because the QoL mod includes cheat-like features, using it indiscriminately in multiplayer may be considered hacking. With every feature turned on, **multiplayer with vanilla users is restricted by default**.
> * **When you are the host:** A `[QoL]` marker is appended to the game version, so **your room simply does not appear in the room list of anyone without the mod.** Vanilla users who get in without going through the list (invites, reconnects) are kicked automatically.
> * **When you are a guest:** If you join a vanilla host's room, you automatically leave after 10 seconds.
> * If you want to play with vanilla users, use the **Convenience only** or **Convenience + host** modes described below. Neither is restricted.

---

## Installation

1. Extract the contents of the downloaded archive into the AddOns folder inside your Sephiria installation directory.
2. The path should look like this:
   `.../Sephiria/AddOns/SephiriaQoL/SephiriaQol.dll`

No separate loader has to be installed. The game's built-in add-on loader reads it as is.

> **Your settings and run records are also kept outside the mod folder** (since 1.54.0). `SephiriaQoL.json` and `SephiriaQoL.runs.json` are written to `Documents\Saved Games\Sephiria\` as well, so updating by deleting the mod folder and unzipping a new one no longer resets them.

<img width="394" height="199" alt="image" src="https://github.com/user-attachments/assets/adeca4bc-74d6-486e-8807-376b18a8f211" />

---

## Configuring Options

Press `ESC` during the game to open the **pause menu**. You will find three new entries: **[QoL Settings] · [QoL Info] · [QoL Run Log]**.

<img width="739" height="804" alt="image" src="https://github.com/user-attachments/assets/0f6b618a-b376-4010-a474-622e3dad7902" />

The settings window is split into five tabs, `General / Enemies / Run / Difficulty relief / Display`, and `Q` `E` (LB · RB on a gamepad) switch between them.

* **Sliders:** Rows with many steps, such as multipliers, have a slider attached.
* **Typing a number:** On any row with a slider you can click the value on the right and type the number directly. Type it exactly as the row shows it. (`1.5` → x1.5, `150` → 150%, `2000` → +2000 leaves)
  * Multiplier rows accept values that are not in the table, in steps of 0.1. Rows counted in slots, players or times snap to the nearest step.
* **Most rows are hidden during a run:** Anything that affects difficulty or rewards disappears once a run starts and comes back in the lobby. Changing the difficulty mid-run is effectively cheating.

---

## General Settings and Features

<img width="850" height="94" alt="image" src="https://github.com/user-attachments/assets/4f18a54b-0f95-4559-b1b4-ba62daeef153" />

### QoL Mode Status
The mod can operate in 4 modes to suit different play styles. What separates them is not difficulty but **where each feature is decided**.

* **Off:** Makes the game behave exactly like the vanilla version.
* **Convenience only:** Keeps only what starts and ends on your own screen and your own input. Nothing leaves your machine, so there is no room prefix, no chat notice and no mod handshake. From the outside you are indistinguishable from someone playing without the mod.
* **Convenience + host:** The above, plus everything **decided on the server**. These are features the host alone needs the mod for, so they apply to guests without the mod as well. Multiplayer with vanilla users is not restricted, but a chat message announces that QoL features are enabled when a run begins.
* **On:** Enables all features. Multiplayer with vanilla users is restricted.

You can also switch with `/qol on | host | solo | off`. This value alone is not affected by `/qol reset` or by presets.

 <img width="850" height="59" alt="image" src="https://github.com/user-attachments/assets/479e0a73-7630-4c8c-8a60-09ca66e0f163" />

#### Options that survive in Convenience only

**\<General\>**
* Hold to repeat-cast magic
* Hold to repeat special attack
* Hold to keep dashing
* Prefer dash attacks while holding dash
* Auto dash-attack chain
* Dash attack key
* Auto special-then-basic attack
* Expand preset slots to 100
* Put the talent mirror in town
* Automatic updates (alive even in Off, because someone who switched the mod off still needs new versions)

**\<Run\>**
* Instant reroll button
* Multiplayer party size (your own cap has to be raised before you can join an expanded room, which is why it lives here. Turning it on does not widen a vanilla host's room.)

**\<Display\>**
* The whole tab, run log included.

Features that are not option rows, the journal name search and the QoL Info panel in the `ESC` menu, are available in this mode as well.

#### Options that additionally survive in Convenience + host
> Everything below applies **on the host's terms**. As the host it also affects guests without the mod; as a guest, changing these values has no effect on the run.

**\<General\>**
* QoL preset

**\<Enemies\>**
* All four multipliers: enemy spawn / health / damage / pattern speed (scope included)
* Ease Blood Festival
* Keep training dummies from breaking
* Training dummy damage scale
* Apply the spawn multiplier to mid-bosses

**\<Run\>**
* Inventory slot per level-up
* Leaf / EXP gain multipliers
* Extra starting leaf, extra starting dice
* Inventory columns
* Guarantee an anvil in the first choice, extra anvil
* Share lucky medal effect, share negotiation / leaf gain / EXP gain
* Share potion pickups
* Merchant durability, friendly allies
* Merchant always sells an inventory slot / EXP, mystic pot always appears

**\<Difficulty relief\>**
* Fix the enchant count
* Show every anvil enhancement
* Open the stats window / inventory during battle

What drops out here is anything **decided on a guest's machine that changes the run**: leaf and dice transfers, the wish fountain options, journal bans, removing the unique restriction, the cheats, obelisk rerolls, the reroll limit, game speed, revive speed, unlocking the level cap, free rerolls on the first level-up choice, free miracle rerolls, and the rest of the difficulty relief group. If the host alone turned those on, it is the guest without the mod who would break.

---

### Presets
Because the QoL mod has many configurable options, it includes recommended default presets from the creator (Easy/Normal/Hard/Expert). Changing any setting manually switches the preset status to 'Custom'.

<img width="850" height="137" alt="image" src="https://github.com/user-attachments/assets/37e9cec8-405e-4832-958e-6664d8a4099d" />

**Saving and Loading Personal Presets (Chat Commands)**
* Save: `/qol save 1~9`
* Load: `/qol load 1~9`
* List: `/qol list`

### Sharing Settings as a Code
You do not have to hand over the settings file itself.

* `/qol export` turns your current settings into a single line of text and puts it on the clipboard.
* The other person copies that code and types `/qol import`. `/qol import [code]` also works if they want to paste it in directly.

Only the settings you are currently using are exported. The nine slots are not included, and **display options, personal input options and journal bans are neither exported nor overwritten.**

### Other Convenience Features
* **Auto-Cast Magic/Special Attacks:** Hold down the input for magic or an activatable artifact to cast it automatically whenever its cooldown ends. (Includes instant special attacks.)
* **Hold to Keep Dashing:** Hold the dash key in combat and you keep dashing. No more mashing the key on `Infinite Dash` or dash-attack builds. It does nothing when you are out of dashes. The game never lets you run during combat anyway, so outside combat holding the key gives you the normal run; if combat ends while you are still holding it, you break into a run without pressing it again.
* **Prefer Dash Attacks While Holding Dash:** A sub-option that only appears once `Hold to Keep Dashing` is on. In the base game, spamming dash while holding left click makes a **basic attack** come out mid-dash instead of a dash attack. With this on, one extra left click is sent at the start of every dash so the dash attack gets the first shot. Every resource and cooldown the game checks still applies, so a basic attack still comes out when the weapon will not give you a dash attack. (Bow, staff and golem weapons are excluded.)
* **Auto Dash-Attack Chain:** Hold left click and [dash → dash attack] repeats. While a dash is available **no basic attack is let out** — basic attacks only carry on while you are out of dashes, and the moment one comes back the chain returns to dash attacks. It does nothing on weapons that have no dash attack (bow, staff, golem, and forms that drop the dash attack). (If you would rather hold the dash key instead, that is `Prefer dash attacks while holding dash`.)
* **Dash Attack Key:** While you hold the bound key, [dash → dash attack] repeats. Left click stays your normal attack. If no dash is left, it waits until one is ready, and it does nothing with weapons that have no dash attack (bow, staff and so on). *Auto dash-attack chain* does not need to be on. Unbound by default.
* **Auto Special-Then-Basic Attack:** Every left click fires the special attack first, and the basic attack follows right after. Weapons whose special sets up the next basic attack — the katana's sheathe-and-draw, for one — now run off a single button. Hold the button and [special → basic] repeats for as long as the special attack is available. The basic attack goes out 0.1 seconds after the special and the button is held until that attack starts, so the two strictly alternate. When you are short on MP the game shows its usual `Low MP!` and only the basic attack comes out. (Quarterstaff, dagger, katana and crossbow are covered. Weapons that fire on button release, like the greatsword and sword-and-shield, are excluded.)
* **Separate the level-up and potion keys:** The game puts "open the level-up window" and "drink a potion" on one key (`R`). The condition is "not in battle and a reward is still pending", so **once a fight ends while you have postponed a level-up reward, you cannot drink a potion at all.** Turning this on reveals two key rows below it.
  * If you bind a potion key, the game's original key does nothing. If you leave it unbound, the original key keeps drinking as before.
  * The key rows behave **exactly like the game's own `Keyboard` options tab**: click a row, `Press a key` appears, and the next key you press is bound. `ESC` backs out. (A key the game already uses will fire both, so pick a free one.)
* **Journal Search:** Search for entries by name in the journal.

<img width="584" height="81" alt="image" src="https://github.com/user-attachments/assets/7cc5a8d5-5999-4c09-9007-d86bc5fb9b58" />

* **Put the Talent Mirror in Town:** Places a talent mirror in front of the dungeon entrance in the single-player town, so you no longer have to open and close a multiplayer room just to pick talents.
* **View QoL Information:** Open the `ESC` pause menu to view real-time information about the QoL options applied to the current run. As a guest it shows only the values actually received from the host.

<img width="849" height="529" alt="image" src="https://github.com/user-attachments/assets/abd8b68c-4720-476c-b55f-6b5e47989bd2" />

---

## Enemy Settings

<img width="849" height="282" alt="image" src="https://github.com/user-attachments/assets/dcedbba9-b07d-41c2-991e-32e67217ba2a" />

Spawn, health, damage and pattern speed all work the same way. Each multiplier row has a **scope** row under it that decides how finely that multiplier is split.

* **One value for everything:** A single value applies to all of it.
* **Per floor:** Floors 1~6 are set separately.
* **Per enemy type:** Normal enemies / mid-bosses / bosses are set separately.
* **Per floor and type:** The three types are set separately on each floor.

Values are kept per scope, so switching between scopes does not erase them.

* **Enemy Spawn Multiplier:** Sets the number of enemies spawned as a multiplier, from `1/4x` and `1/2x` up to `x100`. (Command: `/s number` or `/s number floor`)
* **Enemy Health Multiplier:** Adjusts enemy health. For hack-and-slash gameplay there are also `Reduce by the spawn multiplier` and `0.1x` ~ `0.9x`. (Command: `/h number` or `/h number floor`)
* **Enemy Damage Multiplier:** From `0.1x` up to `x100`, plus `Instant death`.
* **Enemy Pattern Speed:** Shortens pattern cooldowns to increase attack frequency. `0.5x` ~ `3x`.
* **Applying Multipliers to Mid-Bosses:** Mid-bosses spawn in the numbers set by the spawn multiplier. Their health is already high, so applying the multiplier in full makes them take far too long; use the per-type scope to lower mid-bosses on their own, or pick `Divide by the spawn multiplier`.
* **Ease Blood Festival:** Even when the enemy health multiplier is enabled, this forces life steal to be calculated using only each monster's 'base maximum health'.
* **Keep training dummies from breaking:** The dummies in the training ground and at floor entrances / boss doors no longer shatter from a single hit, and a hit above 100,000 shows its real number on the damage meter. (The host’s setting applies to the whole room, and this row can be toggled during a run.)
* **Training dummy damage scale:** Shows the damage dealt to dummies scaled down by x0.1 – x0.000001 on the damage meter and in the damage numbers, for measuring builds whose single hits go past what the meter can hold (2.1 billion). The HP actually taken off is unchanged, so turning on *Keep training dummies from breaking* as well is recommended. (The host’s setting applies to the whole room, and this row can be changed during a run.)

From `x25` up the value is shown in red and a lag warning appears when you apply it. Commands accept up to 999x.

---

## Run Settings

* **Game Speed:** Adjusts the game speed from 0.5x ~ 2x. In multiplayer **everyone uses the host's value.** (Works only in an `On` room, where everyone has the mod.)
* **Inventory Columns:** Changes the inventory width from the default 6 slots to 1~10 slots.
* **Sapphire Reroll System Rework:**
  > This option is intended to reduce repetitive currency farming (grinding), which detracts from the essence of a roguelike.
  > It fixes the reroll price at 0 while allowing you to **limit the number of rerolls** to prevent guaranteed items through unlimited rerolling. (Can be configured to suit either cheat-enabled or restricted play.)
* **Instant Reroll Button:** Rolls immediately without having to hold the reroll button down.
* **Unlock Level Cap:** Raises the maximum level to around level 1000, effectively removing the limit.
* **Inventory Slot per Level-Up:** Grants 1 inventory slot every n levels. (Intended to ease high-difficulty runs.)
* **Revive Speed Multiplier:** Adjusts the speed at which teammates are revived in multiplayer from 0.1x ~ 10x.
* **Leaf / EXP Gain Multipliers:** Adjustable from x0.1 to x20.0 in steps of 0.1.

* **Merge dropped EXP orbs:** The game drops one orb per 100 EXP with no cap. Every orb is a network object, so EXP-gain stats and the number of players multiply that count directly — this is where most late-game frame drops and ping loss come from. Cap how many a single kill may drop (1/2/3/5/10) and the remainder is folded into the orbs that remain. **The total EXP does not change at all.** Only the host needs it on; guests without the mod see fewer orbs too.
### Multiplayer-Specific Features
* **Currency Transfers:** Transfer leaves or dice to another player through chat. (An index number can be used instead of a nickname.)
  * Transfer leaves: `/giveleaf [nickname/index] [number]` (short form: `/gl`)
  * Transfer dice: `/givedice [nickname/index] [number]` (short form: `/gd`)
* **Starting Item Transfers:** Drop starting items obtained from the wishing fountain, talents, and similar sources so other players can pick them up.
* **Lucky Medal & Stat Sharing:**
  * Shares the lucky medal effect with party members.
  * Shares the party's highest negotiation, leaf gain, and EXP gain values.
* **Distribution (to Nerf Resource-Farming Builds):** Divides leaf/EXP gains **by the number of party members** to prevent currency-maximizing builds from becoming overpowered.
* **Share Potion Pickups:** Gives every party member 1 copy of a potion found in a field chest instead of awarding it only to the first player who picks it up.
* **Expanded Party Size:** Increases the maximum multiplayer party size to 16. (UI elements may overlap. The game balances EXP distribution around 4 players, so raise the EXP multiplier to compensate when going much higher.)

### Luck/Object Adjustments
* **Guarantee an Anvil in the First Room:** Always spawns an anvil in the first room of floor 1 or floor 2.
* **Extra Anvil:** Places 1~2 additional anvils at the start of a floor.
* **Obelisk Rerolls:** Spend 1 die to reroll an obelisk reward.
* **Unlock the Wish Fountain:** Lets you pick Bonded artifacts and the suspicious merchant's goods at the wishing fountain.
* **Stack Picks at the Wish Fountain:** Lets you take several copies of the same item. **Left click adds, right click removes**, and the count is shown in the top-left of the icon. Capacity and cost use the game's own math, so two copies cost twice as much. Unique artifacts are limited to one. (On a gamepad, the rotate-item button removes.)
* **Journal Ban Feature:** Wheel-click artifacts/tablets/weapons/miracles in the journal to ban them from appearing. During a run everyone follows the host's list. (Commands: `/qol ban all`, `/qol ban off`)

<img width="850" height="248" alt="image" src="https://github.com/user-attachments/assets/7d9891b4-a796-4fde-923f-e91feb07c15f" />

* **Guarantee Special Objects:** Forces an obelisk, suspicious merchant, and blood donation event to appear after defeating the boss on each floor. (Floor 6 is not offered, since beating its boss ends the run.)
* **Guarantee the Pocket Dimension / the Altar of Luck:** Makes the chosen floor always contain that room. Rather than placing the object itself, the mod makes the floor generate the game's own room, so it shows on the minimap and guests without the mod see exactly the same thing.
* **Ban Hidden Room Reward Types:** Excludes the kinds you dislike out of the five a hidden room can hold (EXP chest, breakable pile, money chest, dice, mystic pot). You cannot exclude all five. It cannot choose which hidden room appears, only what is placed inside it.

<img width="850" height="599" alt="image" src="https://github.com/user-attachments/assets/7cba1c05-091c-4035-aaab-5808b0694c6d" />

* **Guaranteed Merchant-Room Props:** The EXP barrel, inventory orb and mystic pot next to the merchant each roll their own chance and remove themselves. These options make each of them appear for certain.
* **Merchant Durability / Friendly Allies:** Stops an auto-attack build from accidentally hitting a merchant and turning it hostile, and stops friendly NPCs from being farmed for the currency they drop on death. Merchants can be set to `Invulnerable` or `Set health to 1`, friendly NPCs to `Remove from the map` or `Set health to 1`.

---

## Difficulty Relief (Cheat Features)

These options explicitly make the game easier.

* **Reveal Minimap:** Immediately reveals the entire map, including secret rooms and exits, and enables fast travel.
* **Extra Reward Choices and Chests:** Increases the number of artifacts, inventory slots, wishing fountain capacity, fruit skewers, talent points, starting leaves, dice and so on. (The chest multiplier is applied when a boss is defeated.)
* **Show Every Anvil Enhancement:** Shows every enhancement the anvil can offer.
* **Shop Relief:** Increases both the number of items merchants sell and the number of items added by rerolling.
* **Fix the Enchant Count:** Fixes the number of enchants that appear in enchantment rooms to a value between 1 and 10.
* **Free Rerolls on the First Level-Up Choice:** The first level-up choice of a run can be rerolled without dice. Later level-up choices cost dice as usual.
* **Free Miracle Rerolls:** Lets you keep rerolling miracles with no dice at all.
* **Open the Stats Window / Inventory During Battle:** Lets you open the character stats window and the inventory while a battle is running. Time keeps flowing, so you take hits with the window open.
* **Allow Engraving the Chintamani Stone:** The Chintamani Stone normally revives you once on death, leaves `+3` levels on the slot it occupied, and disappears. With this on, hold right-click on the stone in your bag to fill the same gauge as a stone-tablet engraving and take that second half early. The levels stay on the slot, so they also apply to whatever artifact you place there later.
* **Enable Stone Tablet Engraving from the Start:** Engraving normally unlocks at level 20 of the Survival talent. With this on, you can hold right-click on a tablet in your bag to engrave it from the start of the run, whatever your talents are. Only the host needs it on, and guests without the mod get it too.
* **Teleport Command (/tp):** `/tp <name|index>` pulls that party member to you — you do not move. It is meant for rescuing someone a bug has dropped outside the map, where the run cannot continue, and it works even if they are on a different floor (map). It only works between players whose QoL mode is **On**, and the host decides whether it is allowed.
* **Hard-Mode Reward Unlock Relief:** If a player has not unlocked many hard-mode rewards, clearing a high tier (60) unlocks all rewards through level 50 at once.
* **Remove Unique-Effect Restrictions:** Allows duplicate artifacts with unique effects to be obtained so their effects can stack. (Does not work with some artifacts.)
* **Sapphire/Dice Cheats:**
  * The host can decide whether guests are allowed to use currency cheats in the room.
  * When enabled, sapphires are fixed at 999,999 and dice at 999.
  * Use the command `/qol sapphire reset` to set sapphires to 0.

  In other words, with these two features,

  "Cheats are banned in my room."
  "Cheats are allowed in my room, but I won't use them."
  "Cheats are allowed in my room, and I will use them too." are possible, but

  "I can cheat in my room, but you can't." is not.

<img width="457" height="80" alt="image" src="https://github.com/user-attachments/assets/30412622-0727-44eb-b016-ca6ecf987f69" />

---

## Display

* **Party Status Panel:** Displays each party member's cumulative damage, damage share (%), DPS, held currency (leaves/dice/sapphires), and TOP 3 combos. Each item can be toggled on its own, and the position is either `Right` or `Custom` (moved with `Alt + drag`).
* **Screen Zoom:** Zooms the game view out or in between 10% and 200%.
  * **Ignore the game's zoom effects:** Pins the zoom so the camera stops lurching every time the game plays a zoom effect (mostly zoom-outs). The trade-off is that cut-scene framing is pinned as well.
  * **Zoom in / zoom out keys:** Bind two keys to step the zoom by 10%. It never leaves the range above (10%–200%).
  * **Reset zoom to 100% key:** Pressing the bound key puts the zoom straight back to 100%.
* **Colorblind Mode:** Independently enables 'Colorblind mode for the inventory' and 'Colorblind mode for attack warnings', separate from the base game's settings.
  * **Commands (Change Attack Warning Color):**
    * `/qol colorblind <r> <g> <b>` (change to the desired RGB values)
    * `/qol colorblind reset` (reset to the default sky blue)
    * `/qol colorblind` (view the currently applied RGB values)
* **Dropped EXP and Leaf:** Draws dropped EXP and leaves faded (50% / 25% / invisible). They are easy to mistake for enemy projectiles on a busy screen. Only the drawing changes; picking them up is unaffected.
* **Show Boss HP Numbers:** Adds a number to the health bar of bosses and mid-bosses.
* **Show the Boss's Aggro Target:** Draws a matching outline on the boss and on the player it is targeting.
* **Level-up picks remaining:** Level-up rewards can be postponed instead of picked on the spot, but the game never tells you how many have piled up. This writes `3 picks left` in the middle of the ring of reward icons. The number includes the window you are looking at, and nothing is drawn when nothing is stacked. (on by default)
* **Show Enchant Count on Item Slots:** Writes `★2` in the bottom-right of an item's slot to show how many times it has been enchanted. Normally you have to hover each slot for the tooltip. (On by default.)
* **Preview the Slots the Mystic Combo Will Double:** Writes `x2 (2)` / `x2 (4)` in **grey** at the top-right of every slot the Mystic combo is going to double, from the moment a run starts. The number in brackets is the artifact count that turns that slot on. Normally you have to pick up a Mystic artifact first, and even then you only see it by hovering the combo row. Once a slot is actually on, the game writes its own white `*2` there, so the preview steps aside. Nothing is drawn in the lobby, and it clears when the run ends. (Off by default.)
* **Notify When a Hidden Room Exists:** Prints one line when you enter a floor that has a secret room.
* **Hide Other Players' Pings:** Immediately blocks ping icons and sounds from other players.
* **Chat Log Scrollback:** With the chat box open, put the mouse over the log lines and use the wheel to look back through the last 200 lines.
* **Highlight Item Pickup Notices:** Paints the item name in the pickup log with its rarity color. An artifact that completes a Bonded pair right there gets a gold-to-green gradient instead.

### Run Log
The game gives you no way to revisit a finished run. The moment the result screen closes, that run's bag and damage numbers are gone. So the **last 30 runs** are copied to a file as the result screen opens.

View them with `ESC` → `QoL Run Log`, or `/qol runs`. Choose between `Off / Mine only / Everyone in the party`; the default is `Mine only`.

* Each entry keeps the outcome, last location, play time, level, weapon, miracles, damage dealt and taken, and the top damage sources.
* `Tab` moves to the **bag** page, which shows that run's inventory laid out exactly as it was; press it again for the **totals** page.
* `Enter` reopens **the game's own result screen** with that run in it. From there the `[Damage]` button opens that run's damage window.
* Controls: keyboard `← →` run, `↑ ↓` party member, `Tab` page, `Enter` details, `ESC` close; gamepad uses the D-pad, `Y`, `A` and `B`.
* Records are written to a single file on your machine and nothing is sent over the network. `/qol runs clear` erases them. (This cannot be undone.)

---

## Chat Commands

```
/help                              command help

/s <rate> [floor]                  enemy spawn multiplier   (/spawnrate)
/h <rate> [floor]                  enemy health multiplier  (/hprate)

/gl <name|index> <amount>          give leaves      (/giveleaf)
/gd <name|index> <amount>          give dice        (/givedice)
/tp <name|index>                   pull that player to you
/cheat s | /cheat d                sapphire / dice cheat status

/qol on | host | solo | off        all / convenience+host / convenience only / off
/qol reset                         restore every setting to vanilla
/qol load easy|normal|hard|expert  apply a difficulty preset
/qol save <1~9> | load <1~9>       store into / load from a slot
/qol list                          show presets and slots
/qol export | import [code]        share settings as a code
/qol ban all | off                 ban / unban every artifact
/qol runs [clear]                  view / erase the run log
/qol speed                         show the game speed in effect and where it came from
/qol sapphire reset                set sapphires to 0
/qol colorblind <r> <g> <b>        set the attack warning color
```

Adding a floor to a multiplier command switches that multiplier to per-floor automatically; leaving it out uses the global value. Typing a command without a value shows the current setting.

Commands that change settings only work **in the lobby**. The read-only ones, `/qol list` `/qol export` `/qol runs` `/qol speed`, work during a run as well.

