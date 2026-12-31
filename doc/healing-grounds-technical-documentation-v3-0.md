# Healing Grounds — Technical Documentation

> Version 3.0 · 2026-12-31
> Companion gameplay guide: `GAME_GUIDE.md` (French) and creature codex: `CREATURES.md`.
> v3.0 integrates the v2 design iteration: social layer (gatherings, excursions, collective projects), narrative chapters, world clock, progressive action unlocking, conditional ending, and a reduced roster of 16 creatures.

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Architecture](#2-architecture)
3. [Technology Stack](#3-technology-stack)
4. [File Structure](#4-file-structure)
5. [Entities (Data Model)](#5-entities-data-model)
6. [Pages](#6-pages)
7. [Components](#7-components)
8. [Game Logic Modules](#8-game-logic-modules)
9. [Internationalisation (i18n)](#9-internationalisation-i18n)
10. [Game Mechanics Reference](#10-game-mechanics-reference)
11. [Audio & Ambience System](#11-audio--ambience-system)
12. [Ending System](#12-ending-system)
13. [Adding New Content](#13-adding-new-content)
14. [Per-Player World & RLS](#14-per-player-world--rls)
15. [Changes since v2.1](#15-changes-since-v21)

---

## 1. Project Overview

**Healing Grounds** is a bilingual (EN/FR) narrative healing game built with React + Tailwind CSS on the Base44 platform. The player travels across six locations, encountering wounded creatures, and uses a combination of actions, items, empathy, restraint, music and storytelling to restore them to health — while tending to their own wellbeing and weaving a living social fabric between the creatures themselves.

### Core design pillars

- **Empathy over combat** — no hit points, only trust and wellbeing stats.
- **Care is a social weave** — gatherings, shared outings and collective projects are first-class mechanics, not decoration.
- **Trauma-aware gameplay** — the player carries personal fears (cynophobia, acrophobia, agoraphobia) that limit actions until healed by helper creatures. Helper creatures are the tutorial.
- **Player state matters** — a depleted healer heals poorly (harder fatigue, social exhaustion blocks the social layer); self-care is required.
- **Narrative chapters** — every creature's story unfolds in 3 chapters with evolving behaviour and creature-initiated requests.
- **Gentle tempo** — a world clock creates soft tension (benign creatures shift severity if neglected) with never any irreversible loss.
- **Personality engine** — four archetypes shape how actions land; failures always come with a compassionate hint.
- **Living social bonds** — bonds form through shared experiences, tick passively, and passively boost social healing (wired).
- **Severity tiers** — benign / reparable / irreversible (equilibrium, never "healed").
- **Conditional narrative ending** — the ending reflects *how* the player healed, assembled from conditional bilingual fragments.

---

## 2. Architecture

```
src/
├── pages/           # Full-page React components (routed)
├── components/
│   ├── game/        # Game-specific UI components
│   └── ui/          # shadcn/ui primitives
├── lib/             # Shared utilities, hooks, constants, logic
├── base44/entities/  # JSON schema definitions for the Base44 database
└── api/             # Base44 SDK client initialisation
```

Client-only architecture — all game logic runs in the browser; Base44 is a persistent store. State management: TanStack React Query for server state, `useState` for local UI state. Realtime entity subscriptions via `base44.entities.<Name>.subscribe()`.

---

## 3. Technology Stack

| Layer          | Technology                              |
|----------------|------------------------------------------|
| UI Framework   | React 18                                |
| Styling        | Tailwind CSS + shadcn/ui components     |
| Animations     | Framer Motion                           |
| Icons          | Lucide React                            |
| Data Fetching  | TanStack React Query v5                 |
| Routing        | React Router DOM v6                     |
| Backend/DB     | Base44 Platform (entities + SDK)        |
| i18n           | Custom `LangContext` (`lib/i18n.jsx`)   |
| Audio          | HTML5 `Audio` + custom ambience engine  |

---

## 4. File Structure

```
src/
├── GAME_GUIDE.md             # Gameplay rules (FR)
├── CREATURES.md              # Creature codex (FR, 15 creatures)
│
├── pages/
│   ├── Home.jsx              # World map, search, dashboard, world clock, progression
│   ├── Encounter.jsx         # Single-creature interaction (chapters, actions, invites)
│   ├── Gathering.jsx         # NEW: gatherings / excursions / projects screen
│   ├── Journal.jsx           # Log, gallery, chapter scenes, bond events
│   └── SocialMap.jsx         # Living social web + projects + memories
│
├── components/game/
│   ├── ActionOutcome.jsx     # Outcome toast (+ compassionate backfire hint)
│   ├── CreatureCard.jsx      # Home tile (chapter badge)
│   ├── ChapterBanner.jsx     # NEW: current chapter + pending request display
│   ├── DashboardTiles.jsx
│   ├── EndingFlame.jsx       # NEW: conditional narrative ending screen
│   ├── FloralDivider.jsx
│   ├── HealingAction.jsx
│   ├── IntroduceModal.jsx
│   ├── GatheringComposer.jsx # NEW: pick guests, location, festive item
│   ├── ProjectBoard.jsx      # NEW: 3-step collective project tracker
│   ├── ExcursionPicker.jsx   # NEW: pick creature + destination
│   ├── InventoryPanel.jsx    # (+ RecipeBook + fragments)
│   ├── ItemFound.jsx
│   ├── LangToggle.jsx
│   ├── LocationCard.jsx
│   ├── NarrativeFragment.jsx
│   ├── IntroGuide.jsx        # 5-step onboarding
│   ├── ProgressionPanel.jsx  # (+ gatherings & projects memories)
│   ├── NarrativeSkillAction.jsx
│   ├── PlayerStatus.jsx
│   ├── ReadTheRoomModal.jsx
│   ├── RecipeBook.jsx
│   ├── RestraintProgress.jsx
│   ├── RestartConfirm.jsx
│   ├── SelfCareModal.jsx
│   ├── StateBar.jsx
│   ├── TraumaWarning.jsx
│   ├── TreasureReward.jsx
│   ├── WorldEvent.jsx
│   └── WorldClock.jsx        # NEW: day counter + bond events feed
│
├── lib/
│   ├── i18n.jsx
│   ├── gameConstants.js      # Progressive HEALING_ACTIONS, thresholds, FATIGUE_COSTS
│   ├── encounterLogic.js     # effectiveness, backfire + hint, healing, treasure
│   ├── storyChapters.js      # NEW: chapter text, transitions, creature requests
│   ├── gatheringLogic.js     # NEW: gathering score & outcomes
│   ├── projectLogic.js       # NEW: project steps & rewards
│   ├── worldClock.js         # NEW: days_elapsed, benign drift, bond ticks
│   ├── personalityEngine.js
│   ├── bondCompatibility.js  # matrix + wired getBondSocialBonus + tickBonds
│   ├── endingLogic.js        # NEW: conditional ending fragment assembly
│   ├── narrativeSkills.js
│   ├── useSound.js           # (+ gathering, chapter sounds)
│   ├── useAmbience.js
│   ├── usePlayerWorld.js
│   ├── AuthContext.jsx
│   ├── NavigationTracker.jsx
│   ├── PageNotFound.jsx
│   ├── query-client.js
│   ├── app-params.js
│   └── utils.js
│
├── base44/entities/
│   ├── Creature.jsonc
│   ├── PlayerState.jsonc
│   ├── Item.jsonc
│   ├── JournalEntry.jsonc
│   ├── CreatureBond.jsonc
│   ├── GatheringEvent.jsonc  # NEW
│   └── SocialProject.jsonc   # NEW
│
└── api/base44Client.js
```

---

## 5. Entities (Data Model)

### Creature

| Field | Type | Description |
|---|---|---|
| `name` / `name_fr`, `species` / `species_fr`, `description` / `description_fr` | string | Bilingual identity |
| `image_url` | string | Portrait |
| `location` | enum | `forest \| meadow \| cave \| riverside \| mountain \| village` |
| `personality` | enum | `hider \| dreamer \| fighter \| creator` (null for some bosses) |
| `physical_state`, `psychological_state`, `social_state` | 0–100 | Wellbeing |
| `trust_level` | 0–100 | Trust in the player |
| `physical_trouble` (+`_fr`), `psychological_trouble` (+`_fr`), `social_trouble` (+`_fr`) | string | Wound descriptions (also used for item keyword matching) |
| `trouble_severity` | enum | `benign \| reparable \| irreversible` |
| `is_boss` | boolean | Boss thresholds (90/80), resistance, crafted-medicine only |
| `is_helper` + `heals_trauma` | boolean/string | Helper NPC curing a player trauma |
| `requires_restraint` | boolean | Over-intervention backfires; only watch/hint/read/distance |
| `requires_collaboration` | boolean | Unlocks *Work Alongside* |
| `teaches_storytelling` | boolean | Healing unlocks `tell_story` |
| `resistance` | 0–100 | Boss resistance modifier |
| `triggers` | string[] | Backfire trigger IDs |
| `location_affinity` | enum | **NEW** — favourite destination for excursions |
| `story_stage` | 0–3 | **NEW** — current narrative chapter (3 = completed) |
| `pending_request` | object | **NEW** — `{ type, payload, text, text_fr }` creature request |
| `chapter_texts` | object | **NEW** — per-chapter behaviour text (`{ "1": {...}, "2": {...}, "3": {...} }`, EN/FR) |
| `times_visited` | number | Interactions |
| `is_healed` | boolean | Healed (or equilibrium for irreversible) |
| `is_template` | boolean | Master record, cloned per player |

### PlayerState

Single record per player. Existing fields (`physical_state`, `psychological_state`, `social_state`, `current_location`, `creatures_healed`, `wisdom_gained`, troubles, `blocked_actions`, `weakened_actions`, `treasures`, `unlocked_actions`, `unlocked_skills`, `narrative_skills`, `narrative_skill_last_used`, `traumas`, `trauma_healing`, `actions_taken`, `read_the_room_stage`) plus:

| Field | Type | Description |
|---|---|---|
| `days_elapsed` | number | **NEW** — world clock, +1 per session day |
| `action_unlocks` | string[] | **NEW** — progressively unlocked action IDs |
| `ending_flags` | object | **NEW** — counters feeding the ending: `equilibriums`, `restraint_success`, `gatherings_held`, `projects_done`, `tensions_healed`, `self_care_regularity`, `boss_patience` |
| `last_self_care_day` | number | **NEW** — for `self_care_regularity` flag |
| `inventory` | string[] | Legacy |

### Item

Unchanged schema (`type: medicine|gift|tool|food`, `effects`, `best_for`/`best_for_fr`, `harmful_for`, `is_collected`, `quantity`, `perishable`, `shelf_life`, `collected_at`, `is_instrument`). Additions:

| Field | Type | Description |
|---|---|---|
| `festive` | boolean | **NEW** — contributes +10 to gathering score |
| `quest_hint` | string | **NEW** — optional chapter-request or excursion it seeds |

### JournalEntry

Existing fields (`creature_id`, `creature_name`, `action_taken`, `outcome`, `wisdom`, `location`) plus:

| Field | Type | Description |
|---|---|---|
| `entry_type` | enum | **NEW** — `action \| chapter \| bond_event \| gathering \| project` |
| `chapter` | number | Chapter number for `chapter` entries |

### CreatureBond

Unchanged (`creature_a_id/b_id`, names, `bond_type: friendship|mentorship|kinship|tension|rivalry`, `bond_strength`, `same_location`, `introduction_count`, `last_outcome`) plus:

| Field | Type | Description |
|---|---|---|
| `origin` | enum | **NEW** — `introduction \| gathering \| excursion \| project` |

### GatheringEvent (NEW)

| Field | Type | Description |
|---|---|---|
| `location` | enum | Where the gathering took place |
| `guest_ids` | string[] | Invited creatures |
| `guest_names` | string[] | Denormalised |
| `festive_item` | string | Item name if brought |
| `music_used` | boolean | Skill contributed |
| `score` | number | Resolved score |
| `outcome` | enum | `success \| gentle \| incident` |
| `day` | number | `days_elapsed` at resolution |

### SocialProject (NEW)

| Field | Type | Description |
|---|---|---|
| `project_id` | string | e.g. `replant_grove`, `village_feast` |
| `title` / `title_fr` | string | Display name |
| `steps_total` | number | Always 3 at launch |
| `steps_done` | number | Progress |
| `participants` | string[] | Creature ids |
| `status` | enum | `active \| completed` |
| `reward_given` | boolean | Treasure granted flag |

---

## 6. Pages

### `Home.jsx`
World map, creature cards (chapter badges), item search, dashboard tiles, progression panel, world clock feed (day counter + bond events), inventory, restart, sound toggle, "Organiser…" entry point to the Gathering page. Ending check: all non-helper creatures settled AND all player stats ≥ 60 → `EndingFlame` (conditional narrative screen). Ambience: event track when no location selected, location track otherwise.

### `Encounter.jsx`
Single-creature screen. Renders current chapter banner + pending request; progressive action palette (filtered by `action_unlocks`, trust, trauma, restraint, player state); orchestration of `performAction`, `useItemOnCreature`, `offerMedicine` (with equilibrium caps), `performNarrativeSkill`, introductions, and invitations to gatherings/excursions. Handles restraint, helper trauma progression, boss resistance, irreversible caps, forced leave, and chapter transitions (stage 1→2 at trust ≥ 50 or mid-healing: behaviour text swap + request creation).

### `Gathering.jsx` (NEW)
Three modes via `?type=`:
- `gathering`: compose 2–4 invited creatures + location + optional festive item → `resolveGathering` → outcome, bond updates, journal entry, treasure/fragment roll.
- `excursion`: pick one creature + destination → `resolveExcursion` → cross-effects, possible kinship bond.
- `project`: `ProjectBoard` — 3 steps mapped onto existing verbs (search / work alongside / craft / gather), participants tracked, reward on completion.

Access gating: gatherings after 3 creatures met; excursions after first healing; projects after 2 healings; all blocked when player `social_state < 30`.

### `Journal.jsx`
Read-only log grouped by `entry_type`: actions, chapter scenes, bond events, gatherings, projects; healed companion gallery; aggregate stats.

### `SocialMap.jsx`
Creatures by location, colour-coded bonds with origin, active projects, gathering memories, legend.

---

## 7. Components

Key additions and changes only (unchanged components keep their v2.1 behaviour):

| Component | Purpose |
|---|---|
| `ChapterBanner` (NEW) | Shows current chapter text, pending request (with accept action), and chapter progress dots. |
| `EndingFlame` (NEW) | Conditional narrative ending: assembles bilingual fragments from `ending_flags`; floating petals; replaces the checklist-style VictoryScreen copy. |
| `GatheringComposer` (NEW) | Guest picker (compatibility preview, restraint/boss/trauma filtering), location picker, festive item slot, live score preview. |
| `ProjectBoard` (NEW) | 3-step tracker with per-step verb button and participants. |
| `ExcursionPicker` (NEW) | Destination picker filtered by `location_affinity` and pending requests. |
| `WorldClock` (NEW) | Day counter + recent bond events feed ("Ondine and Echo sang together…"). |
| `ActionOutcome` | Now always carries a compassionate hint on backfire: cause + named trigger + suggestion. Revealed triggers also show warning icons on action buttons. |
| `HealingAction` | Shows lock state ("unlock by…") for not-yet-unlocked actions. |
| `IntroGuide` | 5 steps: player fears → observe first → every being differs → equilibrium not cure → social weaving. |
| `TreasureReward` | Adds `seed_of_renewal` (project reward) and wired effects for previously dormant treasures. |
| `RestraintProgress` | Unchanged (5 stages). |
| `ReadTheRoomModal` | Unchanged (3 stages, per-personality). |

---

## 8. Game Logic Modules

### `lib/gameConstants.js`
`HEALING_ACTIONS` (with `unlock_condition` metadata), `DEEP_CONNECTION_ACTION`, `CRAFTED_ITEMS`, `HEAL_THRESHOLDS` (`{regular: 85/70, boss: 90/80}`), `FATIGUE_COSTS` (new: phys −3, psy −2/−6, soc −4), `SOCIAL_EXHAUSTION_THRESHOLD = 30`, `BENIGN_NEGLECT_DAYS = 5`.

### `lib/encounterLogic.js`
Pure functions: `calculateEffectiveness` (adds social-exhaustion factor 0.5), `detectBackfire` (returns `{severity, triggerId, hintKey}` — every backfire is explainable), `applyActionEffects`, `applyBackfirePenalties`, `applyEquilibriumCaps` (now also applied by `offerMedicine`), `checkHealed`, `resolveEarnedTreasure`, `calculateFatigue`, `calculateItemMatchBonus`.

### `lib/storyChapters.js` (NEW)
- `CHAPTER_DATA` per creature: behaviour text per stage, request templates.
- `shouldAdvanceChapter(creature)` — trust ≥ 50 or healing mid-point.
- `makeRequest(creature)` — builds a `pending_request` (bring item / visit place / meet creature).
- `resolveRequest(creature, playerState)` — validates and grants +15 trust + fragment.

### `lib/gatheringLogic.js` (NEW)
- `resolveGathering({guests, location, festiveItem, musicSkill, event, bonds})` → `{score, outcome, deltas, newBonds}`.
- Score: `50 + avgPairCompatibility − 25×triggeredGuests + 10×eventBonus + 10×festiveItem + 5×(musicSkill≥25)`.
- Thresholds: ≥ 65 success, 40–64 gentle, < 40 incident. Restraint creatures refuse; bosses need trust ≥ 60; trauma-blocked species cannot be invited.

### `lib/projectLogic.js` (NEW)
`PROJECTS` definitions (3 steps each), `canCompleteStep(project, step, ctx)`, `completeStep`, `resolveProjectReward` (grants `seed_of_renewal` + memories). Steps map to existing verbs.

### `lib/worldClock.js` (NEW)
- `tickDay(playerState, creatures, bonds)` on session start: `days_elapsed + 1`, benign creatures +6/day (drift to `reparable` after 5 neglected days), bond ticks (+2/−2 by location presence), generates `bond_event` journal entries.
- No countdowns shown, no irreversible losses.

### `lib/bondCompatibility.js`
Existing matrix & `computeIntroduction`; `getBondSocialBonus` now **wired** into encounter effects (+1 social per positive bond with strength ≥ 40, max +5); `tickBonds(bonds, creatures)` for passive evolution and tension healing (excursion with a tensioned pair, storytelling between them).

### `lib/endingLogic.js` (NEW)
`computeEndingFragments(playerState, creatures, bonds)` returns ordered bilingual fragments keyed on `ending_flags` (equilibriums, restraint success, social weaving, tension healing, self-care regularity, boss patience). Pure assembly, no text generation.

### `lib/personalityEngine.js` / `narrativeSkills.js` / `useSound.js` / `useAmbience.js` / `usePlayerWorld.js`
Unchanged from v2.1, plus: skills gain social uses (gathering music +10 score; storytelling between tensioned pair); new sounds `gathering` (festive chime) and `chapter` (soft bell).

---

## 9. Internationalisation (i18n)

Same system: `t.*` from `lib/i18n.jsx`, `field_fr` entity variants. New key namespaces: `t.chapters.*`, `t.requests.*`, `t.gathering.*`, `t.projects.*`, `t.ending.*`, `t.hints.*` (backfire hints), `t.unlockConditions.*`. Every new string must exist in both `en` and `fr`.

---

## 10. Game Mechanics Reference

### Severity & thresholds
- benign: +6/day; after 5 neglected days → becomes reparable; healed at phys ≥ 85 & psy ≥ 80.
- reparable: avg ≥ 85 & trust ≥ 70. Boss: avg ≥ 90 & trust ≥ 80.
- irreversible: caps phys ≤ 80, psy ≤ 70, soc ≤ 75, trust ≤ 65; equilibrium at avg ≥ 62 & trust ≥ 50 (caps now also enforced on `offerMedicine`).

### Effectiveness
```
effectiveness =
  random(0.7–1.0)
  × (1 + trust/100 × 0.3)
  × playerEffectiveness      // 0.3 below required threshold / 0.7 below 60 / 0.5 if social < 30 / else 1.0
  × bossResistanceModifier   // 1 − resistance/200
  × treasureBonus            // mind_crystal +0.25 psychological; heartstone +0.25 offer_medicine
  × personalityMultiplier
  × eventBonus
```

### Backfire & compassionate hints
Sources: trigger match (severe), trust < 30 at 30% (mild, moderate vs boss), boss resistance roll (moderate). Every backfire returns a hint: narrative cause + trigger name + suggestion. Revealed triggers display warning icons on actions. Severe backfires on `gift_aggression`/`presence_rage`/`intrusion` can force leave.

### Progressive action unlocking
Start: `listen`, `keep_distance`, `read_the_room`, `use_item`. Then: comfort & companionship (3 resonant successes), affirm & gift (first healing; gift requires a `gift` item), meditate (trust ≥ 50 reached once), offer_medicine (owning a medicine), deep_connection (Crown of Empathy).

### Chapters
Stage 1 → 2 at trust ≥ 50 or healing midpoint: behaviour text swap, `pending_request` created. Resolving a request: +15 trust, unique fragment. Stage 2 → 3: dedicated healing/equilibrium scene text.

### Social layer
- Gathering score & thresholds: see `gatheringLogic` above; restraint creatures decline, bosses need trust ≥ 60, trauma-blocked species uninvitable, social < 30 blocks all social formats.
- Excursion: `location_affinity + trust + eventBonus`; Grand Silence ×1.2; shared-wound pairs gain cross-stats and may form `kinship`.
- Projects: 3 steps reusing existing verbs; reward treasure + memories.

### Bonds
- Wired passive bonus: +1 social per positive bond with strength ≥ 40 (max +5).
- Passive ticks: +2/−2 per location visit; tension repairable via shared excursion or storytelling.
- Origins: introduction, gathering, excursion, project.

### Player fatigue & self-care
- Fatigue: phys −3, psy −2 (−6 weakened), soc −4; ×0.5 with Amulet. Social < 30: all actions ×0.5, social layer blocked.
- Self-care caps (solo psychology 50–60) unchanged; companion actions unlocked after first healing.

### Treasures (all wired)
amulet (fatigue ×0.5), mind_crystal (+25% psy), heartstone (+25% offer_medicine), crown_of_empathy (deep_connection), eye_of_insight (auto-reveal triggers), tear_of_compassion (+15 boss trust), phoenix_feather (absorb one backfire/encounter), moonlit_confidence (+10% special actions), seed_of_renewal (double trauma progress next helper visit; project reward).

### World events
Same seven events; dusk & bloom add gathering bonuses (+10), deep silence adds excursion bonus (×1.2), bloom adds project bonus (×1.1). `EVENT_BONUS(effect, category)` now also consulted by the social layer.

---

## 11. Audio & Ambience System

Unchanged from v2.1 (location ambience priority on Encounter, event ambience on Home, unmount cleanup, mute support, "Now playing" bar). Additions: `gathering` and `chapter` one-shot sounds in `useSound`; ending music remains a celebratory track in `EndingFlame`.

---

## 12. Ending System

Evaluated on Home. Opening condition: all non-helper creatures `is_healed` (healed or equilibrium) AND player stats ≥ 60. `EndingFlame` then renders a generated-in-structure narrative: fragments selected by `endingLogic` from `ending_flags` (equilibriums, restraint success, gatherings/projects/bonds, tension healing, self-care regularity, boss patience). Closing line: *"Healing is not a destination — it is a way of walking."* Play continues after the ending; the ending text is revisitable in the Journal.

`restartGame()` deep reset now also clears: `days_elapsed`, `action_unlocks`, `ending_flags`, `GatheringEvent` records, `SocialProject` records, and resets `story_stage` / `pending_request` / `chapter_texts` on creatures (text reset, not deletion).

---

## 13. Adding New Content

### New creature
1. Create record (Base44 dashboard or `create_entity_records`), all FR/EN fields.
2. Fill `chapter_texts` (3 chapters × 2 languages) and one `pending_request` template.
3. Set flags: `is_boss`, `is_helper`+`heals_trauma`, `requires_restraint`, `requires_collaboration`, `teaches_storytelling`, `triggers`, `location_affinity`.
4. Add to `INITIAL_CREATURES` in `Home.jsx`.
5. Design rule: a new creature must add a **distinct mechanical or narrative role** — no generic reparables.

### New action
1. Add to `HEALING_ACTIONS` with an `unlock_condition`.
2. Add `t.actions.<id>` (EN/FR) and any `t.unlockConditions.<id>`.
3. It appears once unlocked; locked state is visible with a hint.

### New chapter / request
1. Extend `CHAPTER_DATA` in `storyChapters.js` (texts EN/FR).
2. Requests use typed payloads: `{type: 'bring_item', item}`, `{type: 'visit', location}`, `{type: 'meet', creatureId}`.

### New gathering-compatible content
1. Festive items: set `festive: true` on the Item.
2. New destination traits: extend `location_affinity` usage in `gatheringLogic` / `ExcursionPicker`.

### New project
1. Add a `PROJECTS` entry in `projectLogic.js` (3 steps, allowed participants, reward).
2. Add `t.projects.<id>.*` strings.
3. Register a step verb (search / work_alongside / craft / gather) supported by `ProjectBoard`.

### New item / treasure / trauma / location / event
Unchanged procedures from v2.1 (see prior sections), plus: treasures now must declare their effect hook in `encounterLogic` or `gatheringLogic` — dormant treasures are not accepted.

---

## 14. Per-Player World & RLS

Unchanged: `is_template` master records cloned per user by `usePlayerWorld`; all queries scoped to `created_by_id = userId, is_template ≠ true`; RLS on every entity. New entities `GatheringEvent` and `SocialProject` follow the same ownership pattern (owner-scoped RLS).

---

## 15. Changes since v2.1

- **Social layer added**: `Gathering.jsx`, `gatheringLogic.js`, `projectLogic.js`, `ExcursionPicker`, `GatheringComposer`, `ProjectBoard`; entities `GatheringEvent`, `SocialProject`.
- **Narrative chapters**: `storyChapters.js`, `ChapterBanner`, `story_stage` / `pending_request` / `chapter_texts` on Creature; chapter journal entries.
- **World clock & gentle tempo**: `worldClock.js`, `WorldClock`, `days_elapsed`, benign neglect drift, passive bond ticks with journal feed.
- **Progressive actions**: `action_unlocks`, locked-state UI, gift action now requires an item, `offer_medicine` action added with equilibrium caps, heartstone wired to it.
- **Compassionate failure**: backfire hints, pre-revealed trigger warnings on actions.
- **Living bonds**: `getBondSocialBonus` wired, `tickBonds`, tension repair, bond `origin` tracking.
- **Treasures fully wired**: eye_of_insight, tear_of_compassion, phoenix_feather, moonlit_confidence effects implemented; `seed_of_renewal` added.
- **Conditional ending**: `endingLogic.js`, `EndingFlame`, `ending_flags`; victory checklist replaced by narrative assembly.
- **Fatigue retuned**: higher costs, social exhaustion factor (0.5) and social-layer lockout.
- **Roster reduced 21 → 16**: dropped Weeping Stone, Hollow King, Bramble, Echo; their traits merged into remaining sheets.
- **Onboarding**: 5-step IntroGuide; Biscuit highlighted as first encounter.

---

*Documentation v3.0 — target state after the v2 design iteration. Update together with GAME_GUIDE.md and CREATURES.md.*