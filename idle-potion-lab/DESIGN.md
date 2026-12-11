# Idle Potion Lab — Design (Stage 1-2)

Concept B, after A One-Minute Boss Parry QA complete. Parallel task-division workflow: Muse = planning / design / QA / copy, Pickle = implementation lead.

## Concept

Idle / clicker potion-making lab. You are a novice alchemist. Brew potions, sell them, buy better cauldrons and ingredients, unlock rarer recipes. Short sessions, long idle growth.

Tagline: "Brew. Sell. Grow. Even while you sleep."

## Core loop

1. Click / tap the cauldron to brew (1 click = 1 brew progress).
2. A potion completes -> gold.
3. Spend gold on upgrades: faster brewing, auto-brewer, better ingredients.
4. Unlock new potion recipes at gold milestones.
5. Offline progress: coming back gives gold for time away (capped, e.g. 2 hours, so it never feels broken).

## First prototype scope (keep it completable)

- One screen, one cauldron, one potion at a time.
- 3 recipes only: Healing Potion, Mana Potion, Fire Potion.
- 4 upgrades only: Faster Stir, Auto-Brewer, Golden Spoon, Bigger Cauldron.
- Gold, potions brewed, gold per second displayed.
- Save in localStorage. No login, no server.
- Mobile-first, tap + click. No ads in the brewing screen.

## Recipes (first prototype)

- Healing Potion: 5s brew, 10 gold. Unlock: start.
- Mana Potion: 12s brew, 35 gold. Unlock: 100 gold earned total.
- Fire Potion: 30s brew, 120 gold. Unlock: 500 gold earned total.

## Upgrades (first prototype)

- Faster Stir: brew time -20% per level, cost 50 / 150 / 400 gold.
- Auto-Brewer: +1 potion per 10s per level, cost 100 / 300 / 800 gold.
- Golden Spoon: +50% gold per potion per level, cost 80 / 250 / 600 gold.
- Bigger Cauldron: +1 potion batch per level (brew 2 at once), cost 200 / 600 gold.

Costs scale x2.5 per level after the listed levels, cap level 5 for prototype.

## Pacing

- 0-2 min: click to brew, first upgrade affordable.
- 2-10 min: auto-brewer unlocks, player watches numbers grow.
- 10-30 min: second recipe, upgrades compound.
- 30+ min: third recipe, offline return bonus feels rewarding.

## UI flow

Title -> Lab (cauldron center, gold top, recipe tabs, upgrade shop bottom) -> Recipe unlock toast -> Offline return modal on load.

## Art / sound

- Cozy alchemy lab, warm dark background, glowing potion colors (green / blue / orange).
- Web Audio synth: bubble pop on brew, coin chime on sell, unlock chime.
- No external assets in prototype.

## Monetization (draft, stage 4 later)

- No ads while brewing. Banner / Ko-fi only on a separate shop / result screen.
- itch.io free web game, same AdSense + Ko-fi model as A.

## QA checklist for prototype

- Click brews, gold increases, save persists after refresh.
- Auto-brewer adds gold without clicks.
- Offline return modal shows correct capped amount.
- Upgrades actually change brew time / gold per second.
- Numbers readable on mobile 540x1170, no layout overflow.
