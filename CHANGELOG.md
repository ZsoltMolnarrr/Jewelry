# 2.5.2

- Fixed socket icons being replaced by resource packs that add glyphs to the default font (e.g. Pixel Twemoji)
- Socket icons now use their own font, `jewelry:socket`; custom socket type icons should be mapped there (the default font still works as a fallback)

# 2.5.1

- Updated for Minecraft 26.3

**Gems and sockets**

- Jeweler's Kit now cuts raw gems into cut gems
- 25 gem cuts, each granting an attribute bonus (4-5 per gem)
- Equipment can have sockets, shown on its tooltip
- Cut gems are inserted into sockets at an anvil
- Socketed gems grant their bonus while the item is equipped
- Inserting into a full item replaces all of its gems
- New item: Socket Mount, adds a socket to armor at an anvil
- Grindstone removes mounted sockets from unenchanted items (gems in them are lost)
- New creative tab: Gems
- REI support for gem cutting
- Jeweler villagers now sell raw gems instead of finished gem jewelry
- Feature flags in `config/jewelry/features.json`: `gem_cuts`, `sockets`

**For developers and data packs**

- Gem cuts are data: `data/<namespace>/gem_cut/<name>.json`
- Socket types are data: `data/<namespace>/socket_type/<name>.json`
- Custom gem bonus kinds can be registered from code
- Java API and datagen helpers, see README

# 2.4.1

- Updated for Minecraft 26.2
- Updated for Minecraft 26.1.2 (Java 25)
- Fixed Curios attribute bonuses on NeoForge
- Creative tab now lists blocks first

# 2.4.0

**Important disclaimer** - NeoForge users need to unequip their spell books, jewelry, relics and quivers to preserve it, before updating to this version!

- NeoForge version no longer depends on Forgified Fabric API
- Fully translated content, now supporting 20 languages
- Removed Accessories mod support
- Added Curious API slot mod support (NeoForge only) 

# 2.3.3

- Update several translations

# 2.3.2

- Update several translations

# 2.3.1

- Rebalance some item attribute values

# 2.3.0

- Add new critical strike related unique jewelry: Ring of Torment, Necklace of Anguish
- Add new common jewelry: Diamond Ring
- Diamond jewelry now grants Attack Speed bonus
- Add support for modId based attribute bonuses
- Add vanilla recipe book support

# 2.2.0

- Update slot mod compatibility

# 2.1.2

- Upgrade translations

# 2.1.1

- Fix Trinkets compatibility on Fabric
- Rework compat abstraction

# 2.1.0

- Migrate to Architectury
- Update some translations

# 2.0.10

- Update translations

# 2.0.9

- Add smelting recipes to disassemble some jewelry

# 2.0.8

- Add emissive block texture support

# 2.0.7

- Update loot tags

# 2.0.6

- Add category for all crafting recipes

# 2.0.5

- Support Lithostitched v1.4

# 2.0.4

- Update unique archer ring attribute defaults
- Add lapis lazuli to jewelry shop loot table

# 2.0.3

- Add support for Lithostitched village structure injection
- Update structure files for newer NBT version

# 2.0.2

- Fix gem vein loot tables

# 2.0.1

- Fix Combat Roll attribute references
- Fix dependencies allow running on 1.21

# 2.0.0

- Update to Minecraft 1.21.1
- Add new unique jewelry with generic Spell Power bonuses: Ring of Omnipotence, Pendant of Acumen
- Update some textures
- Adjust villager trades

# 1.3.7

- Make Netherite jewelry fireproof

# 1.3.6

- Fix Deepslate Gem Vein drops as the stone ore variant when mined with Silk Touch #16

# 1.3.5

- Update some translations
- Update unique fire necklace texture
- Fix deepslate gem vein block settings #15

# 1.3.4

- Loot configuration now via Spell Engine (config file: `config/rpg_series/loot`) 

# 1.3.3

- Update attribute config defaults

# 1.3.2

- Update attribute config defaults

# 1.3.1

- Update attribute config defaults
- Update Fabric Loader to 15+ for embedded MixinExtras
- Add French translation, thanks to valentin56610

# 1.3.0

- Update to latest Spell Power Attributes API
- Update to latest Ranged Weapon API
- Archery related uniques, now provides draw speed bonus

# 1.2.4

- Update loot config defaults (to take effect, delete `config/jewelry/loot.json`)

# 1.2.3

- Add Spanish translation, thanks to SirColor #5
- Add Russian translation, thanks to y0nkers #7
- Update chinese translation, thanks to painting11 #8

# 1.2.2

- Fix default attribute configuration for Netherite Sapphire Ring 

# 1.2.1

- Update name for Mod Menu
- Add Ukrainian translation, thanks to @SKZGx
- Add Italian translation, thanks to @Zano1999

# 1.2.0

- Limit Jewelry Shops spawned in villages to 1 per village (configurable), thanks to the Structure Pool API

# 1.1.3

- Add bonus combat roll for archer unique necklace

# 1.1.2

- Nerf Emeralds received from Jewelery Villager trades, thanks to @CaptainSparklez

# 1.1.1

- Add chinese translation, thanks to @Love1painting1
- Update default loot config, so jewelry as loot are more common

It is recommended to delete `config/jewelry/loot.json`, to use the new defaults.

# 1.1.0

- Add 16 new, completely unique pieces of Jewelry, obtainable from endgame chest loot only (configurable)
- Update Jeweler villager profession skin

# 1.0.1

- Fix tooltip attribute text duplication for some modpacks

# 1.0.0

- Initial release

#