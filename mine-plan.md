# Mine plan: custom ores, custom drops and the Forge (Gens server)

This is the plan agreed so far, written so a new session can pick it up and build it.
Nothing in it has been built yet. The ore order change (step 0) is already live.

---

## Rules (do not break)

- **Never touch, rename or use PlayerPoints.** It is the gems currency. Boss tokens are a separate currency handled by Kite.
- Never read `plugins/PhoenixCrates/lucksmp-csgo.yml` on the Main server. It holds a store API key.
- Work on the **Gens** server only (Coral server id `89b83729`, through the Licksmp Coral MCP tools).
- Back up every file before changing it (`<file>.bak-<name>`). Reload after each change and check `logs/latest.log` for errors.
- Copy the user's reference screenshots exactly when they give some. Leave out buttons that do nothing (no "Sell" on tools, and so on).

## What exists now

| Thing | Where |
|---|---|
| Mine script | `plugins/Kite/scripts/mining.kite.kts` (about 1,780 lines). Reload: `/mine reload` for config, `kite reload mining` for code |
| Mine settings | `plugins/Kite/mining.yml` (ores, pickaxes, stages, skills, rebirth) |
| Mine player data | `plugins/Kite/mining-data.yml` |
| Ore positions (outlines) | `plugins/Kite/mining-ores.dat`. Binary: 9-byte magic, int count, then per material a UTF name, int n, then n x (int x, short y, int z) |
| Stage quests | `plugins/Quests/storage/quests.yml` (`mining1`..`mining7`). Reload: `questadmin reload` |
| Questline (gens levels) | `plugins/Kite/questline.yml`, mine category. Reload: `questline reload` |
| Mine mobs and PvP zone | `plugins/Kite/scripts/minemobs.kite.kts` and `minemobs.yml`. The PvP zone is region `mm_pvp`: y -12..44, x -150..160, z -115..200 (the diamond layer) |
| Custom items, blocks and resource pack | **Nexo** (`plugins/Nexo/items`, `plugins/Nexo/pack`) |
| Mine world | `eldrath`. Mine spawn at 153.5, 132, -8.5 |

### Step 0 (done): ore order, easiest first

| Tier | Ore (now vanilla) | Pickaxe | Level | Cost | Price |
|---|---|---|---|---|---|
| 1 | Gold | Gold Pickaxe | 1 | 0 | $1 |
| 2 | Copper | Copper Pickaxe | 5 | 150 | $2 |
| 3 | Coal | Coal Pickaxe | 12 | 400 | $3 |
| 4 | Amethyst | Amethyst Pickaxe | 20 | 900 | $2.50 x2 |
| 5 | Redstone | Redstone Pickaxe | 30 | 1,800 | $3 x2 |
| 6 | Emerald | Emerald Pickaxe | 42 | 3,500 | $9 |
| 7 | Diamond | Diamond Pickaxe | 60 | 9,000 | $14 |

Iron and lapis are no longer mine ores and can't be broken. Backups: `mining.yml.bak-order`,
`quests.yml.bak-order`, `questline.yml.bak-order`.

### Ores in the mine (from `mining-ores.dat`)

| Block | Count | Y range (avg) |
|---|---|---|
| GOLD_ORE | 11,210 | 114..182 (146) |
| COPPER_ORE | 14,289 | 114..182 (149) |
| COAL_ORE / DEEPSLATE_COAL_ORE | 9,492 / 3,791 | 70..211 (149) / 70..139 (101) |
| Amethyst buds and clusters | 458 total | 69..147 (about 80) |
| REDSTONE_ORE / DEEPSLATE | 18,181 / 20,204 | 81..146 (about 113) |
| EMERALD_ORE / DEEPSLATE | 24,106 / 25,651 | 44..113 (about 78) |
| DIAMOND_ORE / DEEPSLATE | 13,196 / 14,852 | -5..74 (about 29) |
| IRON_ORE (not mined now) | 6,738 | 149..210 |
| LAPIS / DEEPSLATE (not mined now) | 20,297 / 21,445 | 32..89 |

---

## Phase 1: Custom ores and custom drops

### The ores

Every mine ore becomes a **Nexo custom block** (note block based) with its own texture. Each one drops
its own **Nexo item** instead of the vanilla drop. Half of the diamond ores become a new rare ore,
**Voidstone**, which is the forge catalyst and the reason to fight in the PvP zone.

| Tier | Replaces | Custom ore | Drop item | Look (palette: dark / mid / light / highlight) | Pattern |
|---|---|---|---|---|---|
| 1 | Gold | Sunstone Ore | Sunstone Shard | `#7A3D00 #D9822B #FFC845 #FFF4B0` (glowing orange-gold) | gem veins |
| 2 | Copper | Ember Copper Ore | Ember Nugget | `#5C2311 #B8502A #F08A4B #FFD0A8` | round lumps |
| 3 | Coal | Shadowcoal Ore | Shadow Coal | `#120F1A #2B2540 #4D3F73 #8F7AD1` (black with purple glints) | round lumps |
| 4 | Amethyst | Prism Cluster | Prism Shard | `#3A2E6E #6F6FE0 #FF8AE0 #C8FFF8` (pink and cyan) | crystal spikes |
| 5 | Redstone | Bloodstone Ore | Bloodstone | `#3D0508 #8F1219 #E0303A #FF9A9A` | gem veins |
| 6 | Emerald | Verdant Ore | Verdant Gem | `#0B3D1E #1D8A45 #46E07A #C8FFD8` | gem veins |
| 7 | Diamond (half) | Frost Diamond Ore | Frost Diamond | `#134A63 #2FA3C9 #8EF0FF #FFFFFF` | gem veins |
| 7+ | Diamond (other half) | **Voidstone Ore** | **Void Core** | `#05030A #2A0F4A #7A2AE0 #E0B0FF` | crystal spikes, deepslate only |

Each ore needs a **stone** and a **deepslate** version, because the mine has both (Voidstone is deepslate only).
That makes 15 block textures plus 8 item textures, all 16x16.

### Textures (Aseprite)

- **Use the user's real Aseprite CLI. Don't replace it with a different tool.**
  - Windows path is usually `C:\Program Files\Aseprite\Aseprite.exe`.
  - The Steam install is usually `C:\Program Files (x86)\Steam\steamapps\common\Aseprite\Aseprite.exe`.
  - Run a Lua script in batch mode: `Aseprite.exe -b --script make_ores.lua`.
- The script makes one `.aseprite` file per texture with two layers, `base` (stone or deepslate) and `ore`,
  so the user can edit them later. It also exports a flat PNG for the pack (`--save-as` or `sprite:saveCopyAs`).
- Base stone: vanilla-like grey shades `#5E5E5E #6F6F6F #7F7F7F #8F8F8F`.
- Base deepslate: `#3A3A40 #46464C #52525A #5E5E66`.
- Ore clumps: 4 to 5 clumps of 2 to 6 pixels. Each clump has an outline in the darkest colour, then mid, light,
  and one or two highlight pixels at the top-left. Mirror or rotate the clump layout per ore so they don't all look the same.
- Drop items: a faceted gem (Verdant, Frost, Bloodstone), a diagonal shard (Sunstone, Prism), a lump
  (Ember, Shadow Coal) and a glowing orb (Void Core). Light comes from the top-left, with a 1-pixel dark outline.
- Make a preview sheet (all textures at 16x zoom, plus a 3x3 tiled block) and show it to the user
  **before** anything goes on the server.

### Nexo setup

- One Nexo item per ore, using the `custom_block` mechanic with `type: NOTEBLOCK`.
  Give each a **fixed `custom_variation`** so the note block state never changes. The world replace and the script depend on it.
- One Nexo item per drop, with the texture from the pack.
- Check the exact config keys in the Nexo docs for the installed version before writing them.
- Upload the PNGs to `plugins/Nexo/pack/assets/...`, then `nexo reload all` and make sure the pack still sends.

### Replacing the blocks in the world

- Use WorldEdit in `eldrath` over the whole mine box (x -210..240, y -12..220, z -210..235). Do one ore at a
  time and replace with the exact note block state Nexo uses for that custom block:
  - `//replace gold_ore,deepslate_gold_ore <sunstone state>`, and so on.
  - Diamond: `//replace diamond_ore 50%<voidstone state>,50%<frost state>`. Keeping Voidstone in or near the
    PvP zone (y < 44) is better, so run the Voidstone replace only inside `mm_pvp`.
- **Make a world backup first** (Coral backup). This changes about 160,000 blocks and can't be undone by hand.
- Rebuild `mining-ores.dat` from the new blocks afterwards. Scan the mine and write the same binary format,
  keyed by custom ore id instead of material.

### Changes to `mining.kite.kts`

- Find ores by **Nexo id**, not by Material. Every custom ore is a NOTE_BLOCK, so Material can't tell them apart.
  Use the Nexo API to get the custom block id of a block.
- `mining.yml` ores: replace `blocks: [...]` with `nexo: [sunstone_ore, sunstone_ore_deepslate]` and
  `drop: <nexo item id>`.
- Regrowth: store the full block data or Nexo id and put the same custom block back.
- Pickaxes: the vanilla `can_break` list can only say `note_block`. That would let every tier break every ore,
  so tier checking must happen in the break handler (it already checks at LOWEST priority).
- **Risk to test first:** break speed. Note blocks are soft, so mining speed must come from Nexo's custom block
  hardness and break handling. Test in adventure mode with every pickaxe tier.
- Selling (`/sellores`, Foreman): price by Nexo item id.
- **Stage quests:** Quests counts block types, and every custom ore is NOTE_BLOCK. So the mine script should count
  each player's breaks per ore itself and run `mine stage <player> <n>` when a goal is reached. Either keep the
  Quests entries only for display, or drop them and show progress in the boss bar.
- Ore outlines and hints: read the rebuilt `mining-ores.dat` keyed by ore id.

### Phase 1 test checklist

- Each tier's pickaxe breaks its ore and every easier one, and nothing above it.
- Break speed feels right for every tier.
- The ore turns depleted and grows back as the same custom ore.
- Drops arrive in the inventory with the right name and texture, and sell for the right price.
- Stage progress counts and the stage reward fires.
- Outlines and hints point at real custom ores.
- Voidstone only appears where planned.
- Players without the resource pack: decide what they see (it will look like note blocks).

---

## Phase 2: The Forge (chance-based armor)

**Where:** a Blacksmith NPC in the mine, opening a chest menu in the same style as the farm and mine menus.

### Forging

1. Pick a piece (helmet, chestplate, leggings or boots) and a material tier (Sunstone up to Frost Diamond, plus Voidstone).
2. Pay: that tier's drops plus money or Mining Tokens. The menu shows the cost.
3. Roll the **rarity**. The menu shows the odds before you click:

| Rarity | Base chance | Stat lines | Notes |
|---|---|---|---|
| Common | 50% | 1 | |
| Uncommon | 28% | 2 | |
| Rare | 15% | 2 | higher roll range |
| Epic | 6% | 3 | |
| Legendary | 1% | 3 | plus one guaranteed custom enchant |

4. Roll each stat line from the pool, inside the tier's range. Higher tier and higher rarity give a higher range.
   Example: Frost Diamond Legendary chestplate, Farming Fortune +6..10%.

### Stat pool

| Stat | What it does | Hooks into |
|---|---|---|
| Farming Fortune % | more crops per break (the "10% more fortune on hoeing") | `farming.kite.kts`, added to the hoe fortune |
| Ore Fortune % | chance of extra ore drops | `mining.kite.kts` drop code |
| Mining Speed | breaks faster | vanilla attribute on the item (block break speed / mining efficiency) |
| Move Speed | walks faster | vanilla attribute `movement_speed` |
| Token Finder % | more Farm and Mining Tokens | both scripts' token code |
| Sell Bonus % | crops and ores sell for more | both scripts' sell code |
| Farming / Mining XP % | more skill XP | the `skills addxp` amounts |

### Catalysts, reforging and upgrades

- **Catalysts:** add Void Cores to a forge for **+3% Epic/Legendary chance each** (with a cap, for example 5 cores).
- **Reforge Stone** (a rare drop from mining or mobs): rerolls the stat values and keeps the rarity.
- **Upgrade +1..+10:** success chance drops per level, for example 95% down to 30%. **A failure loses the materials,
  never the item.** No breaking or downgrading.
- **Custom enchants** (rare roll, or later from an enchant book):
  - Prospector: 2% chance of 3x ore drop.
  - Harvester: 1% chance to break a 3x3 of crops.
  - Swift: speed for 5 seconds after an ore.
  - Lifesteal: PvP zone only.
- **Set bonus:** for example, a full Voidstone set gives +15% to all fortune.

### How it's stored

- Rarity, tier, stats, upgrade level and enchants go in the item's PersistentDataContainer.
  The lore is rebuilt from that data, never parsed.
- The farm and mine scripts add up the worn armor's stats (cache per player and refresh on armor change).
  Wearing the armor is what counts, not holding it.
- Looks: Nexo custom armor (1.21+ equippable asset) so each tier looks different when worn,
  with item icons drawn in Aseprite like the ores.
- Open decision: does forged armor give real protection (affects PvP), or only the bonus stats?

### Note

Don't sell Reforge Stones, catalysts or rerolls for real money. The Minecraft EULA doesn't allow paid
gameplay advantages. Keep them earnable in-game.

---

## Open questions for the user

1. Is Voidstone right as "half the diamonds", placed in the PvP zone?
2. Do the names in the table work, or should any change?
3. Should forged armor give protection points (PvP), or only the bonus stats?
4. Are the stats and the no-break upgrade system right?
5. Which reference screenshots should the Forge menu copy?

## Build order

1. Aseprite textures, then the preview sheet for the user to approve.
2. Nexo items and blocks, and the pack, tested on one small area first.
3. World backup, then the WorldEdit replace.
4. `mining.kite.kts` changes and stage tracking.
5. The basic Forge (rarity and stats).
6. Catalysts, reforge, upgrades, enchants and set bonuses.
