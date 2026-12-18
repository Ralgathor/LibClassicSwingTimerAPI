# Other ways to detect melee and ranged attack speed changes on Forever

Date: 2026-12-17. Status: first in-game run 2026-12-18 (results below). Basis: Blizzard's API docs and UI source for live build 1.60.1.71427
([Gethe/wow-ui-source @28a0b34](https://github.com/Gethe/wow-ui-source/tree/28a0b3411eda620d36866662e04400b8d27cdd2f)),
the project's own findings (`FOREVER_API_FINDINGS.md`, `HASTE_APPLICATION_FINDINGS.md`,
`TRANSITION_PARITY_PLAN.md`), and the retail 12.1.0 API notes. Nothing here has been run in game.
Every option is doc-level evidence plus a probe to confirm it.

The 1.60.2 PTR still has no exported docs (the `forever_ptr` mirror branch is at 71091), so there is
nothing new to read there yet.

## In-game results (2026-12-18, live build 1.60.1.71542, hunter)

One `/stl hs` run on a dual-wield hunter (Riztak, library MINOR 41).
Evidence: `docs/evidence/SwingTestLog-forever-2026-12-18.lua` (session
09:27, 1197 lines).

| Lead | Result | Evidence |
|---|---|---|
| 1. Combat text direction | **Works for Rapid Fire. Edges are not tied to a source.** All 4 Rapid Fire speed changes (2 casts, 2 fades) arrived in the same frame as `SPELL_AURA_START` / `SPELL_AURA_END` (dt 0.000). The other 6 speed fires were weapon swaps (EQUIP in the same frame) with no aura edge, which is correct. Unrelated aura edges are common: Aspect of the Hawk, 5 Deadly Aspects procs, 3 debuff pairs. | PAIR lines at 1841.5, 1856.5, 2165.8, 2180.9 |
| Deadly Aspects | **Fires no `UNIT_ATTACK_SPEED`**, in gain or fade. It does raise `SPELL_AURA_START` at the proc's Auto Shot and `SPELL_AURA_END` at the fade. | CTAURA at 1826.4 / 1838.4, 2166.0 / 2178.0 with no ATKSPEED |
| 2. Factor at the anchor | Confirmed: SPEEDCHG gives 1.300 (Deadly Aspects), 1.400 (Rapid Fire), the inverses at the fades, and 1.091 / 0.917 for a 2.40 / 2.20 main-hand swap. | SPEEDCHG lines |
| 3. Cast time | **Works for ranged.** Aimed Shot's `castTime` was never secret (0 secret reads in 37 checks, in and out of combat). In combat it moved in the same frame as the Rapid Fire speed fire: 1739 to 1242 ms (x1.400) at the cast, back (x0.714) at the fade. It also carries Deadly Aspects: 1739 to 1337 (x1.301), and 955 with both buffs up. | CASTTIME lines, 20 in combat |
| 4. Restriction event | State 1 (Activating) read plain at all 5 pulls and state 0 plain at every exit. **State 2 (Active) was never sent.** This is the same baseline as `PLAYER_REGEN_DISABLED`, with nothing extra. | RESTRICT lines |
| 5. Weapon tooltip | **Plain in combat.** After an in-combat main-hand swap from 2.40 to 2.20, 2.20 x (2.087 / 2.40) = 1.913, which equals the next SWING mainhand duration. One read 0.2 s after a swap had no slot 16 line yet (weapon in transit). | TOOLTIP equip lines at 2229.1, 2240.3, 2248.4 |
| Secrecy | All 16 probes ContextuallySecret (2), Slice and Dice, Flurry and Rapid Fire included: no whitelist. Auto Shot cooldown level 2. | SECRECY lines |

Caveats:

- The real Aimed Shot cast (`UnitCastingInfo`) is a constant 0.885 x
  `castTime` (1.539 / 1739, 1.184 / 1337, 0.846 / 955), probably a talent
  the field does not include. Only the ratio between two reads is usable,
  never the absolute value.
- Aimed Shot is a talent spell, so this only covers hunters who have it. The
  hunter's book had 7 spells with a cast time and none moved with melee
  haste: melee size is still unread.
- Whether `castTime` already moves at the Deadly Aspects aura edge itself was
  not checked in this run. The follow-up run below answers it.

### Follow-up: cast time at the Deadly Aspects aura edge (14:28 session)

Same hunter and build, SwingTestLog re-reading every cast time at each
aura edge (`ctaura`) and 0.1 s later (`ctaura+0.1`). Evidence:
`docs/evidence/SwingTestLog-forever-2026-12-18-ctaura.lua` (351 lines).
One pull, 4 Deadly Aspects edges plus one Aspect of the Hawk edge:

| Edge (GetTime) | Same frame | +0.1 s | Ground truth (next SWING ranged) |
|---|---|---|---|
| 486.595 START (Aspect of the Hawk) | no change | no change | 2.155, no haste: correct |
| 489.213 START (proc, with the Auto Shot) | no change | 1739 -> 1337, x1.301 | 1.658 at 491.286, SPEEDCHG x1.300 |
| 501.265 END (fade) | no change | 1337 -> 1739, x0.769 | 2.155 at 501.382 |
| 503.585 START (proc) | no change | **no change** | 1.658 at 505.614, so the proc was real |
| 515.593 END (fade) | 1739 -> 1337, x1.301 (the late proc read) | 1337 -> 1739, x0.769 | 2.155 at 515.710 |

Conclusions:

- `castTime` is plain in combat at the Deadly Aspects edges too, and gives
  the exact factor (1.301 / 0.769) before the next shot starts.
- It is **never updated in the same frame as the aura edge**. It was updated
  by +0.1 s at 3 of the 4 Deadly Aspects edges. At the proc at 503.585 it
  was still stale at +0.106 s; the change was only seen at the next read,
  at the fade 12 s later. The update lag is therefore about 0.1 s, but
  sometimes longer.
- The Deadly Aspects proc lands with an Auto Shot, and the swing that starts
  then still uses the old speed. Neither in-flight swing that a fade
  happened in (501.265, 515.593) was stretched: both ended 1.666 s after
  their start, so the fades are only seen at the next swing.
- A reader must not trust a single read near the edge. Re-read a few times
  after the edge (for example 0.1, 0.25 and 0.5 s), and once more at the
  next `PLAYER_SWING`, keeping the last value that changed.

What this means for the library:

- Hunters with Aimed Shot: the ranged haste factor can be read exactly in
  combat, including procs, from the ratio of Aimed Shot's `castTime` to its
  last value. Triggers: `UNIT_ATTACK_SPEED` (Rapid Fire) and helpful aura
  edges (Deadly Aspects). Read the cast time after a delay, never in the
  frame of the edge (see the follow-up above).
- Weapon swaps in combat (lead 5): the new hasted speed is the tooltip base
  speed times the cached hasted/base ratio. Implementable now.
- Melee haste: direction from the aura edge, size from the next anchor
  (lead 2). A rogue or warrior run is still needed to see if anything
  scales with melee haste.

## Where the library stands

A speed change has four parts: the instant it happens, its direction, which source caused it, and
its size. Today the library has:

| Part | Source today | Gap |
|---|---|---|
| Instant | `UNIT_ATTACK_SPEED` fire (plain event, no value) | none |
| Direction | Only for tracked casts (SnD) and the timed expiry window | every other fire is anonymous |
| Source | Player `UNIT_SPELLCAST_SUCCEEDED` spell ID | procs, group buffs, mob slows fire no cast |
| Size | Spell table factor, or the next plain `PLAYER_SWING` duration | unknown until the next swing |

The options below are ranked by how much of that gap they close for how little risk.

## 1. Combat text aura types give the direction of every edge (best new lead)

`COMBAT_TEXT_UPDATE` carries one plain string, `combatTextType`, with no secret flag in the docs
([CombatTextDocumentation.lua](https://github.com/Gethe/wow-ui-source/blob/28a0b3411eda620d36866662e04400b8d27cdd2f/Interface/AddOns/Blizzard_APIDocumentationGenerated/CombatTextDocumentation.lua)).
Blizzard's own handler shows four aura types for the player
([CombatText.lua lines 152 to 157](https://github.com/Gethe/wow-ui-source/blob/28a0b3411eda620d36866662e04400b8d27cdd2f/Interface/AddOns/Blizzard_CombatText/Shared/CombatText.lua)):

- `SPELL_AURA_START` (helpful aura gained)
- `SPELL_AURA_END` (helpful aura faded)
- `SPELL_AURA_START_HARMFUL` (debuff gained)
- `SPELL_AURA_END_HARMFUL` (debuff faded)

The aura name comes from `C_CombatText.GetCurrentEventInfo()`, which is `SecretReturns = true`, so
the name stays hidden. The type string is what matters: it says start or end, and helpful or
harmful. The project already uses this event for `PARRY` and the beta capture saw aura-type entries
in the mid-combat stream (`FOREVER_API_FINDINGS.md` 4.5), but no capture recorded the exact strings
and the transition-parity design treats every edge as having no direction.

Paired with a `UNIT_ATTACK_SPEED` fire in the same instant, this would give:

| Combat text type at the fire | Meaning |
|---|---|
| `SPELL_AURA_START`, no player cast | haste proc or external haste buff gained |
| `SPELL_AURA_END` | haste buff faded |
| `SPELL_AURA_START_HARMFUL` | attack-speed slow applied |
| `SPELL_AURA_END_HARMFUL` | slow removed |

What that unlocks in the existing plan:

- **Rule 3 (SnD fade)** no longer needs the combo-point expiry window. A helpful END plus a speed
  fire while `dynamicHasteActive` is set is the fade. That covers Improved Slice and Dice and
  restricted content where the combo-point read may be secret.
- **Phase B (Flurry)** no longer needs crit attribution through `UNIT_COMBAT`, which trails by
  0.10 to 0.30 s and also reports other players' crits. A helpful START plus a speed fire with no
  cast, on a character with Flurry talented, is the proc. A helpful END plus a fire is the charge-0
  fade.
- **Phase C (Deadly Aspects)** gets a real direction instead of parity counting.
- **Rule 5 (unexplained fires)** can at least mark the swing as "faster" or "slower" instead of
  doing nothing.

Open questions the capture must answer: whether the four types fire in combat on live; whether
they arrive in the same frame as the speed fire and in which order; whether a refresh fires a
START; how often an unrelated aura edge lands in the same frame as a speed fire.

## 2. Learn the size at the anchor, then reuse it

No new API. When a speed fire has a direction but no known factor, the next plain `PLAYER_SWING`
duration divided by the previous one gives the factor. Store it against the signature (class,
"helpful START with no cast", hand) for the session. Then:

- the matching END edge can un-haste immediately with the learned factor, and
- every later START with the same signature can apply it immediately.

After the first proc of a fight the library would be right mid-swing for Flurry, Deadly Aspects,
trinket procs and group buffs without a per-rank table. It also removes the need to measure
Flurry's Forever values by rank (1.05 to 1.25).

Risk: two different sources with the same signature would share a learned factor. Bound it the way
the plan already does: every decision is settled by the next anchor, so an error lasts one swing.

## 3. Cast time of a haste-scaled spell as a plain speed readout (ranged first)

`C_Spell.GetSpellInfo()` has no `SecretWhen...` flag on its returns in the live docs, and its
`castTime` field is plain
([SpellDocumentation.lua](https://github.com/Gethe/wow-ui-source/blob/28a0b3411eda620d36866662e04400b8d27cdd2f/Interface/AddOns/Blizzard_APIDocumentationGenerated/SpellDocumentation.lua)).
Every direct haste getter is locked (`GetHaste`, `GetMeleeHaste`, `GetRangedHaste`,
`GetCombatRating`, `UnitSpellHaste` are all `SecretWhenUnitStatsRestricted`), but a spell whose
cast time scales with attack speed would expose the same ratio.

In Classic, Aimed Shot's cast time scales with ranged haste effects other than the quiver (Rapid
Fire, Berserking, Quick Shots). That is from memory of Classic behavior and is not verified on
Forever. If it holds, `baseCastTime / currentCastTime` read at the `UNIT_ATTACK_SPEED` fire gives
the ranged haste factor directly, mid-combat, with no table. For melee I know of no Classic spell
that scales with melee haste, but Forever has new spells, so the probe scans the whole spellbook.

This is the only candidate that gives size at the instant of the change. It is also the most
likely to be closed if Blizzard notices it leaks a stat.

## 4. `ADDON_RESTRICTION_STATE_CHANGED` as the documented last plain read

The docs define state `Activating` (1) as: the restriction "is about to become active, but won't be
enforced until event dispatch has completed"
([RestrictedActionsConstantsDocumentation.lua](https://github.com/Gethe/wow-ui-source/blob/28a0b3411eda620d36866662e04400b8d27cdd2f/Interface/AddOns/Blizzard_APIDocumentationGenerated/RestrictedActionsConstantsDocumentation.lua)).
The library currently relies on the observation that `PLAYER_REGEN_DISABLED` still reads plain.
Reading all three speeds on `Activating` for type `Combat` (0) is the documented version of the
same thing, and state `Inactive` (0) is the earliest point to re-read. It adds no new information,
but it makes the baseline that options 2, 3 and 5 divide by more reliable.

## 5. Weapon swap in combat: tooltip base speed times the cached haste ratio

On a swap in combat, `SwingStart` reads `UnitAttackSpeed`, gets a secret, and falls back to the
cached speed, which is the old weapon's. The bar is wrong until the next anchor. The library
already parses the ranged weapon's tooltip speed (`Unit:GetRangedBaseSpeed`). Doing the same for
slots 16 and 17, and multiplying by `cachedHastedSpeed / cachedBaseSpeed` captured at the last
plain read, gives the new hasted speed immediately. `C_TooltipInfo.GetInventoryItem` carries no
stats restriction in the docs.

## 6. Low-odds checks worth one macro each

- **Auto Shot cooldown.** On Classic `GetSpellCooldown(75)` duration is the hasted ranged speed.
  On Forever it is `SecretWhenCooldownsRestricted`, but secrecy is per spell and retail whitelisted
  the GCD spell. `C_Secrets.GetSpellCooldownSecrecy(75)` answers it in one call.
- **Player `UnitCastingInfo`.** Plain for the player's own casts by the docs. The start and end
  times of a haste-scaled cast would confirm option 3's ratio after the fact.

## Closed, with the evidence

| Channel | Why it is closed |
|---|---|
| `UNIT_AURA` payload (added or removed lists) | "now delivers a fully secret payload while auras are secret" since 12.1.0 PTR 3 ([12.1.0 API notes](https://warcraft.wiki.gg/wiki/Patch_12.1.0/API_changes/notes)) |
| Tracking by aura instance ID | Instance IDs are secret; Blizzard's own Cooldown Manager has to unwrap them in a table addons cannot touch ([CooldownViewerSecure.lua](https://github.com/Gethe/wow-ui-source/blob/28a0b3411eda620d36866662e04400b8d27cdd2f/Interface/AddOns/Blizzard_CooldownViewer/CooldownViewerSecure.lua)) |
| Aura containers filtered to one spell | Spell ID filters only admit never-secret spells; sizes and anchors are secret-wrapped; Blizzard patched an `OnSizeChanged` aura-counting trick as an "exploit" in 12.1.0 PTR 8 |
| Haste getters and combat ratings | All `SecretWhenUnitStatsRestricted` in the live docs |
| Combat text aura name | `SecretReturns = true` |

### Reading the Cooldown Manager's buff icons: possible, not recommended

Retail addons such as [CDMAuras](https://www.curseforge.com/wow/addons/cdmauras) hook Blizzard's
Cooldown Manager to learn when a tracked buff becomes active. The Forever client ships the same
Cooldown Manager, and its buff items keep an active flag that is not hardened the way aura
containers are. I would not build the library on it:

- It only works if the player has the Cooldown Manager enabled and that buff tracked, and only if
  Blizzard's data offers Slice and Dice or Flurry there at all.
- It recovers exactly the aura state Blizzard hides on purpose. Blizzard has called the same kind
  of trick on aura containers an exploit and patched it, so this can break in any hotfix.

Options 1 to 3 use documented plain values and should be tried first.

## Probes

SwingTestLog runs all of these as a guided plan: `/stl hs` (M1_SESSION_SCRIPT B10).
The macros below are the stand-alone versions. Each fits in a macro. Record the build with `GetBuildInfo()`.

**P1, combat text direction (option 1).** Run once, then fight with Slice and Dice, a Flurry
warrior or shaman, and a mob that slows attack speed. Better still, add the four aura types as a
`CT` line in SwingTestLog next to the existing `ATKSPEED` line so the ordering is on record.

```
/run F=F or CreateFrame("Frame") F:RegisterEvent("COMBAT_TEXT_UPDATE") F:RegisterEvent("UNIT_ATTACK_SPEED") F:SetScript("OnEvent",function(_,e,a) if e~="COMBAT_TEXT_UPDATE" or a:find("AURA") then print(GetTime(),e,a) end end)
```

Expected if open: a `SPELL_AURA_START` line at the same timestamp as the `UNIT_ATTACK_SPEED` line
when the buff lands, and `SPELL_AURA_END` when it fades.

**P2, cast-time scan (option 3).** Run once with no haste buff (it stores the values), then again
in combat with a haste buff up (Rapid Fire, Berserking, Slice and Dice, Flurry). It prints every
spell whose cast time changed. A Lua error on the comparison means the field is secret in combat.

```
/run T=T or {} for i=1,300 do local n=C_SpellBook.GetSpellBookItemName(i,0) if not n then break end local s=C_Spell.GetSpellInfo(n) local c=s and s.castTime or 0 if c>0 then if T[n] and T[n]~=c then print(n,T[n],c) end T[n]=T[n] or c end end
```

**P3, restriction event (option 4).** Run once, then enter and leave combat.

```
/run R=R or CreateFrame("Frame") R:RegisterEvent("ADDON_RESTRICTION_STATE_CHANGED") R:SetScript("OnEvent",function(_,_,t,s) local a=UnitAttackSpeed("player") print(t,s,issecretvalue(a) and "SECRET" or a) end)
```

Expected: type 0 with state 1 prints a plain speed, state 2 prints SECRET, state 0 prints plain.

**P4, Auto Shot cooldown secrecy (option 6).** In combat, hunter.

```
/run local c=C_Spell.GetSpellCooldown(75) print(C_Secrets.GetSpellCooldownSecrecy(75),C_Secrets.ShouldSpellCooldownBeSecret(75),c and issecretvalue(c.duration))
```

Secrecy 0 (NeverSecret) or `false` on the second value would mean the ranged speed is readable.

**P5, weapon tooltip in combat (option 5).** In combat.

```
/run local d=C_TooltipInfo.GetInventoryItem("player",16) for _,l in ipairs(d.lines) do local r=l.rightText if r then print(issecretvalue(r) and "SECRET" or r) end end
```

Expected: a plain "Speed x.xx" line.

## Suggested order

1. P1 and P3 in one session (any class with a haste buff). If P1 is open, direction is solved for
   every source and option 2 becomes a small addition to the transition-parity handler.
2. P2 on a hunter. If Aimed Shot scales, ranged gets exact size at the fire.
3. P5 and the melee tooltip parse for weapon swaps, independent of the rest.
