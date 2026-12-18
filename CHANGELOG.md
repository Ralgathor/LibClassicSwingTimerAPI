# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [Unreleased]

## [2.3.3] - 2026-12-18

WoW: Forever in-combat speed changes that the game hides: hunter ranged haste read from the Aimed Shot cast time, and the new weapon's speed after an in-combat swap. From the B10 speed-change signal tests (docs/SPEED_CHANGE_SIGNALS.md).

Verified in game on WoW: Forever (client 1.60.1.71542, 2026-12-18): the ranged rescale at Deadly Aspects procs and Rapid Fire, and the weapon swap between two weapons and through an empty main hand. Known unverified in this release: the Feign Death stand-up fix is not yet tested in game.

### Fixed

* WoW: Forever hunters with Aimed Shot or Sniper Shot: in-combat ranged haste is now read from the shot's cast time (`C_Spell.GetSpellInfo().castTime`), which stays plain in combat while the attack speed reads are secret. It moves by exactly the haste factor (x1.400 Rapid Fire, x1.301 Deadly Aspects; B10, 2026-12-18), about 0.1 s after the change, so the library re-reads it 0.1, 0.25 and 0.5 s after each ranged swing, speed event (`UNIT_ATTACK_SPEED`) or aura edge (`COMBAT_TEXT_UPDATE`). A speed-up shortens the shot in flight by the same Auto Shot window rule as Rapid Fire (`UNIT_SWING_TIMER_UPDATE` ranged, reason `"haste"`). This covers the Deadly Aspects proc, which fires no speed event: over 9 procs the shot in flight landed about 0.1 s early, and the bar now follows. It also covers Rapid Fire when its spell ID is secret; when the ID is readable the existing Rapid Fire rescale runs once, not twice. A slow-down only updates the cached value: the shot in flight keeps its time, as at the Rapid Fire fade. Tested in game on WoW: Forever (build 71542, 2026-12-18, 6 procs): the rescale fired 0.11 to 0.51 s after each proc shot, the mean landing error dropped from 0.076 s to 0.044 s, Rapid Fire with a readable ID was applied once, and fades moved nothing. The shot still lands about 0.03 s later than predicted on average, so the window rule slightly overshoots for Deadly Aspects. A drop in cast time is applied only within 1 s of a speed event or a helpful aura start, so the fade of a cast-speed debuff (Curse of Tongues, Mind-numbing Poison) does not move the ranged bar, and a change the swing's own duration already shows is not applied twice.
* WoW: Forever: swapping a melee weapon in combat now restarts the swing at the new weapon's speed. Before, the library kept the old weapon's speed until the next swing, because the game hides the attack speed in combat. It now multiplies the new weapon's tooltip speed by the haste ratio it had cached (the old speed divided by the old weapon's tooltip speed). The in-game B10 capture (build 71542, 2026-12-18) showed this formula gives the exact next swing (a 2.40 to 2.20 swap with 2.087 cached gives 1.913). An empty main hand counts as unarmed (2.00), the weapon's tooltip speed is re-read at every swing so the cached pair always describes one weapon, and druid forms are skipped (they swing at the form's speed). A weapon whose item data is not loaded yet is read again later instead of being remembered as having no speed, and tooltips that write the speed with a decimal comma (for example German and French clients) are read too. Tested in game (build 71542, 2026-12-18): the 3 swaps between two main-hand weapons (2.20 and 3.30) gave the exact next swing. The 8 swaps through an empty main hand were wrong before the unarmed fix; with it, all 4 in-combat swaps between the two-hander and an empty main hand plus off hand gave the exact next swing (2.000 and 3.300).
* Hunters: Feign Death restarts the swings when the hunter stands up again, not at the cast. 2.3.2 restarted the ranged swing at the cast, and the stand-up watcher could fire on its first check, a tenth of a second after the cast, most likely because the spell cooldown it read there was the global cooldown or a hidden (secret) start time (not confirmed). Seen in game on WoW: Forever (2026-12-17). The library now watches the Feign Death state (`UnitIsFeignDeath`) and restarts the melee and ranged swings when it ends; it stops watching if Feign Death never shows within 1 s (resisted). The melee restart at the cast itself is unchanged. Not yet tested in game.

## [2.3.2] - 2026-12-16

Hunter Feign Death fixes, for every flavor with hunters (from the forever-hunter wiki review).

Known unverified in this release: both Feign Death fixes are not yet tested in game.

### Fixed

* Hunters (Classic Era, BCC, Wrath, Cata, WoW: Forever): Feign Death now restarts the ranged swing when it is cast (`UNIT_SWING_TIMER_START` ranged with reason `"reset"`), like the melee swing already did. Before, the ranged bar kept running until the hunter stood up. The forever-hunter wiki says Feign Death resets both the ranged and melee swing timers. Not yet tested in game.
* Hunters: staying in Feign Death for more than 10 seconds no longer skips the swing restart when the hunter stands up. The library waited only 10 seconds for the Feign Death cooldown to start (it starts when the hunter stands up), and Feign Death can last up to 6 minutes. A cooldown start the client does not report now falls back to the current time. Not yet tested in game.

## [2.3.1] - 2026-12-16

Hunter fixes, mostly for WoW: Forever, built from the forever-hunter wiki review and the in-game B8 and B9 captures (docs/M1_SESSION_SCRIPT.md, verdicts in docs/FOREVER_API_FINDINGS.md section 8.13).

Verified in game on WoW: Forever (client 1.60.1.71427, 2026-12-15/16): the melee swing resetting the ranged swing, the failed Auto Shot guard, the Aimed Shot clip skip, and the Rapid Fire cast and ranged fade rules (re-run on this build's code). Also confirmed with no code change: Aimed Shot completion does not reset melee (2.3.0 entry), Multi-Shot fires no `UNIT_SPELLCAST_START` (its no-reset entry is inert), Auto Shot keeps firing during Aimed Shot casts, Disengage stops melee and the library follows, and Wing Clip fires no swing event.

Known unverified in this release: the failed Auto Shot guard on Classic Era (Forever only so far), the Sniper Shot no-reset (not trained on the test character), and the Rapid Fire melee slow-down at the fade (one sample).

### Fixed

* Hunters (Classic Era, WoW: Forever): a failed Auto Shot attempt no longer makes the ranged bar end early. Pressing Auto Shot again while it cannot fire, Forever's melee/ranged auto-switching, or queuing Raptor Strike could cut the bar short while the weapon was still cooling down. Now a failed attempt only delays a shot that is already due (`UNIT_SWING_TIMER_UPDATE` with reason `"movement"`); earlier ones are ignored. Moving while shooting behaves as before. WoW: Forever capture (2026-12-15, B8 step 6): failures 0.19-0.22 s before the shot never delayed it, so the forever-hunter wiki's retry rule (delay = max(0, retry end - Auto Shot ready)) was tried and dropped; no phantom ranged bar with the melee/ranged auto-switch. Not yet tested on Classic Era.
* Hunters (WoW: Forever): a melee swing now restarts the ranged swing (`UNIT_SWING_TIMER_START` ranged with reason `"reset"`), so the ranged bar no longer shows ready too early after a melee weave. The forever-hunter wiki lists this as current Forever behavior (Shot Mechanics, Melee Weaving, Known Forever Bugs, 2026-10-31); ranged attacks still do not touch the melee swing. Hunters only. Verified on WoW: Forever (2026-12-15, B8 step 7, 9 cycles): the next shot lands at the last melee swing + ranged speed within 5 ms, for main-hand, off-hand and Raptor Strike swings. Known limitations: the reset uses the last ranged speed the game reported, which can be stale after a melee-only phase (2.435 s used where the gun swung at 2.155 s), and it starts a ranged bar even when Auto Shot is off.
* Hunters (WoW: Forever): Aimed Shot no longer fires a false `UNIT_SWING_TIMER_CLIPPED` (and a melee restart) when a melee swing comes due during its cast. The game swings on time through the cast: 16 swings across 9 casts landed on schedule (B8 step 2, 2026-12-16), while the library clipped them 17-50 ms early. The clip is now skipped on Forever for casts that do not reset melee. Verified in game (B9, 2026-12-16): 9 swings due mid-cast all landed on time, no CLIPPED.
* Hunters (WoW: Forever): Rapid Fire on a shot already in flight now only speeds up its last 0.5 s (the hidden Auto Shot cast), so the shot comes 0.14 s sooner instead of the whole remaining time being divided by 1.4; a shot already in its last 0.5 s does not move. Three passes (B8 step 3a and B9, 2026-12-16) landed within 0.02 s of this, and a re-run on this code within 0.04 s; the full rescale put the bar 0.13-0.25 s early.
* Hunters (WoW: Forever): when Rapid Fire fades, the melee swings in flight now slow back down by 1.4 from the moment the buff ended (B9: both hands within 0.02 s, one sample; the bars used to end 0.13 s early). The shot in flight keeps its time (two samples), except a shot fired in the fraction of a second between the buff's end and the game's speed event: the game reports it as hasted but it runs at full speed, so the library re-times it (B8: landed 0.002 s from that; B9 re-run on this code: 0.02 s).
* Hunters (WoW: Forever): casting Sniper Shot no longer resets the melee swing, the same as Aimed Shot and Multi-Shot. Not yet tested in game.

## [2.3.0] - 2026-10-14

Stable release of 2.3.0-beta1: no code changes since the beta (the entries below are the release content).

Verified in game on this build: the M1 Part D regression pass (docs/M1_SESSION_SCRIPT.md) - the event `reason` argument, the single-frame dispatch, the target-change STOP, the WoW: Forever target registration and the `Unit:Reschedule` pause-resume fix - and the duplicate-dispatch two-copy test (an addon embedding MINOR 37 loaded together with this build).

Known unverified in this release: the WoW: Forever Multi-Shot / Aimed Shot no-reset (UNIT_SPELLCAST_START behavior, melee cadence across the cast) and the Rapid Fire mid-swing rescale (whether the engine rescales the in-flight swing at all, and the factor, 1.40 vs 1.41) - no in-game capture yet. Capture plan: docs/M1_SESSION_SCRIPT.md B8.

## [2.3.0-beta1] - 2026-10-14

Known unverified in this build: the WoW: Forever entries below - no in-game capture yet. Multi-Shot / Aimed Shot no-reset: UNIT_SPELLCAST_START behavior, melee cadence across the cast. Rapid Fire: whether the engine rescales the in-flight swing at all, and the factor (1.40 vs 1.41). Capture plan: docs/M1_SESSION_SCRIPT.md B8. The event `reason` argument, the single-frame dispatch, the target-change STOP, the Forever target registration and the `Unit:Reschedule` helper below: no in-game pass on any client yet (`luajit -bl` syntax check only); the duplicate-dispatch fix wants a two-copy test (an addon embedding MINOR 37 loaded together with this build). Regression plan: docs/M1_SESSION_SCRIPT.md Part D.

### Added

* `reason` argument on `UNIT_SWING_TIMER_START` / `UNIT_SWING_TIMER_UPDATE` and their legacy `SWING_TIMER_*` variants (all clients), appended after `hand` so existing consumers are unaffected. START: `"swing"` (a swing seen by the game), `"reset"`, `"clip"`, `"attack"`; UPDATE: `"haste"`, `"parry"`, `"pause"`, `"autoshot"`, `"movement"`. On WoW: Forever this tells consumers which starts come from the game's own `PLAYER_SWING` (`"swing"`) and which are the library's reconstruction.

* Rapid Fire (3045) mid-swing haste on WoW: Forever: the cast now rescales the in-flight main-hand, off-hand and ranged swings by 1.4 (Wowhead Forever lists +41%, the forever-hunter wiki +40%), through the dynamic-haste path Slice and Dice uses. `ApplyDynamicHaste` gains an optional ranged factor, fed from a new `dynamic_ranged_haste_spells` table, so the Slice and Dice rescale keeps leaving ranged alone. The rescale is not undone when the buff fades; the next swing re-anchors on its true speed, as with Slice and Dice. Classic flavors unchanged (they rescale ranged via UNIT_ATTACK_SPEED).

### Changed

* Internal: every in-flight swing reschedule (parry haste, haste rescale, pause resume, Auto Shot cast window, movement delay) goes through one `Unit:Reschedule` helper (all clients). Behavior is unchanged except that a pause resume now cancels the hand's existing timer before arming the new one, so a swing that started during the pause can no longer leave two timers (and two STOPs) behind. Needs a regression pass on Classic Era and on a client with pause spells (Wrath, Cata, Mists: Slam).

### Fixed

* Fire every event once when several addons embed different library versions (all clients): each copy created its own event frame, and after a LibStub upgrade the older copy's frame kept dispatching into the shared library, so every game event was handled twice (START / STOP / START per swing). The frame is now shared through `lib.frame` and taken over by a newer copy; handlers dispatch through a private table and the `lib.EVENT_NAME` entries are blanked, which also silences frames left behind by copies up to MINOR 37.
* Cancel the swing timers on PLAYER_ENTERING_WORLD and PLAYER_TARGET_CHANGED (all clients): the reset dropped the timer handles without cancelling them, so an old timer still ran later, firing a stray STOP and cancelling the new target's swing if it had started by then. A swing still in flight now ends with an immediate STOP before `UNIT_SWING_TIMER_INFO_INITIALIZED`, as on PLAYER_DEAD.
* No target swings on WoW: Forever: the spellcast and attack-speed events were still registered for `target`, so a target's completed cast started swings that no swing event ever confirmed. They are now registered for the player only there; the target stays parked, as the README already stated.
* Do not reset the melee swing when a Multi-Shot (2643) or Aimed Shot (19434, 20900-20904) cast completes on WoW: Forever. Forever turns Multi-Shot into a 0.5 s cast and Aimed Shot into a 2 s cast, both flagged "Do Not Reset Combat Timers" (Wowhead Forever data; rank IDs checked there - Multi-Shot has no rank beyond 2643); the generic cast-completion reset would otherwise push the melee timer back for weaving hunters. Classic flavors unchanged.

## [2.2.0] - 2026-10-02

Stable release of the 2.2.0 betas: WoW: Forever support (entries below, from 2.2.0-beta1 on) plus the fixes in this section.

Verified in game on this build's changes: the Classic Era regression pass (client 1.15.9.70003 - cadence, parry haste, login/reload parking, haste rescale, death reset; docs/CLASSIC_ERA_REGRESSION_2026-10-02.md) and, on the WoW: Forever beta (client 1.60.1.70170), the death reset and dual-wield off-hand anchoring (docs/FOREVER_API_FINDINGS.md section 8.9) - closing the "known unverified" items of the beta entries below.

Known unverified in this release: retail 12.x and the Classic flavors other than Era (Mists, BCC, Wrath, Cata) - no in-game pass on this build; the classic code paths they share are covered by the Era pass. Wand anchoring on WoW: Forever (assumed covered by `PLAYER_SWING` like other ranged attacks).

Known limitation: a parry in the same frame as the player's own swing start is treated as landing before that swing and does not shorten it. The engine applied the cut in one such case and skipped it in another (Classic Era captures), so the rule stays until more samples settle the ordering; 2.1.x cut every parry.

### Fixed

* Park the player's swings on PLAYER_DEAD (all clients): the death reset cancelled each active hand's timer and fired UNIT_SWING_TIMER_STOP but left its expiration in the future, so UnitSwingTimerInfo kept reporting the stopped swing as in flight until that time passed. Each stopped hand now parks (expiration = lastSwing, the same convention as the login seed) before its STOP fires, so a consumer that reads the state inside its STOP handler already sees it parked. Found in the Classic Era regression pass (2026-10-02, client 1.15.9.70003, Season of Discovery realm): STOP fired at death with 0.54 s left on the main hand, while the state query still read that swing as in flight. Event-driven consumers were unaffected. Verified on the same client after the fix: one STOP at death and the main hand reads parked at once; the duplicate PLAYER_DEAD fires nothing; the first swing after resurrection starts cleanly. Also verified on the WoW: Forever beta (client 1.60.1.70170): STOP at death with 1.115 s left, the main hand reads parked at once, clean START after resurrection. Report: docs/CLASSIC_ERA_REGRESSION_2026-10-02.md.
* Skip UNIT_SWING_TIMER_DELTA when either hand has already landed (all clients): at the attack toggle the off-hand restart computed the delta against the main hand's expiration from its last swing, firing a meaningless value (-21.625 s in a WoW: Forever capture, 2026-10-02) that consumers displaying the delta would show until the next one. Behavior unchanged since 2.1.x; deltas between two in-flight swings are unaffected.
* Cache the ranged base speed as a number (classic flavors): `GetRangedBaseSpeed` stored the tooltip's speed capture as a string, which worked only through Lua's string-to-number coercion.

## [2.2.0-beta4] - 2026-10-01

Known unverified in this build: the Classic Era regression pass for the parked login seed.

### Fixed

* Park the player swing seed on PLAYER_ENTERING_WORLD (all clients): the old seed manufactured an in-flight swing at login (expiration = now + weapon speed) that no engine event could ever complete - auto-attack does not survive a loading screen - so its expiration passed without a UNIT_SWING_TIMER_STOP and consumers held a stale "active" swing until the next real swing. The seed now lands parked (expiration = lastSwing), matching the PLAYER_TARGET_CHANGED seed. Evidence: docs/upstream-stale-swing-report.md. Live-verified on the WoW: Forever beta (build 70124, probe captures 2026-10-01, with and without auto-attack at login): a mid-combat /reload parks every hand at login (no START or UPDATE after PLAYER_ENTERING_WORLD), auto-attack is confirmed not to survive the reload (the first PLAYER_SWING follows the re-pressed attack toggle), and the post-engage START/STOP cadence and parry-haste UPDATE are unchanged; classic flavors share the seed change and keep their regression pass pending.

## [2.2.0-beta3] - 2026-10-01

Known unverified in this build: a live in-game run of the Forever parry-haste back-date and dynamic-haste rescale, a direct outgoing-parry capture, and the Classic Era regression pass.

### Added

* Real-time parry haste on WoW: Forever. `UNIT_COMBAT` is live on that client, fires with plain unitIDs mid-combat, and discriminates direction: a defensive parry by the player fires the `player` token. The library now registers it on WoW: Forever and shortens the in-flight main-hand swing on `player` + `PARRY`, via an `ApplyParryHaste` helper shared with the classic CLEU handler (classic behavior unchanged).

* Real-time dynamic-haste application on WoW: Forever. Captures (build 70124) show Forever keeps the classic two-family haste taxonomy: dynamic auras (Slice and Dice) rescale the in-flight swing immediately, while snapshot auras (Seal of the Crusader) apply at the next swing. On a successful cast of a dynamic-family spell, the library now rescales the in-flight main-hand and off-hand swings - with guards against recasts while the aura is already up and against double-applying at a swing boundary; unknown haste spells keep the next-swing behavior, and classic flavors are untouched. Measurement details: `docs/HASTE_APPLICATION_FINDINGS.md`.

### Fixed

* Fix the parry-haste formula (all clients) to the documented classic rule: a parry with more than 60% of the swing remaining cuts the remainder by 40% of weapon speed, 20-60% reduces the swing to 20% remaining, under 20% does nothing. Earlier Forever readings suggesting engine deviations were artifacts of event-stream dispatch delays; `ApplyParryHaste` now back-dates the parry by 0.65 s on WoW: Forever before applying the rule (the classic CLEU path is unchanged). Evidence: `docs/PARRY_HASTE_BUG_REPORT.md`.

* Fix a hard Lua error in `getUnit` in restricted content on WoW: Forever and 12.x clients: a mid-combat `UnitGUID("target")` returns a secret string that `PLAYER_TARGET_CHANGED` cached, so every subsequent GUID comparison errored. Secret GUIDs now degrade to matching by unit id only.

* Fix a hard Lua error in the `UNIT_SPELLCAST_*` handlers in restricted content on WoW: Forever and 12.x clients: a secret spell ID in the event payload cannot index the spell-ID tables. Secret IDs now degrade to "unknown spell" - cast-state flags still update (so the cast-based swing reset still fires), while spell-ID lookups and spell-specific special cases are skipped.

### Changed

- Internal cleanup, no behavior change: a shared ReadAttackSpeeds helper for the
  secret-guarded UnitAttackSpeed read, a shared Unit:ResetTransientState for the
  identical state clears on PLAYER_ENTERING_WORLD / PLAYER_TARGET_CHANGED, the dead
  `and unit` condition removed from the CLEU SPELL_CAST_START branch, the identical
  main-hand reset hoisted out of the retail split in UNIT_SPELLCAST_CHANNEL_STOP, and
  the Forever/classic event registration folded into one if/else.


## [2.2.0-beta2] - 2026-09-28

Known unverified in this beta: off-hand anchoring on WoW: Forever (dual-wield `PLAYER_SWING`) and the Classic Era regression pass - feedback welcome.

### Added

* WoW: Forever support — detected via the interface build range (`WOW_PROJECT_ID` is unreliable there), routed to the Classic-era spell tables and swing behavior. Swing detection uses the native `PLAYER_SWING` event (payload verified readable in restricted content, where `UnitAttackSpeed` returns secret values); CLEU is not registered because the client refuses it. Target swing tracking has no Forever data source and is unsupported; parry haste is reflected at the next swing rather than mid-swing, pending a dedicated API (request filed with Blizzard).

### Changed

* Bump TOC interface builds: Retail 12.1.0 and 12.1.5 (120100, 120105), Classic Era 1.15.9 (11509).
* On WoW: Forever, ranged weapon speed is now read from the third `UnitAttackSpeed` return (probe-verified: equal to `UnitRangedDamage` and the `PLAYER_SWING` payload where readable) with `UnitRangedDamage` as fallback, matching the source Blizzard's own swing timer uses. Classic clients keep `UnitRangedDamage` unchanged.
* Harden the WoW: Forever `PLAYER_SWING` payload check: reject non-number, NaN, non-positive and infinite swing durations in addition to secret values, so a malformed payload cannot be cached as a weapon speed.
* Guarded all weapon-speed reads with `issecretvalue()` (12.x restriction system): when values are secret mid-combat, the library keeps the last cached speed instead of erroring. On WoW: Forever, `UNIT_ATTACK_SPEED` changes never rescale an in-flight swing (the engine applies new speeds at the next swing), so the rescale is skipped there.
* Feign Death watcher now uses a `GetSpellCooldown` / `C_Spell.GetSpellCooldown` compatibility shim (the old global was removed in retail 11.0) and anchors to `GetTime()` when the cooldown start is a secret value. Fixes a hard Lua error on first Feign Death cast on retail 11.x+ and WoW: Forever.
* The `UNIT_SPELLCAST_FAILED_QUIET` ranged handling now also runs on WoW: Forever (verified event and spell IDs), and the `channeling` flag is cleared on interrupts, fails and combat enter as hardening (movement-cancelled channels can end silently on 12.x clients).
* Collapse the duplicate retail/classic clip branches in `SwingEnd` (no behavior change) and document the intended retail main-hand-only clip behavior (in-game verified).
* Remove the tautological expansion check from Mists of Pandaria detection.
* Spell tables now default to empty tables, so unknown future client flavors degrade gracefully instead of raising nil-index errors.
* Internal cleanup, no behavior change: drop the unused `tonumber`/`GetSpellInfo` upvalues and the dead `GetSpellInfo` call in `UNIT_SPELLCAST_START`, remove redundant `and unit` guards after the early return in the combat-log handler, hoist the duplicated ranged-swing start out of the `SWING_DAMAGE` branches, and remove duplicate Mists spell entries.

### Fixed

* Fix the auto-attack toggle guard on WoW: Forever: the client fires the toggle as spell 6803 instead of classic's 6603, so the cast-state guards did not protect it — toggling auto-attack during a cast cleared the casting flag prematurely and skipped that cast's swing reset. Both toggle IDs are now recognized, with 6803 only on WoW: Forever.
* Fix duplicate melee swing anchor on WoW: Forever: a consumed next-melee ability (Heroic Strike, Cleave, Raptor Strike, Maul) fired the swing-timer START twice — once from the spellcast event and once from the native `PLAYER_SWING` anchor of the same swing. The spellcast anchor is now skipped on WoW: Forever, mirroring the ranged Auto Shot fix.
* Swing timers now stop on player death: `PLAYER_DEAD` cancels each active hand timer, fires `UNIT_SWING_TIMER_STOP` for it and clears cast/channel/attack state, on every client. Previously the bars sat stale after an in-place resurrection, which does not fire `PLAYER_ENTERING_WORLD`.
* Fix target unit lookup in `getUnit`: the second branch compared against the player id instead of the target id, so `UnitSwingTimerInfo("target", ...)` never returned data. `getUnit` is also guarded against being called before the units exist at load time.
* Fix parry haste handling: the PARRY combat-log branch was unreachable, so a defender never had its swing accelerated after a parry. The branch now runs before the source lookup, applies to both player and target, and only modifies an in-flight main-hand swing timer.
* Fix off-hand speed of player targets: `PLAYER_TARGET_CHANGED` checked a never-assigned `lib.isPlayer` instead of `target.isPlayer`, mirroring the main-hand speed onto the off-hand for every target.
* Fix off-hand expiration initialization in `PLAYER_ENTERING_WORLD`: it was computed from the main-hand swing and speed.
* Fix off-hand pause check in `UNIT_SPELLCAST_START`: it compared the main-hand expiration instead of the off-hand expiration.
* Fix ranged speed reads in `SwingStart` and `UNIT_ATTACK_SPEED`: `UnitRangedDamage` was hardcoded to the player, corrupting the target unit's ranged timer.
* Fix orphaned ranged timer in the classic `SPELL_CAST_START` handler: the previous timer was not cancelled and could end the fresh timer early.
* Fix Feign Death watcher ticker: a previous ticker is now cancelled before creating a new one, the ticker is cancelled when its unit is reset, and it gives up after 10 seconds if the cooldown is never observed.
* Fix `skipNextAttackSpeedUpdateCount` decrementing past zero (`tonumber(0)` is truthy in Lua).
* `WeakAuras.ScanEvents` now forwards the full event payload instead of only the unit id.

## [2.1.6] - 2026-09-24

### Changed

* Bump build version support of Retails.
* Bump build version support of Classic.
* Bump build version support of Burning Crusade Classic.
* Bump build version support of Wraith.
* Bump build version support of Mists of Pandaria.

### Fixed

* Fix TBC Steady Shot spell id (34120) in the no-reset swing spell list. Steady Shot no longer resets the melee swing timer on Burning Crusade Classic. Fixes #54.
* Fix undeclared global in UNIT_ATTACK_SPEED. A non-player target's offhand attack speed now correctly mirrors its mainhand. Fixes #56.

## [2.1.5] - 2025-07-07

### Changed

* Removed Heroic Throw from list of reset_swing_spells for Mists of Pandaria.
 
## [2.1.4] - 2025-07-07

### Added
* Add version support for Mists of Pandaria.

### Changed

* Bump build version support of Retails.
* Bump build version support of Classic.
* Bump build version support of Cataclysm.

## [2.1.3] - 2024-09-04

### Changed
* Improve first autoshot swing calculation.
* Maelstrom Weapon in SoD P4 prevents swingtimer reset.
* Bump build version support of Classic.

## [2.1.2] - 2024-05-18

### Fixed
* Fix auto shot cast time calculation. 

## [2.1.1] - 2024-05-17

### Changed
* Improve ranged swing timer accuracy for Classic version. Implemented cast time and retry logic of auto shot.

### Fixed
* Added missing UNIT_ATTACK_SPEED update for ranged.
* Fix Autto Attack/Auto Shot interaction for Cataclysm version.

## [2.1.0] - 2024-05-15

### Added
* Add WeakAuras EVENTS handler. Fire the lib events in Weakaura if the addon is loaded.

## [2.0.10] - 2024-05-14

### Fixed
* Add Feral Spirit to the reset_swing_spells list for Cataclysm version.

## [2.0.9] - 2024-05-14

### Fixed
* Add Lava Burst to the reset_swing_spells list for Cataclysm version.

## [2.0.8] - 2024-05-13

### Fixed
* Fixed attack speed update logic for Paladin in Classic version.

## [2.0.7] - 2024-05-13

### Fixed
* Fixed extra attacks logic. Extra attacks gain always reset swing timer. Removed skip next attack event logic to reflect current in game behavior.

## [2.0.6] - 2024-05-13

### Added
* Add version support for Cataclysm.

### Changed
* Bump build version support of Retails.
* Bump build version support of Classic.

## [2.0.5] - 2023-11-20

### Changed
* Bump build version support of Retails.
* Bump build version support of Classic.

## [2.0.4] - 2023-10-11

### Added
* Add Heroic Throw to the list of spells that reset swing timer.

### Changed
* Bump build version support of Retails.
* Bump build version support of Classic.
* Bump build version support of Wraith.

## [2.0.3] - 2023-07-13

### Added
* Add Shattering Throw to the list of spells that reset swing timer.

### Changed
* Bump tocversion support of Retails.
* Bump classicversion support of Wraith.

## [2.0.2] - 2023-03-31

### Changed
* Update tocversion support of Retails.

### Fixed
- Fix lib:UNIT_ATTACK_SPEED function unitGUID param.
- Fix Druid specific UNIT_ATTACK_SPEED handler. Spells that remove a druid form and reset the swing now correctly update the swing information. 
- Fix lib:ADDON_LOADED function. Allows lib:ADDON_LOADED to correctly initialize when another addon embeds the library.

## [2.0.1] - 2023-01-18

### Fixed
- Fix LUA error on SwingEnd method call.

## [2.0.0] - 2023-01-13

### Added
- Added support for target swing timer info.
- Added API EVENTS that reflect both player and target support with following format UNIT_SWING_TIMER_.
- Backward compatibility of previous API EVENTS with SWING_TIMER_ format for player unit.
- New api method UnitSwingTimerInfo to get swing informations for a specific unit.
- Added Backward compatibility for SWING_TIMER_INFO_INITIALIZED event

### Changed
* Update support of Retails to Dragonflight.
* Bump Wraith version to Ulduar patch.

## [1.4.2] - 2022-11-02

### Fixed
- Added timer nil check for SwingEnd method. Prevent nil value error.

## [1.4.1] - 2022-10-07

### Fixed
- Druid attack speeds are no longer snapshotted when the druid's form changes when the swing timer is full
- Druid attack speed changes following mid-swing form changes are now correctly reported when the swing ends.
- Fix Slam pause. Prevent LUA error when Slam is casting without autoattack toggled on or if auto attack is toggle of during the cast.
- Fix main and off hand timer cancellation on UNIT_ATTACK_SPEED event. Prevent timer to be cancelled when the UNIT_ATTACK_SPEED is not modify.

## [1.4.0] - 2022-09-26

### Added
- Added a callback event that gets fired once the library has been properly initialised, to let addons know they can start using the library's SwingTimerInfo method.

### Fixed
- Fix consistency of SWING_TIMER_STOP event fire logic.

## [1.3.2] - 2022-09-10

### Changed
- Update spells data.

### Fixed
- Removed Auto Shot from the reset_swing_spells for Retails. Auto Shot reset is managed with the ranged_swing list for this game version.

## [1.3.1] - 2022-09-07

### Changed
- Setup lib variables on PLAYER_ENTERING_WORLD instead of ADDON_LOADED.

### Fixed
- Fix Paladin Seal of the Crusader snapshot logic for Classic version. Prevent UNIT_ATTACK_SPEED update when aura is gained or removed.
- Fix Ranged swing reset logic for Classic version compatibility.

## [1.3.0] - 2022-09-05

### Added
- Added support for all active game version.
- Added Retails swing reset specificity.
- Added game version ranged swing reset specificity.
- Added swing reset on channeled spell stop.
- Project now supports BigWigs packager and now no longer contains source of other embeds

### Fixed
- Fix preventSwingReset flag. Prevent flag from being stuck to true after channeling a spell.
- Fix to version detection logic
- Attack speeds are now repolled 3s after addon init to resolve UnitAttackSpeed wrongly returning zero on first load of the game.

## [1.2.0] - 2022-08-30

### Added
- Add Feign Death ranged swing reset.

## [1.1.1] - 2022-08-29

### Canged
- Changed the logic to set prevent_reset_swing_auras flag. Set the value on SPELL_AURA_APPLIED and SPELL_AURA_REMOVED instead of setting the value on UNIT_SPELLCAST_START.

### Fixed
- Fix auto attack speed change offhand.

## [1.1.0] - 2022-08-27

### Added
- Added logic to ignore some Attack speed update. Prevent to update swing timer on UNIT_ATTACK_SPEED when Druid shapeshift.
- Added spell id for swing spell reset for Warlok, Mage and Priest Shoot ability.
- Added swing timer pause logic (Warrior Slam mechanic).
- Added LibStub version managment.
- Added channelled spell interaction logic.
- Added auto shot timer reset on Hunter Volley damage.

### Changed
- Init the Lib variable after ADDON_LOADED event.

### Fixed
- Fix Aura prevent swing reset check logic. Prevent looping multiple time in unit buff and correctly check spellId on prevent_reset_swing_auras Object.
- Fix Parry haste calculation.
- Fix target unit event handle as player unit event. Add unit value test that insure to only handle player events.
- Fix auto attack spell cast reseting casting flag.
- Fix ranged speed value. Remove multiplier logic as UnitRangedDamage API method now return the correct ranged speed value.

## [1.0.0] - 2022-08-23

### Added
- Initial version of the lib based on [SwingTimerAPI weakaura](https://wago.io/mfxY37Jl9)
