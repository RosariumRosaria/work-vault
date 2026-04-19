# Roguelite TODO

## 🔴 Tech Debt

- [ ] **Refactor `player` out of global scope** — bleeds into ai_handler, ui_handler, input_handler
- [ ] Move visibility update out of input_handler (it shouldn't live there)
- [ ] Decouple status panel from direct player stats access
- [ ] Fix `city_generator` using camelCase `addFromTemplate` instead of `add_from_template` (will crash if that path is active)
- [ ] Finish changeover to snake_case — audit all files for mixed naming
- [ ] Remove or make Voronoi visualizer toggleable (currently always rendering as overlay)
- [ ] Reread all TODO notes in source
- [ ] Check for missing `local` declarations
- [ ] Clean up functions to use `local`
- [ ] Lint pass
    - [ ] Function names
    - [ ] Class names
    - [ ] Variable names
- [ ] Rewrite FoV code or figure out licensing
- [ ] Rewrite pathfinding code or figure out licensing
- [ ] Move keybinds to config
    - [ ] Print all keybinds to terminal

---

## 🗺️ Map Generation

- [ ] Switch Voronoi to use radius instead of recursive expand
- [ ] Layout pass
- [ ] Landmarks
- [ ] Fill plots
- [ ] Scatter
    - [ ] Enemies
    - [ ] Props
    - [ ] Loot
- [ ] Add Trees
- [ ] Make buildings have more than one room
- [ ] Furniture and macguffins
- [ ] Building types
- [ ] Add Roads
- [ ] Add other terrain
    - [ ] Forests
    - [ ] Mines
    - [ ] Other base types

---

## ⚔️ Systems

### Actions

- [ ] Pickup action
- [ ] Shoot action
- [ ] Something with keypress vs keydown distinction
- [ ] Multi-actions
    - [ ] Building
    - [ ] Vaulting

### Combat & Enemies

- [ ] Make enemies use a speed system
- [ ] Enemies can hit doors / barricades
    - [ ] Implement hardness vs strength system
- [ ] Enemy AI: Sound detection

### Items & Loot

- [ ] Pickups
- [ ] Chests
- [ ] Usables
- [ ] Equipment
- [ ] Loot table
    - [ ] Armor
    - [ ] Weapons
    - [ ] Utils
    - [ ] Loot distribution

### Stats

- [ ] Strength
- [ ] Damage
- [ ] XP system

### Progression

- [ ] Skills
    - [ ] Traps
    - [ ] Spells
- [ ] NPCs
- [ ] Building system
- [ ] Make templates generic and add a mod system

---

## 🎨 Visuals

### UI

- [ ] Make stats have bars (dynamic UI overhaul)
- [ ] Popups / floating labels
- [ ] Action popups

### Effects

- [ ] Draw visuals in a spiral away from player
- [ ] Trail colors
- [ ] Sound wave visuals
- [ ] Visual bundles
- [ ] Lifespan in seconds or turns (configurable)
- [ ] Tile effects
    - [ ] Wiggle effect
    - [ ] Place many at once
    - [ ] Specify locations, scales, color variation
    - [ ] Rotation (also for entities)
- [ ] Tiles beneath the norm (sub-floor layer)

### Polish

- [ ] Make windows not ugly
- [ ] Entity last-known-position ghost
- [ ] Music