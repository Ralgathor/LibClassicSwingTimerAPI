# M1 Session Script — library verification remainders + Classic+ spell probes

Consolidated in-game checklist for the M1 session (roadmap: 4everSwingTimer
docs/SPEC.md section 11). Everything here needs the beta client and play
time; nothing needs code changes first. Run in order - the dual-wield and
wand items double as verification for the addon's off-hand and ranged bars.

Client: WoW: Forever beta. Suggested: loglevel 2 + BugSack, and install the
current 4everSwingTimer build (it doubles as the test rig - its bars surface
exactly the library events under test).

LibStub minor is equal (34) on the 2.2.0-beta2 release and the
feature/forever-support build with the parry fix, so load order decides
which library copy wins: replace the embedded LibClassicSwingTimerAPI.lua
inside 4everSwingTimer's Libs/ with the fix-candidate build for the parry
items; do not rely on a second copy loading later.

## Part A - library §8.9 remainders

### A1. Dual-wield off-hand on Forever (never verified)

Char: any dual wielder (warrior/rogue/hunter melee).

1. `/run local L=LibStub("LibClassicSwingTimerAPI") local f=CreateFrame("Frame") L.RegisterCallback(f,"UNIT_SWING_TIMER_START",function(ev,u,s,e,h) print("START",h,s,e) end) L.RegisterCallback(f,"UNIT_SWING_TIMER_STOP",function(ev,u,h) print("STOP",h) end)`
2. Auto-attack a dummy. Expected: mainhand AND offhand START events
   interleaved, both hands' bars draining on their own cadence.
3. In 4everSwingTimer: both bars visible with correct labels; optional delta
   text sane.

### A2. Wand on Forever (assumed covered by PLAYER_SWING type 2)

Char: any caster with a wand.

1. Shoot Wand (5019) at a dummy with the same listener.
2. Expected: ranged START/STOP per shot with the wand speed; the addon's
   ranged bar tracks it. Note any anchor oddity (the library assumes
   PLAYER_SWING covers wands - this is the check).

### A3. Classic Era regression (all-client changes: PLAYER_DEAD reset etc.)

Char on Classic Era, melee.

1. Dummy: cadence identical to 2.1.x; parry haste visibly shortens the bar
   mid-swing (CLEU path) - this also confirms the addon renders UPDATE.
2. Die in the open world, accept an in-place resurrection: one STOP per
   active hand at death, clean START on the next swing, no errors.

## Part B - Classic+ spell probes (IMPROVEMENT_PLAN section 6)

### B1. Slam (candidate pause_swing_spells, Forever) - level 20+ warrior

With and without Improved Slam talented (talent 12862: removes the delay):

```lua
/run PS2=PS2 or CreateFrame("Frame") PS2:RegisterEvent("UNIT_SPELLCAST_START") PS2:RegisterEvent("UNIT_SPELLCAST_SUCCEEDED") PS2:SetScript("OnEvent",function(_,_,e,u,_,s) if u=="player" then print(e,s) end end)
```

1. Cast Slam mid-swing-cycle; record START/SUCCEEDED spell IDs; compare
   against PLAYER_SWING anchors (does the pause model or reset model match?).
2. `/run local n,_,_,_,_,_,id=GetSpellInfo("Slam") print(n,id)` - rank spell
   IDs straight from the spellbook.

### B2. Maelstrom Weapon (candidate prevent_reset_swing_auras, Forever) - Enhancement shaman

Caveat (2026-09-30 probe): aura data is blocked mid-combat on WoW: Forever -
UnitAura/C_UnitAuras error with "Auras cannot be accessed when secret". Run
this probe out of combat, or read the aura spell ID from the combat log's
SPELL_AURA_APPLIED records instead (docs/HASTE_APPLICATION_FINDINGS.md s4).

1. `/run local t={} for i=1,40 do local n,_,_,_,_,_,_,_,_,sid=UnitAura("player",i) if n then t[#t+1]=n.."="..sid end end print(table.concat(t,", "))`
   with stacks up - capture the aura spell ID.
2. Cast Lightning Bolt at 5 stacks (instant at rank 5): confirm it fires
   UNIT_SPELLCAST_SUCCEEDED that would otherwise reset the swing timer - and
   that the swing cadence is undisturbed.

### B3. Parry haste on Forever (UNIT_COMBAT handler shipped, needs final captures)

1. Outgoing parry: melee a frontal mob until IT parries YOU, with the UC macro
   from the appendix active. Expect the parry on the defender's tokens
   (target/nameplate), never "player" - the outgoing DODGE analog is captured
   (2026-09-30); the outgoing PARRY itself is not yet.
2. Dungeon mid-fight: UNIT_COMBAT tokens stay plain (display-feed channel),
   the lib fires UNIT_SWING_TIMER_UPDATE on player parries, the next
3. Parry direction coverage - RESOLVED (2026-09-30 third capture): player
   parries fire UNIT_COMBAT reliably (seven of seven) and outgoing parries do
   NOT haste the player (three observed, normal cadence after); the second
   capture's P-less hastes were most likely transcription loss. The formula is
   settled: no effect before 20% of the swing elapsed or at <=20% remaining;
   otherwise remaining -= 40% of weapon speed, floored at 20%. Optional
   confirmation: a parry landing 11-30% into the swing would pin the exact
   no-effect threshold line.
4. Late-band parry (early-band bug discriminator): with the same probe, catch
   a PA player line in the last 20% of the swing (more than 80% of the weapon
   speed after the last S). Normal cadence after = the early discard band is
   intended tuning and the tail matches the documented rule; a swing arriving
   LATER than normal (gap > weapon speed) = swapped-comparison bug confirmed
   (the lib would then model the delay as an engine deviation). Beta report
   drafted in FOREVER_API_FINDINGS section 8.10.
5. Verbatim capture - RESOLVED (2026-09-30 SavedVariables trace, 91 anchors,
   12 timestamped player parries): NO floor (parries with 1.014/1.433 s
   remaining landed at remaining-0.96, to 4-11 ms); no-effect threshold ~30%
   elapsed (no-effect at 0.718 s, effect at 0.742 s on the 2.4 s weapon);
   clamp-0 landings fire ~0.2 s later at the engine's next update.
   ApplyParryHaste updated accordingly; the third capture's conflicting
   parry timestamp was screenshot noise (its landing fits any effective
   parry under the no-floor rule).
   SUPERSEDED (2026-09-30 log-only join): the no-floor and ~30%-threshold
   readings were cross-stream artifacts (UNIT_COMBAT parry stamps sit
   ~0.55-0.72 s after the engine's parry instant relative to PLAYER_SWING
   anchors); the engine rule is the classic one with the 20% floor - see
   findings 8.10 FINAL.
6. Anomaly family (updated after the second verbatim trace): the anomaly
   lands swings at anchor + 60% of weapon speed with NO parry event, and
   ~4-5% of cycles show early re-anchoring landings (two shapes: ~0.6w gaps
   and 1.65-2.06 s gaps on the 2.4 s weapon). CRITICAL CONFOUND (findings
   8.10): the anomaly landing time is algebraically identical to the
   parry-haste landing for any parry before 60% of the swing elapsed, so
   individual mid-band parry readings cannot be attributed. Next probes:
   (a) single-mob fights to isolate the anomaly; (b) mid-band parries
   (t_p 0.72-1.4) hoping for normal-cadence follow-ups to bracket the
   no-effect threshold from above; (c) keep the trace armed - the library
   UPDATE lines let the model-vs-engine check run every session. Also:
   the dungeon run surfaced a getUnit secret-GUID crash (fixed - see
   findings 8.10); re-verify no Lua errors on the next run.
   RESOLVED (2026-09-30): the anomaly family is the classic rule's floor
   band - parries whose UNIT_COMBAT dispatch arrives after the
   already-hasted PLAYER_SWING and lands in the next cycle; in the combat
   log only ~2 of 688 no-parry cycles are off cadence (findings 8.10 FINAL).
7. Combat-log join (attribution for the anomaly): test /combatlog on the
   beta - run it, fight one mob, toggle off, check Logs for WoWCombatLog.txt
   and SWING_MISSED PARRY lines (the client writes this file itself; addon
   CLEU access remains refused, but the text log may not be restricted).
   If it writes: run /combatlog AND /4everswingtimer trace in the same
   session - join offline by wall-clock time (the trace session marker) and
   a shared event (a Judgement cast appears in both). The log gives source/
   dest attribution (whose attack was parried, extra SWING_DAMAGE lines),
   which settles the anomaly: unreported parries vs extra-attack procs vs
   engine-internal. PLAYER_SWING is not a combat-log event - the log is a
   join, not a replacement for the trace.
   PLAYER_SWING lands at the hastened expiry, no Lua errors.
   RESOLVED (2026-09-30): the join ran (two sessions, two weapon speeds);
   the log-only read settled the rule and the anomaly (findings 8.10 FINAL).

### B4. By-name aura presence mid-combat (C_UnitAuras.GetAuraDataBySpellName) - SPEC 10.5 probe 6

The one aura getter never probed on WoW: Forever. The 2026-09-30
investigation (HASTE_APPLICATION_FINDINGS sections 4 and 7) closed
GetPlayerAuraBySpellID (nil mid-combat with SnD up) and
GetAuraDataByIndex (throws "Auras cannot be accessed when secret while
tainted"); the section 7.1 source-level read assessed the stock UI's
by-index path only - the by-name getter is engine-side C and was never
tried. ForeverSwing's seal icon leans on it as its tier-1 read
(ref/ForeverSwing/Class.lua, in the 4everSwingTimer repo), claiming it
"still works when the game hides the names of individual buffs in
combat". One probe settles whether that claim is open or refuted on
this build.

NOTE (2026-10-04 session): every /run line below fits the client's
script-size cap. The first draft's mid-combat line did not ("cannot run
script too large") and never executed. Partials from that session: the
function exists, secrecy 2 re-confirmed for 5171, a plain localized
name; the out-of-combat baseline printed nil but was run without
confirming the buff was up, so it is not evidence; the mid-combat call
is still pending at capture time (RESOLVED below). SwingTestLog automates the rerun: /stl watch <name> (default "Slice and Dice") arms AURA lines that record every by-name outcome on UNIT_AURA and combat transitions, /stl scan (out of combat) is the M1 B2 index capture, /stl queue dumps IsCurrentSpell, and CASTSTART lines join Slam casts to swing anchors (M1 B1) - the tool was extended for this on 2026-10-04 (docs/tools/SwingTestLog).
RESOLVED (2026-10-04, build 70205): verdict 2 - dark. Nil at every
in-combat probe, including the aura's application instants; full plain
data out of combat on the same aura instance (and on the Well Fed
control, id 1248406). Recorded in HASTE_APPLICATION_FINDINGS section
7.1; evidence: docs/evidence/SwingTestLog-forever-2026-10-04.lua.

Char: rogue with Slice and Dice (5171 rank 1 / 6774 rank 2; the call
matches the name, not the ID) - the same aura the closed investigation
used. Paladin alternative: Devotion Aura (10290, always on) or Seal of
the Crusader (20162); substitute the spell ID below.

Setup, out of combat (captures the localized name - hardcoding English
names would not match on non-enUS clients, ForeverSwing's own caveat):

```lua
/run print("fn", C_UnitAuras and C_UnitAuras.GetAuraDataBySpellName) local s=C_Secrets and C_Secrets.GetSpellAuraSecrecy print("secrecy", s and s(5171))
/run local i=C_Spell.GetSpellInfo(5171) AURANAME=i and i.name print("name",AURANAME)
```

Expected: the function exists (ForeverSwing nil-guards it); secrecy 2
(ContextuallySecret - matches the 2026-09-30 classification probe); a
plain name. All three confirmed 2026-10-04.

Baseline, still out of combat, with the buff demonstrably up - for a
rogue use a food or elixir buff and set AURANAME to it (SnD does not
survive leaving combat; a nil with no buff up is a missing buff, not a
dark API):

```lua
/run AURANAME="Well Fed"
/run local ok,d=pcall(C_UnitAuras.GetAuraDataBySpellName,"player",AURANAME,"HELPFUL") print("ooc",ok,type(d),d and d.spellId,d and d.duration,d and d.expirationTime)
```

Expected: a full table, plain numbers (the by-ID call returned full data
out of combat for 10290 on build 70124). If this fails with the buff
definitely up, the call is dark on this client and the probe is moot.

Mid-combat (open world, auto-attack a mob with the aura up; set
AURANAME first - setup line 2, or AURANAME="Slice and Dice"):

```lua
/run local ok,d=pcall(C_UnitAuras.GetAuraDataBySpellName,"player",AURANAME,"HELPFUL") print("IC",ok,type(d))
/run print("byID same moment", C_UnitAuras.GetPlayerAuraBySpellID(5171))
```

The by-ID line re-confirms the gate is active at that instant (expected
nil), so a by-name table is a genuine divergence and not a missing buff.
If the IC line printed a table, still in combat, dump the fields (print
reveals the underlying number even for secret-flagged values, so pair
each raw read with its issecretvalue flag):

```lua
/run local d=C_UnitAuras.GetAuraDataBySpellName("player",AURANAME,"HELPFUL") if type(d)=="table" then print(d.spellId,d.applications,d.duration,d.expirationTime) end
/run local d=C_UnitAuras.GetAuraDataBySpellName("player",AURANAME,"HELPFUL") if type(d)=="table" then local s=issecretvalue print("sec",s(d.duration),s(d.expirationTime)) end
```

Verdicts - record in HASTE_APPLICATION_FINDINGS section 7.1, then flip
SPEC 10.5's probe list and the seal rows in 4everSwingTimer's
SPEC/BENCHMARK:

1. Throws the "Auras cannot be accessed when secret" error: the by-name
   getter shares the by-index gate. Presence stays closed - record it as
   the last aura call probed and dark. ForeverSwing's tier-1 claim is
   refuted on this build; its seal icon in combat is its tier-3 fallback
   alone (last cast + learned duration, blind to early consumption).
2. Returns nil: same verdict as GetPlayerAuraBySpellID - dark.
3. Returns a table with secret (or zeroed) duration/expirationTime:
   partial reopen. Presence alone, combined with UNIT_AURA (which fires
   fine mid-combat), gives application/removal edges: Flurry proc
   detection, Maelstrom Weapon stacks via applications if plain, seal
   consumption at Judgement. Expiry stays unschedulable from the data,
   but the removal edge observed at expiry closes the dynamic-haste
   one-swing lag (section 6) without waiting for the next PLAYER_SWING
   anchor.
4. Returns a full plain table: aura state becomes a library signal
   again - real expirationTime for the dynamic-haste table, Flurry,
   Maelstrom Weapon, Seal of the Crusader expiry. The section 6 expiry
   gap closes outright.

Optional, for verdicts 3 or 4: repeat once mid-dungeon (restricted
content is stricter - player SUCCEEDED spell IDs are unverified there,
open item 5), and dump the whole table once (for k, v in pairs(d) with
the issecretvalue guard per field) to map which fields stay plain.

### B5. Aura-count and combo-point reads mid-combat (UNIT_AURA edge-inference gates)

The 2026-10-04 capture found the one aura signal that survives combat:
UNIT_AURA fires at every application and removal instant, unidentified
(HASTE_APPLICATION_FINDINGS 7.1 item 4). Building inference on it is gated
on two reads, both automated into SwingTestLog (docs/tools/SwingTestLog):

1. `C_UnitAuras.GetAuraCount("player", "HELPFUL")` mid-combat: a plain
   count gives every UNIT_AURA edge a direction (+1/-1) and cuts false
   attribution. The tool logs a COUNT line on every UNIT_AURA fire and at
   combat transitions whenever the function exists; its session CAPS line
   records existence. Play any fight and read the lines.
2. `GetComboPoints("player", "target")` mid-combat with combo points up:
   a plain read makes SnD's expected expiry exact (duration is a known
   function of combo points), shrinking the expiry-watch window from
   9-21 s to milliseconds. Run `/stl cp` mid-fight with points up; the
   tool logs the read and its issecretvalue flag.

Char: rogue (the SnD fights are already the capture pattern). Verdicts -
plain counts/points: the edge-inference design becomes implementable
(file it in HASTE_APPLICATION_FINDINGS 7.1 item 4 and SPEC 10.5);
secret/nil/throw: the edge channel alone is too ambiguous, record both as
closed alongside the other aura reads, NeverSecret ask stays the only
path.
STATUS (2026-10-04 evening session, build 70205): the CAPS line read
`count=false cp=true` - `GetAuraCount` does not exist on this client,
that gate is CLOSED by nonexistence (no COUNT lines can ever appear).
`GetComboPoints` exists and read `CP 0.000 sec=false` mid-combat, but
2.3 s after the SnD cast consumed the points. RERUN: `/stl cp`
immediately after a Sinister Strike (points up, before spending) - one
read settles whether the edge-inference lead survives in weakened form
(exact expiry expectation from CP, no direction corroborator) or is
closed.

Night update: both manual `/stl cp` reads missed the points window (the
first mid-combat 2.3 s after the SnD cast consumed them; the night one
out of combat, 5 s before the pull). The tool now auto-logs `CP at-snd`
at every SnD cast (5171/6774) - an instant where points are guaranteed
up mid-combat, since the cast itself requires them. The next SnD cast
in any fight lands the decisive line with no user timing.

RESOLVED (2026-10-04 night, build 70205): the gate is OPEN - CP at-snd
read 1.000 and 2.000, sec=false both times, mid-combat at the cast
instants. Full chain captured end to end: cast 5837.353 (CP 1) ->
expected expiry 5846.353 -> fade edge at 5846.353 exactly (0 ms). The
SnD-half design is implementable as filed (findings 7.1 item 4); the
Flurry half still needs its crit-instant capture. One caveat recorded:
an out-of-combat fade near a reload boundary fired late (+1.96 s,
post-reload) - the mid-combat watch instances land at 0/+49/+2 ms.

Flurry half (2026-10-05 correction: the trigger is DETERMINISTIC in
classic data - every melee crit applies or refreshes Flurry while
talented, so the crit alone is the application signal and the aura edge
is optional corroboration, not identification; the probabilistic
candidate+anchor-settler design is Deadly Aspects' problem, not
Flurry's). Remaining unknowns for the capture (warrior at a higher
cap): the engine rule on Forever (does every crit trigger it, both
hands, refresh-on-crit) and the per-rank factor (talent read out of
combat). Expiry is swing-count driven under the classic rule (crits
refresh to 3 charges, swings consume them) - no combo-point read; the
library owns the swing stream. The Redoubt edge-simultaneity re-capture
is demoted to nice-to-have corroboration.

The hunter talent proc Wowhead Forever lists as spell 19552 "Deadly
Aspects" (classic-era 19552 = Quick Shots, the Improved Aspect of the
Hawk proc) is a ranged proc-class dynamic-haste source - the third
edge-inference family member after SnD (cast-class, chain validated)
and Flurry (crit-class, capture pending), and the easiest of the three:
its application correlates with PLAYER_SWING type 2 (the library logs
every ranged swing), and its duration is fixed in classic data (12 s),
so application and expiry are both edge-watchable with no combo-point
dependency. The existing tool captures it with no changes.

Char: hunter with Aspect of the Hawk and Improved Aspect of the Hawk
(note the talent rank).

1. Out of combat, proc up (shoot until it procs, then stop):
   `/stl watch Deadly Aspects` (the Wowhead-Forever name; fall back to
   any ranged haste buff visible) and `/stl aura` - the AURA line gives
   the actual spell ID, duration and applications: the Forever ID
   against classic 19552, the duration against 12 s.
2. `/stl note deadly-aspects rank N`, then shoot a dummy or mob: the
   tool logs every PLAYER_SWING type 2 (ranged anchors) and every
   UNIT_AURA edge mid-combat; proc application edges should sit at
   ranged-swing instants, and the anchor durations before/during/after
   give the factor (base/hasted ratio, the SnD-rank-2 method; classic
   reference 3/6/9/12/15 percent by rank - verify per rank on this
   client).
3. Let it fade mid-shooting: the fade edge vs application + duration
   is the expiry-watch datum (time-fixed class, like SnD).

This session also covers the ranged-reload probe (SPEC 10.5 probe 2)
CAVEAT (application half, 2026-10-05 review): an aura-gain edge at a
swing instant is expected from ANY on-hit effect (enchants, trinket and
talent procs key off the same swings) - swing+edge is a candidate
generator, not an identification. The settler is the next ranged
anchor's plain speed payload: hasted = real proc (candidate confirmed),
unchanged = revert (one shot of bounded error, self-correcting), with
the fade edge at the expected expiry as the temporal cross-check.
Step 2 analysis must therefore count false candidates - edges at
swing instants followed by an UNCHANGED anchor speed - against real
proc applications (anchor speed drops); if an enchanted weapon or
on-hit trinket is available, capture with it up for the noise
measurement.

and the hunter checklist items (SPEC 7 item 4) in the same fights.

The tool now also logs UNIT_ATTACK_SPEED (ATKSPEED lines, secrecy flags
included): the event fires live in combat (verified: weapon swap and the
SotC change) while its data reads are secret - if the B6 capture shows
ATKSPEED lines at the proc application instants, it is a far tighter
candidate generator than the aura edge (it fires only on real
attack-speed changes; on-hit procs that do not change attack speed do
not fire it), and it also answers the dynamic-haste fire question.
Tool notes: the tool logs UNIT_ATTACK_SPEED (ATKSPEED lines, secrecy flags,
the double-fire visible) on every fire, and SPEED lines (UnitAttackSpeed's
three returns plus UnitRangedDamage, num()-masked with issecretvalue flags)
at login, at the combat enter/leave restriction flips, and on demand
(`/stl speed`) - one fight re-verifies the findings 4.2 secrecy rule on the
current build. The ATKSPEED lines settle whether the event fires at
dynamic-haste cast instants (open item 4) and for ranged-only and
off-hand-only changes (the Layer-1 question).

CONFIRMED (2026-10-05, build 70205): UNIT_ATTACK_SPEED fires at the SnD
application instant (simultaneous with the cast, mid-combat, secret
payload) and at the expiry (+0.30 s after the fade edge, plain), and it
double-fires per change - any consumer must dedupe. The 4.2 secrecy rule
is re-verified with a boundary nuance: the combat-enter instant still
reads plain (the flip lands after the event).

ROUND 1 (2026-10-05): refresh-no-fire CONFIRMED twice; fade fire twice
more (+93/-24 ms vs the CP-formula expiry, matching the recast duration -
replace-on-recast confirmed); application fire 4 total; CP plain
mid-combat at 1.000 and 2.000.

ROUND 2 - CONFIRMED (2026-10-05): the mid-combat fade fired ATKSPEED x2
at +412 ms of the CP-formula expiry, secret payload, with the anchor
transition visible in the same fight (hasted 1.403/1.485 up to the fire,
unhasted 1.683/1.782 from 620 ms after it). The rogue side of the
transition-parity design is COMPLETE; the SnD implementation is no longer
capture-gated. Remaining: the warrior (Flurry charge-0) and hunter
(Deadly Aspects pair) captures.

Transition-parity verification list (findings 7.1 item 4): SnD recast
while active (expect NO fire); Flurry charge-0 fire at the 3rd swing's
landing; the Deadly Aspects gain/fade pair ~12 s apart; the combat-enter
plain-window bracket.
the cast instants).

### B7. Engine-drawn cooldown icon (value-sink visual check) - any class

The oracle runs (2026-10-05) proved `StatusBar:SetValue` accepts secrets
and that every read-back path is secret, but the probe bar sat off-screen:
nobody has seen whether an icon anchored to a secret fill lands in the
right place. This is the timeline concept's engine-drawn row. Display-only;
it cannot reopen the oracle.

1. Pick a spell with a cooldown between 6 and 30 s and cast it once out of
   combat (or note its spell ID).
2. `/stl sinkview` (follows the last spell cast) or `/stl sinkview <id>`.
   A movable panel appears: a 10 s bar with 0-10 s ticks, the spell icon
   riding the fill edge, a number top-right, and a native cooldown swipe
   at the right end. Out of combat everything reads plain - the baseline.
3. Pull a dummy or a mob, cast the spell mid-combat, and watch one full
   cooldown. Mark it: `/stl note sinkview <pass|fail> <what you saw>`.
4. `/stl sinkview off`, `/reload`.

PASS: mid-combat the icon parks at the right edge while more than 10 s
remain, then slides right to left along the ticks, agrees with the number
and the swipe, and reaches the left edge as the swipe ends. FAIL modes to
note: the icon freezes, jumps to one edge, vanishes, or drifts from the
swipe. The log carries `SINKVIEW remaining=secret` at the flip and an
ERROR line if `SetValue`, `SetText` or `SetCooldownFromDurationObject`
rejects the secret. Countdown digits on the swipe need the "Show cooldown
numbers" option; the swipe alone is enough.

### B8. Hunter shot mechanics (forever-hunter wiki review, 2026-10-14)

Source: the forever-hunter wiki (github.com/classic-hunter/forever-hunter/
wiki - Shot Mechanics, Spell and Ability Mechanics, Forever Beta Changes)
and Wowhead Forever spell data, cross-checked against the library on
2026-10-14. Commit c747275 shipped the no-reset entries step 1 verifies;
steps 2-5 are capture-only (no code until a verdict).

Wiki re-review (2026-12-15, pages rewritten 2026-10-25..31): Shot
Mechanics, Ability Mechanics and the patch notes now all say Auto Shot
fires during Aimed Shot, Multi-Shot and Sniper Shot (step 5 is mostly
settled), and they still list "a melee swing resets the ranged swing
timer" as current Forever behavior. The library now models that reset
(hunters, PLAYER_SWING melee anchor) and the wiki's retry rule (a failed
attempt delays the shot to the end of its 0.5 s retry when that is past
the expiry); steps 6 and 7 verify both.

Captured 2026-12-15 (verdicts: FOREVER_API_FINDINGS section 8.13): steps
1, 3 (melee), 5, 6 and 7a/7b are done. Step 6b failed and the retry rule
was reverted; step 7 confirmed the melee reset. The 2026-12-16 redo
(guided `/stl b8` plan) settled step 2, step 3a, step 4 (Disengage is rank
14273 on this character, not 781) and step 7c, and captured Deadly
Aspects. Only Sniper Shot in step 1 is left (not trained on this
character). The code written from the redo is re-tested in B9.

Char: hunter with Multi-Shot, Aimed Shot (any rank - all six exist on
Forever: 19434, 20900-20904; Multi-Shot is single-rank 2643), Sniper
Shot if trained (talent, 4 s cast: 1310687 / 1310785 / 1310786), Rapid Fire
(3045) and Disengage (781), a ranged weapon and a slow melee weapon
(3.5 s or slower widens the step 1-2 windows). Use a dummy or a
slow-hitting mob you can stand in melee with.

Steps 1-2 need two targets: the shots cannot be cast inside the melee dead
zone, but the melee swing timer is the player's, not the target's. Melee
target A, and cast the shots at target B (a second dummy or mob, outside
the dead zone and in line of sight) without retargeting: `/focus` B once,
then cast through `/cast [@focus] Multi-Shot` / `/cast [@focus] Aimed Shot`
macros. Turn Forever's melee/ranged auto-switching OFF for steps 1-5.

Rig: SwingTestLog only. Since 2026-12-16 it also logs the Auto Shot edges
the old chat probe caught (`AUTOSHOT failed 75` for FAILED_QUIET,
`AUTOSHOT on|off` for the autorepeat toggle), so no `/chatlog` and no
`/run` probe are needed. `/stl b8` runs the remaining redo steps as a guided
plan: it prints each step's instructions, logs the `b8-<id>` marker and an
aura scan by itself, and `/stl next` / `/stl again` / `/stl back` move
through it (`/stl b8 4` starts at step 4). `/reload` at the end writes the
file. Hand-typed `/stl note` markers still work for anything off-plan.

1. Multi-Shot and Aimed Shot while meleeing (verifies c747275). Melee
   target A (no Auto Shot), cast Multi-Shot at the focus B a few times
   mid-swing, then Aimed Shot a few times (and Sniper Shot, CASTSTART
   about 4 s before the CAST line, if trained). If a cast stops the melee
   auto-attack (a PLAYER_LEAVE_COMBAT line at the cast), note it and
   restart the attack right after the cast - the timing read below still
   holds, a ready swing fires at once. The library rule needs the cast to
   fire UNIT_SPELLCAST_START: read the log for CASTSTART 2643 / 194xx-209xx
   about 0.5 s / 2 s before the CAST line.
   - CASTSTART present, next SWING mainhand on the old cadence (gap from
     the previous anchor = weapon speed), no library STOP+START pair at
     the CAST instant: entries correct as shipped.
   - CASTSTART present, next SWING one full weapon speed after the CAST
     line: the engine does reset - revert the entry for that spell.
   - No CASTSTART (hidden cast, like Auto Shot): the entry is inert; no
     change needed, record it.
   - Note the spell ID on the CAST lines - it must be one of the IDs above.
2. Aimed Shot clip window. Melee target A, then start Aimed Shot at the
   focus B just before a melee swing is due (swing bar more than half
   drained) so the swing comes due inside the 2 s cast. Read the next
   SWING mainhand line against the library's CLIPPED line:
   - SWING lands on its due time during the cast: the library's CLIPPED
     restart (Unit:SwingEnd, `hand ~= "ranged"` branch) is wrong for
     no-reset casts - fix candidate: skip the clip when
     preventSwingReset is set.
   - SWING lands at the cast end (or later): the clip model is right;
     record the landing offset from the CAST line.
   - Repeat with Sniper Shot if trained: its 4 s cast always spans a
     melee swing, so the library fires CLIPPED on every cast - the same
     verdicts apply, and a wrong clip model shows up there on each cast.
3. Rapid Fire mid-cycle (dynamic vs snapshot). Two passes:
   (a) Auto Shot the dummy from range, cast Rapid Fire mid-cycle;
   (b) melee the dummy, cast Rapid Fire mid-swing.
   For each, read the anchor straddling the cast:
   - The swing in flight lands early (remaining time divided by the
     factor) and the next payload is hasted: dynamic - the shipped entries
     (dynamic_haste_spells and dynamic_ranged_haste_spells 3045) stand;
     check the library UPDATE matches the landing.
   - The swing in flight lands on its old time and only the next one is
     hasted: snapshot - remove both 3045 entries (the payload already
     re-anchors; the shipped rescale would land swings early).
   - Factor: base/hasted payload ratio. Wowhead Forever lists 41%, the
     wiki 40% - the payload settles 1.40 vs 1.41 (shipped: 1.4). Also note whether
     ATKSPEED fires at the cast and at the fade 15 s later.
4. Disengage with Auto Shot on. Start Auto Shot, step into melee range,
   Disengage (781, flagged "Stops auto-attack" on Wowhead Forever):
   - AUTOSHOT off at the cast, no further SWING ranged: the
     library's isShooting clears - no change.
   - No AUTOSHOT off but ranged SWING lines stop: the library's
     ranged bar keeps predicting shots - fix candidate: clear isShooting
     on SUCCEEDED 781 (Forever).
   - Also note whether melee auto-attack stops (PLAYER_LEAVE_COMBAT line).
5. Auto Shot during a cast (the wiki now says it fires; confirm). Auto
   Shot from range and cast Aimed Shot repeatedly through several cycles:
   - Ranged SWING lines keep their cadence through the casts, no HP
     FAILED_QUIET 75: Forever Beta Changes is right (Auto Shot fires
     during casts) - the library's no-ranged-pause rule stands.
   - AUTOSHOT failed 75 lines during the cast, ranged SWING delayed: Shot
     Mechanics is right (a cast blocks the shot and starts the 0.5 s
     retry) - the FAILED_QUIET handler already models it; check its UPDATE
     matches the landing.
6. Melee/ranged auto-switching (Forever option; the Shot Mechanics wiki
   says it creates extra Auto Shot attempts). Enable it, Auto Shot the
   dummy, walk into melee range, let it swap to auto-attack, then step back
   out to range:
   - AUTOSHOT off on the swap to melee and AUTOSHOT on on the swap
     back: the library's isShooting follows the switch - no change.
   - No AUTOSHOT off but AUTOSHOT failed 75 lines while in melee:
     the library keeps a phantom ranged bar (UPDATE ranged reason=movement
     with no SWING ranged) - fix candidate: clear isShooting on the switch
     signal, whatever the capture shows it to be.
   - FAILED_QUIET 75 more than 0.5 s before the ranged expiry: the
     library ignores it (no UPDATE ranged reason=movement); an UPDATE
     there, or a STOP before the next SWING ranged, means the guard failed.
   - FAILED_QUIET 75 less than 0.5 s before the expiry, or after it: the
     library gives an UPDATE ranged reason=movement at FAILED_QUIET +0.5 s.
     Read the next SWING ranged against it:
     - SWING lands at about FAILED_QUIET +0.5 s (later than the old
       expiry): the wiki's retry rule holds on Forever - no change.
     - SWING lands on the old expiry: a failure before the weapon is ready
       does not delay the shot on Forever - restore the guard to
       `now > rangedExpirationTime - castTime` (Forever only, or both
       flavors if Classic Era shows the same).
       (Result 2026-12-15: this branch - the guard is restored on both
       flavors; a Classic Era capture may reopen it there.)
   - To provoke the case without the auto-switch: spam `/cast !Auto Shot`
     during the last half second of the ranged bar (the wiki's repeated
     activation case). Also count whether every 0.5 s retry fires its own
     FAILED_QUIET 75 (a chain) or only the first attempt does.
7. Melee swing resets the ranged swing (Forever; wiki Known Bugs). Auto
   Shot the dummy, wait until the ranged bar is over half drained, step
   into melee range and let one melee swing land (auto-switch OFF; start
   melee by hand), then step out and restart Auto Shot:
   - Next SWING ranged at about melee SWING + ranged speed: the reset is
     live - the library's START ranged reason=reset at the melee swing
     stands; check its expiry matches the SWING ranged line.
   - Next SWING ranged on the old ranged cadence (as soon as Auto Shot is
     back): Blizzard fixed it - remove the `unit.class == "HUNTER"` reset
     in lib:PLAYER_SWING.
   - Repeat once with Raptor Strike as the melee hit (it anchors through
     PLAYER_SWING too), and note whether a Disengage or Wing Clip without
     a white swing resets ranged (the library assumes not).

Verdicts: record in FOREVER_API_FINDINGS (new subsection, hunter shot
mechanics) and update the [Unreleased] changelog entries for steps 1, 6
and 7.

### B9. Re-test of the merged hunter code (PR 59, 2026-12-16)

The B8 redo captured the game's behaviour; the code built from it (Aimed
Shot clip skip, Rapid Fire split and fade) was written afterwards and has
not run in a capture yet. Same char, targets and focus macro as B8,
melee/ranged auto-switching OFF. Rig: SwingTestLog, `/stl b9` runs the
steps as a guided plan (`/stl next`, `/stl again`, `/stl back`), `/reload`
at the end writes the file. Rapid Fire steps need it off cooldown: wait
it out, or `/stl next` to skip a step.

Before starting: `/reload` once so both library copies (standalone and
4everSwingTimer) load the merged code. Both still say MINOR 39, the same
number 2.3.0 shipped with, so if any other addon embeds a 2.3.0 copy the
merged code may not be the one running; the SESSION line cannot tell
them apart until the release bump.

1. `as` - Aimed Shot while meleeing (clip skip). Auto Shot off, melee A,
   cast Aimed Shot at the focus B 5 times so swings come due mid-cast.
   - Pass: no CLIPPED line, no `START mainhand reason=clip`; each SWING
     mainhand lands on the old cadence and the library's START at that
     anchor is `reason=swing`.
   - Fail: CLIPPED (or a reason=clip START) during an Aimed Shot cast -
     the skip did not apply; note the CASTSTART id.
2. `rf` - Rapid Fire on a shot in flight, mid-bar (split model). Auto
   Shot from range, Rapid Fire alone when the bar is about half full,
   keep shooting through the fade.
   - At the cast: `UPDATE ranged reason=haste` whose left= equals
     0.5 + (old left - 0.5) / 1.4. The next SWING ranged should land
     within ~0.05 s of that expiry.
   - At the fade (ATKSPEED line ~15.4 s after the cast): `UPDATE ranged
     reason=haste` with left = old left x 1.4; the next SWING ranged
     should land within ~0.05 s of it. Fail: the shot lands more than
     0.1 s off either prediction, or no UPDATE at the fade.
3. `rfl` - Rapid Fire in the last half second before a shot (window
   clamp). The shot in flight must not move: either no UPDATE ranged at
   the cast, or one whose expiry equals the old one. The next shot is
   hasted (SWING ranged duration about speed / 1.4). Fade: as step 2.
4. `rfm` - Rapid Fire in melee (melee fade, never captured). Auto Shot
   off, melee A, Rapid Fire mid-swing, keep meleeing through the fade.
   - At the cast: `UPDATE mainhand reason=haste` (remaining / 1.4), next
     SWING mainhand within ~0.06 s of it (B8 step 3 melee result).
   - At the fade: the library does not touch melee. Record when the
     SWING mainhand straddling the fade lands compared with the library's
     expiry: on time means the game leaves the in-flight swing alone (no
     change); late by remaining x 0.4 means the game slows it back down
     like ranged, and the ranged fade rule should cover melee too.

Verdicts: FOREVER_API_FINDINGS 8.13 (B9 results), and drop "Not yet
tested in game" from the matching [Unreleased] changelog entries.

Result (2026-12-16, 13:52 session): step 1 passed. Steps 2-4 showed the
split model and the ranged fade rule were wrong and the melee fade was
missing; the library now speeds up only the Auto Shot cast at the cast,
leaves the shot in flight alone at the fade (except one fired after the
buff's true end), and slows melee back down. That code needs one more `rf`
and `rfm` pass (`/stl b9 rf`).

### B10. Speed-change signals (live 1.60.1, 2026-12-17)

Five readable leads for the direction or size of a mid-combat attack-speed
change, read from the live API docs (build 71427) and never run in game.
Background: `docs/SPEED_CHANGE_SIGNALS.md` (2026-12-17). Rig: SwingTestLog, `/stl hs` runs the guided plan (`/stl next`,
`/stl again`, `/stl back`); every step logs the SECRECY, CASTCHK, TOOLTIP
and SPEED probes, and the last `/stl next` prints and logs the VERDICT
lines. `/reload` at the end writes the file. Any class; skip a step your
class cannot do with `/stl next`. Best coverage: a rogue (Slice and Dice) and
a hunter (Rapid Fire, Aimed Shot), one `/stl hs` run each.

Steps (`/stl hs`):

1. `base` - out of combat, no haste buff, weapons on. Reads the baseline
   cast times, tooltips and secrecy.
2. `pull` - fight a mob 10 s, kill it, leave combat.
3. `haste` - gain and lose a haste effect while fighting, 3 times (SnD
   expiry, Flurry proc and fade, Rapid Fire then Deadly Aspects).
4. `cast` - hunter: Aimed Shot with Rapid Fire up, then after it fades.
5. `slow` - optional: a mob that slows your attack speed.
6. `swap` - weapon swap in combat, fight 5 s, swap back.

What each lead's lines mean:

- Lead 1, combat text direction. `CTTYPE first <type>` lists every type
  string the client sends (once each). `CTAURA SPELL_AURA_START|END[_HARMFUL]`
  lines are the aura edges; `PAIR <type> ct-first|atk-first dt=` is logged
  when one lands within 0.25 s of an ATKSPEED fire.
  - Pass: in combat, a gain pairs with `SPELL_AURA_START` and a fade with
    `SPELL_AURA_END` on every haste change in step 3, dt near 0.
  - Fail: no CTAURA lines in combat, or edges that never pair.
  - Record: how many unrelated aura edges pair by chance (VERDICT 1 counts),
    and whether a refresh (SnD recast while up) logs a START.
- Lead 2, factor at the anchor. `SPEEDCHG <hand> a->b factor=` gives the
  old/new ratio at the first swing after a change. Check it against the
  known factors (SnD 1.2, Rapid Fire 1.4) to confirm the learned-factor idea.
- Lead 3, cast time readout. `CASTTIME <reason> <id> <name> old->new factor=
  in-combat` is logged when a spellbook cast time moves; `CASTCHK` counts the
  checks and any secret reads.
  - Pass: an in-combat CASTTIME line at an ATKSPEED fire whose factor
    matches the haste (Aimed Shot 1.4 under Rapid Fire).
  - Fail: CASTCHK `secret=` above 0 in combat, or no change while a haste
    buff is up.
- Lead 4, restriction event. `RESTRICT type=0 state=1` is the documented
  "Activating" dispatch. Pass: `mh=` plain there, secret at `state=2`.
- Lead 5, weapon tooltip. `TOOLTIP <reason> slot= speed= in-combat` after
  the step 6 swap. Pass: a plain `Speed x.xx` in combat.
- Secrecy. `SECRECY ... aura(...)` gives `C_Secrets.GetSpellAuraSecrecy`
  for SnD, Flurry (warrior and shaman ranks, plus by name) and Rapid Fire:
  0 means whitelisted. `autoshot-cd level=` 0 or `now=false` in combat means
  the Auto Shot cooldown is readable (and the CD line beside it shows dur=).

On Classic Era the same plan runs as a control: CLEU `AURA` lines give the
ground truth next to the CTAURA lines.

Verdicts: the VERDICT lines, copied into `HASTE_APPLICATION_FINDINGS.md`
section 7.1 with the build number.

Result (2026-12-18, build 71542, hunter, 09:27 session): leads 1, 2, 3
(ranged) and 5 pass, lead 4 adds nothing, and no aura is whitelisted. Rapid
Fire pairs with the aura edges; Deadly Aspects fires no UNIT_ATTACK_SPEED
but does raise aura edges; Aimed Shot's cast time tracks ranged haste in
combat (x1.400, x1.301); the weapon tooltip reads plain in combat. Details
and caveats: `docs/SPEED_CHANGE_SIGNALS.md`. Still open: a rogue or warrior
run (melee).

Result (2026-12-18, 14:28 session, `CASTCHK ctaura`): Aimed Shot's cast
time carries Deadly Aspects in combat (x1.301 at the proc, x0.769 at the
fade) but only after the aura edge: never in the same frame, by +0.1 s at
3 of 4 edges, and later than that at one proc. Details:
`docs/SPEED_CHANGE_SIGNALS.md`, "Follow-up".

## Part C - addon beta checklist (SPEC section 7, items not yet covered in effect testing)

1. Hunter: ranged bar per Auto Shot; strafe mid-shot reschedules once
   (amber); sustained strafe holds amber until standing (recast signature).
2. Cast mid-swing: interrupt treatment - red fill + red pip + outer halo +
   shake, then restart.
3. Parry: green stack (fill + spark + halo + pop) on real parries only.
   With the parry-fix library loaded the stack fires in real time at the
   parry (mid-swing UNIT_SWING_TIMER_UPDATE) and the landing stays quiet;
   on the beta2 library it fires at the hastened landing (early-landing
   fallback) and ordinary swings stay quiet (frame-race fix).
4. Dungeon pull mid-fight: no Lua errors, bars accurate (restricted content).
5. Reload: settings, position, palette persist.

## Part D - [Unreleased] build regression (event reason, single-frame dispatch, reschedule helper)

Covers the Unreleased CHANGELOG entries: the `reason` argument on
START/UPDATE, the shared event frame, `Unit:StopSwings` on target change and
loading screens, player-only unit events on Forever, and the
`Unit:Reschedule` helper. Everything here touches every client, so it runs
on Classic Era and WoW: Forever, plus one client with Slam for D9.

Rig: SwingTestLog (logs `reason=` on every START/UPDATE line; `reason=-`
means an older library copy won), BugSack on (pass = zero Lua errors for
the whole session), `/stl note TEST Dn <name>` before each step. After the
session: `/reload`, then
`luajit docs/tools/analyze-swingtestlog.lua <SavedVariables/SwingTestLog.lua>`.
Save the raw log in `docs/evidence/` and write a report like
`CLASSIC_ERA_REGRESSION_2026-10-02.md`.

| # | Client | Do | Expect |
|---|---|---|---|
| D1 | Era, Forever | Melee a dummy ~1 min; repeat dual-wielding | `START ... reason=swing` per swing, analyzer shows no drift; the first off-hand swing after the attack toggle is `UPDATE offhand ... reason=attack` |
| D2 | Era, Forever | Get parried (fight a mob from the front) | `UPDATE mainhand ... reason=parry`, landing matches the analyzer's prediction |
| D3 | Era, Forever | Slice and Dice (or Flurry) mid-swing | `UPDATE ... reason=haste` |
| D4 | Era, Forever | Hunter: Auto Shot a dummy, then strafe during the shot | `START ranged ... reason=swing`; Era also `UPDATE ranged ... reason=autoshot` per shot; strafing gives `UPDATE ranged ... reason=movement` |
| D5 | Era | Hard-cast a spell while meleeing: once early in the swing, once as it comes due | `START ... reason=reset`; then `START ... reason=clip` followed by `CLIPPED` |
| D6 | Era | Mid-fight, switch target away from a mob that is swinging at you | Immediate `STOP target`, then `INIT target`; no stray `STOP target` later at the old swing's landing |
| D7 | Forever | Target a caster mob while it hard-casts | No target events other than `INIT target` (no `START target`) |
| D8 | Era, Forever | Die mid-swing (in-place resurrection); separately, take a loading screen mid-swing | One STOP per active hand, `/stl state` reads PARKED, nothing stray afterwards |
| D9 | Wrath, Cata or Mists | Slam while meleeing; also interrupt a Slam | `PAUSED`, then `UPDATE ... reason=pause`; exactly one STOP per swing (the helper's cancel-before-rearm) |
| D10 | Era (or Forever) | Load this build with a local MINOR bump to 38 (do not commit it - release step) next to an addon embedding 2.2.0 (MINOR 37) | One START per swing, `reason=` set (this copy won). Control: with MINOR left at 37 the old copy wins (`reason=-`) and the fix does not run; before the fix every swing logs START/STOP/START in the same frame (analyzer "early restart") |

Minimum: D1-D8. D9 is the only exercise of the reschedule helper's one
behavior change; D10 needs a second addon that embeds 2.2.0.

## Exit criteria

All A/B items recorded (verdicts in the respective plan docs); C green with
no errors. Then: library 2.2.0 stable release prep (M2), addon 1.0.0-beta1
packaging and publishing prep (M4/M5: CurseForge/Wago name check, project
IDs, repo secrets, first packager run).
