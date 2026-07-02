# Limbus E.G.O Gifts — Paper Plugin

*[繁體中文版本](README.md)*

A Paper plugin that brings *Limbus Company*'s **E.G.O Gifts** into Minecraft as equippable accessories.

- **Version**: 2.5.0
- **Minecraft**: 1.21.4
- **Platform**: Paper
- **Gift count**: 80 accessories (+ 4 Vestige upgrade materials)
- **Resource Pack**: v2.6, distributed by an external ResourcePackManager (since v2.2.0 this plugin no longer force-pushes / kicks refusers)

## v2.5.0 highlights

- **Bug fixes**
  - Right-click gift effects no longer fire twice (main/off-hand interact events are now deduplicated)
  - Flower in the Mirror no longer throws when an armor stand is nearby on a death-save proc
  - Floating labels above gacha / thread / shop chests now respawn automatically after chunk reloads (previously required a server restart)
- **Configurable gacha**: extraction cost and Tier IV rate moved into `config.yml` (`gacha.lunacy-cost`, `gacha.tier4-chance`), read at startup.
- **Performance**: equipped-accessory list is cached (damage events and passive ticks no longer re-read PDC), upgrade-level keys are cached, GUI events dispatch via InventoryHolder, per-gift cooldown maps are cleaned on player quit.

## v2.3.0 highlights

- **Shop chest**: `/shopchest set <cost> [thread|lunacy] <display name...>` binds the chest you are looking at as a shop. Right-click as a player pays a fixed currency amount to receive **copies of all items in the chest** (contents are not consumed). Admins can still shift-right-click to open the chest and edit its contents. The shop name and price float above the chest.
- **Full reload**: `/egogift reload` now goes through PluginManager `disable + enable`, giving a true clean reload.

---

## Accessory system

Every player has **5 accessory slots** and can equip 5 gifts at once — all effects stack.

Effects fire on six kinds of triggers:
- **Passive (every 20 ticks)** — continuous effects like regen or speed.
- **On attack** — when you hit an enemy.
- **On melee hit taken** — when a melee attack lands on you.
- **On any damage taken** — any damage source (fall, fire, …).
- **On kill** — when you kill a mob.
- **On death** — when you die.
- **On interact** — right-click actions (some active gifts).

---

## Upgrade system

Feed matching-tier **Vestiges** to level up a gift (max 3 upgrades):

| Level | Multiplier | Material |
|---|---|---|
| Lv.0 | ×1.0 | — |
| Lv.1 | ×1.25 | matching Vestige |
| Lv.2 | ×1.50 | matching Vestige |
| Lv.3 | ×2.0 | matching Vestige |

**How to upgrade**: hold a Vestige, open your accessory GUI (`/accessories`), click a same-tier gift slot.

| Vestige | Tier |
|---|---|
| `dark_vestige` (Dark Vestige) | I |
| `faint_vestige` (Faint Vestige) | II |
| `twinkling_vestige` (Twinkling Vestige) | III |
| `brilliant_vestige` (Brilliant Vestige) | IV |

> Vestiges are upgrade materials only and **cannot be equipped**.

---

## Gacha chest (Extraction) — since v2.0

Place a chest and run `/gachachest set` while looking at it. `[Gift Extraction]` floats above it.

- **Cost**: 32 Lunacy by default (`lunacy`) — a custom item using a wither-rose texture, red name & lore, cannot be planted. Configurable via `gacha.lunacy-cost` in `config.yml` (v2.5.0).
- **Rates**: IV at 10% by default (`gacha.tier4-chance`), the remainder split evenly across I / II / III (30% each).
- **Duplicate protection**: if the rolled gift already exists in inventory or accessory slots, you receive the matching-tier Vestige instead.
- **VFX**: white particles by default; **yellow** on a Tier IV pull.

---

## Thread chest (Custom gacha) — since v2.1

A fully **admin-configurable gacha chest** using the **Thread** currency. Unlike the extraction chest, the loot pool is whatever the admin puts in.

- **Thread** (`thread`) — `#FFE5A0` golden name & lore: *"An item that weaves all possibilities together like silk threads."*
- **Setup**: put prize items into a chest, look at it, run `/threadchest set <thread cost> <name...>`. The custom name floats above.
- **Pool** = chest contents (**unlimited pool**: rolls copies, chest is not drained); the roll is **weighted by stack size** (put more of an item to make it more likely).
- **Access control**: players right-click = pay Thread to roll (**cannot open**); **admin shift-right-click** = open normally to edit the pool.
- **VFX**: white burst (`END_ROD` + glow + flash + sound).
- **Storage**: registration lives in `thread_chests.yml`.

---

## Shop chest (Fixed-price bundle) — new in v2.3.0

A chest bound as a shop: players pay a fixed cost and receive copies of **all items inside**.

- **Setup**: place a chest with the items you want to sell, look at it, run `/shopchest set <cost> [thread|lunacy] <display name...>`. Both `thread` and `lunacy` are accepted as the currency.
- **Behavior**:
  - Player right-click → deducts the currency, gives one full copy of every item in the chest. Chest contents are not consumed.
  - Admin shift-right-click → opens the chest normally so you can edit the bundle.
  - Shop name and price float above the chest.
- **Removal**: `/shopchest remove` while looking at the shop.

---

## Commands

| Command | Description | Permission |
|---|---|---|
| `/accessories` | Open the accessory GUI | everyone |
| `/egogift category` | Open the gift catalog (paged by Tier, read-only) | everyone |
| `/egogift reload` | Full plugin reload (disable + enable) | `limbus.admin` / OP |
| `/egogift language [code]` | Show current language / switch language; tab-completes available codes | `limbus.admin` / OP |
| `/getgift <id>` | Give yourself a specific gift | `limbus.admin` / OP |
| `/getgift menu` | Get the accessory-opening item (Nether Star, keep-on-death) | `limbus.admin` / OP |
| `/getgift admin` | Open admin GUI (all gifts, paged) | `limbus.admin` / OP |
| `/getgift lunacy [amount]` | Give Lunacy (max 64) | `limbus.admin` / OP |
| `/getgift thread [amount]` | Give Thread (max 64) | `limbus.admin` / OP |
| `/gachachest set` / `remove` | Bind / unbind the extraction chest | `limbus.admin` / OP |
| `/threadchest set <cost> [thread\|lunacy] <name...>` / `remove` | Bind / unbind a thread gacha chest | `limbus.admin` / OP |
| `/shopchest set <cost> [thread\|lunacy] <name...>` / `remove` | Bind / unbind a shop chest (v2.3.0) | `limbus.admin` / OP |

---

## Localization (v2.4.0)

All UI text (GUI titles, chat messages, command replies, and gift name/description/effect) is extracted into separate language files.

- **Config**: `plugins/LimbusEGOGift/config.yml`
  ```yaml
  language: zh_TW
  ```
- **Built-in languages**: `zh_TW` (Traditional Chinese, gift strings served by in-code defaults) and `en_US` (English, with all 84 gifts translated). Both auto-extract to `plugins/LimbusEGOGift/lang/` on first boot.
- **Custom languages**: drop `<code>.yml` into `plugins/LimbusEGOGift/lang/`; `/egogift language <code>` picks it up immediately.
- **Placeholders**: `{0}`, `{1}`, … are substituted at runtime with gacha names, cost, currency, etc.; color codes accept both `&` and `&#RRGGBB`.
- **Switching**
  - `/egogift language <code>` — switch and persist to config
  - Run it with the current code to hot-reload the language files only
- **Fallback**: missing keys fall back to `zh_TW`, then to the gift constructor's built-in Chinese default, and finally to the raw key. `zh_TW.yml` only needs UI/messages — it does NOT need to list all 84 gifts.

---

## Gift roster (summary)

Full effect tables live in the [Traditional Chinese README](README.md#飾品一覽). By tier:

- **Tier I (9)** — Ashes to Ashes, Blue Zippo Lighter, Bloody Gadget, Emerald Elytra, Lithograph, Nixie Divergence, Plume of Proof, Prejudice, Rags.
- **Tier II (21)** — Bloodflame Sword, Carmilla, Child within a Flask, CQC Manual, Crystallized Blood, Dreaming Electric Sheep, E-Type Dimensional Dagger, Ebony Brooch, Frozen Cries, Golden Urn, Green Spirit, Harestride, Homeward, Late Bloomer's Tattoo, Mental Corruption Boosting Gas, Oracle, Pain of Stifled Rage, Sanguine Blossom Bolus, Smoking Gunpowder, Strange Glyph Talisman, Tangled Bones, Tenacity Bolus, Trauma Shield.
- **Tier III (28)** — Ardent Flower, Broken Compass, Chief Butler's Secret Arts, Distant Star, Dry-to-the-Bone Breast, Dust to Dust, Finifugality, Flower in the Mirror, Hardship, Hot 'n' Juicy Drumstick, Illusory Hunt, Keenbranch, La Manchaland All-Day / Standard Pass, Moon in the Water, Nebulizer, Phantom Pain, Rest, Rusty Commemorative Coin, Someone's Device, Sour Liquor Aroma, Special Contract, Spicebush Branch, Strange Glyph Inscriptions, Sunshower, Thunderbranch, Trial Plan Guide.
- **Tier IV (21)** — Artistic Sense, Black Sheet Music, Cask Spirits, Clear Mirror & Calm Water, Cold Illusion, Dueling Manual Book 3, Endless Hunger, Flower Mound, Glimpse of Flames, Handheld Mirror, Jin Gang Bolus, Mask of the Parade, Millarca, Piece of a Torn Summer, Piece of a Crumbled Egg, Piece of Relationship, Royal Jelly Perfume, Ruin, Sownpour, The Book of Vengeance, Tranquil Lotus Bolus.

---

## Resource pack

- **v2.2.0+**: ResourcePackManager-compatible. On enable, the plugin asynchronously downloads `PACK_URL` to `plugins/LimbusEGOGift/resourcepack.zip` (skipped if the hash matches) and hands it off to an external ResourcePackManager. **The plugin no longer force-pushes and no longer kicks refusers.**
- **Source**: [Limbus_E.G.O_Gifts_plugin_ResourcePack](https://github.com/Crossing-Dead-Development/Limbus_E.G.O_Gifts_plugin_ResourcePack)
- **Current version**: **v2.6** (Thread / Lunacy textures redrawn).

### 1.21.4 `item-model` support

Every gift (including Vestiges) uses the **1.21.4 `item-model`** component (`assets/gifts/items/<id>.json`) on a `trial_key` base. External plugins (e.g. BattlePass) can reference gift visuals via `item-model`. Legacy `customModelData` is no longer used.

---

## Installation

1. Drop the `.jar` into `plugins/`.
2. Boot the server. The resource pack is downloaded to `plugins/LimbusEGOGift/resourcepack.zip` for an external ResourcePackManager to serve.
3. `/getgift menu` gives you the accessory-opening item (Nether Star, keep-on-death) — right-click to open the accessory GUI.
4. Admins: `/getgift lunacy <n>` to hand out Lunacy, place a chest, `/gachachest set` to bind it as an extraction chest.
5. Admins: `/getgift thread <n>` to hand out Thread, put prizes in a chest, `/threadchest set <cost> <name>` to bind it as a thread gacha.
6. Admins: put items into a chest, `/shopchest set <cost> [thread|lunacy] <name>` to bind it as a v2.3.0 shop chest.
7. Any player can run `/egogift category` to browse the full catalog.

---

### 📜 License / credits

- See `LICENSE.csv`.
- Characters, gift names, and original designs are © **Project Moon / Limbus Company**. This is a non-commercial fan plugin.
