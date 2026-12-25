# Changelog

All notable changes to Berserker are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [3.2.2+1.21.1]

### Fixed

- Fixed Blood Sacrifice leaving the player at exactly 0 health when its cost matched the remaining health

## [3.2.1+1.21.1]

### Added

- The Loot & Explore themed Berserker Axes count as Ender Dragon, Wither, Glacial and Elder Guardian weapons for Loot & Explore's smithing advancements

### Fixed

- Recipes for smelting Berserker gear down are now unlocked in the recipe book
- The Loot & Explore themed Berserker Axes cast their More RPG Library spells again (Dragon Claw, Waterbomb, Wither Pulse, Avalanche), they pointed to spell ids that don't exist
- Sound effects are now mono and 48 kHz, so they come from the right direction and get quieter with distance like vanilla sounds

## [3.2.0+1.21.1]

### Changed

- Adopt Spell Engine 1.10.9 & More RPG Library 2.8.0
- **BREAKING for modpack/datapack developers:** More RPG Library's namespace was renamed `more_rpg_classes` -> `mrpg_lib` (and its advancement root moved to `mrpg_lib:root`). If you have any data files, loot tables, tags or advancements that reference the old `more_rpg_classes:`/`more_rpg_content:` ids from this mod or MRPGL, update them to `mrpg_lib:`
- Updated internal advancement parents, mod dependency declarations (fabric.mod.json, neoforge.mods.toml)
- Berserker equipment is now affiliated loot: it drops more often for players carrying the matching spell book

## [3.1.1+1.21.1]

### Changed

- Drop Forgified Fabric API (FFAPI) as a required dependency
- Replace AzurelibArmor with ArmorModelAPI

## [3.1.0+1.21.1]

### Changed

- Adopt Spell Engine 1.10 - Thanks Daedelus for the PR!

## [3.0.0+1.21.1]

**Spell Expansion**
**Balancing & Internal Changes:**

### Added

- Added uk_ua localization- #9 - thx: Ch1sho

### Changed

- Adapt to Spell Engine 1.9.10+ API Changes
- T2 Apprehend: Strikes a wide area in front of you, pulling hit enemies towards you and lowering their armor.
- T4 Northerners Guillotine: Leaps to the target, striking a lethal blow. Deals damage, increasing by every level of a harmful effect on the target.
- Always critically strikes targets at or below 25% of their max health. (highly configurable)
- Outrage is now a T3 Spell and slightly increases the duration of an ongoing Rage Effect 
- Changed Blood Reckoning: When activated, gain a portion of absorption hearts depending on your missing health
- When the effect runs heart a portion of your remaining absorption hearts heal you. (everything configurable in Tweaks Config)
- Armory & Arsenal Compat Equipment is no added to a separate Item Group

### Fixed

- Fixed Outrage removing Absorption Hearts

## [2.6.0+1.21.1]

**Update to use Spell Engine 1.9.0**

### Added

- Added a new Weapon Skill **Decapitate** for Berserker Axes.

### Changed

- DISCLAIMER: All spell books and spell scrolls will be reset, due to major API changes.
- The Berserker Spell Book now offers 3 spells only, to match other classes
- Outrage & Blood Reckoning are now T4-Spell Choices

### Fixed

- Fixed the Double Wielded Berserker Axe Animations

## [2.5.6+1.21.1]

### Added

- Add spellbook description

## [2.5.5+1.21.1]

### Changed

- Datagen methods got added to the project, so most data-related files gets generated
- Improve the Berserker-Class Advancements

### Fixed

- Fixed Wild Rage's Effect Particle Renderer Spamming too many Particles

## [2.5.4+1.21.1]

### Added

- Add New Tier 5 Berserker Axe - Toranos's Axe

### Changed

- Berserker Raid Axe's now disable Shields
- migrate Particles and Sounds from this Mod to More RPG Library

### Fixed

- fix Aeternium Beserker Axe Recipe

## [2.5.3+1.21.1]

### Added

- Add Black Cleaver and Skofnung to rpg_series weapon loot tier 5

### Changed

- Enable the Armory Tier Set - "Warlord" for the Berserker Class

## [2.5.2+1.21.1]

### Added

- add optional critical strike mod armor attributes

## [2.5.1+1.21.1]

### Changed

- update azurelib

## [2.5.0+1.21.1]

### Changed

- Move to Architectury Enviroment for Multiloader
- NeoForge Beta!
- Changed Spell Book Texture to be more in line with the RPG-Series Books (by SirGhaith, Thanks!)
- Improve Armor Model Assets (by Slepykat, Thanks!)

## [2.4.9+1.21.1]

### Changed

- Delete Berserker Spell School, its now provided by the More RPG Library
- Overhaul Advancements
- Rebalanced some spells for the upcoming skill tree add-on
- Change Blood Reckoning, its no longer an area damage effect
- It only heals and converts absorption hearts to health now
- Outrage no longer deals damage per hit and adds grievous wounds
- Outrage now only clears all harmful effects, increases attack speed & damage, and doubles the rage effect duration if its active

### Fixed

- Fix Armory Compat for upcoming T5 Armor Set

## [2.4.8+1.21.1]

### Added

- **Added New Tier 5 Weapons!**
- [DISCLAIMER] These are available if Arsenal (RPG-Series) is installed or the config is enabled
- Sword: Skofnung
- Berserker Axe: Black Cleaver
- New Melee Passive Carve: Chance to reduce Armor and increasing incoming damage, stacking up to amplifier 5

### Changed

**TECHNICAL & INTERNAL CHANGES**
- Project Clean Up
- Added new SFX for the Spells
- Add Spell Datagen
- Removed Frostiful & EnviromentZ Compat (Extra Datapack will be released)
- Blood Reckoning now uses a custom spell impact instead of a status effect (configurable in tweaks config)
- already added Armory Compat Code (just awaiting Armor Model & Texture for release)
- slightly increase bettercombat attack range of berserker axes
- Outrage Spell Changed -> is now a Stash Effect
- you gain additional Attack Speed, Harmful Effects get cleared when the effect is applied
- your melee hits deal extra damage and inflict the grievous wounds effect

### Fixed

- Fix a Crash without LNE in dev environment
- Fix Berserker Melee spell school double counting sharpness enchantment

## [2.4.7+1.21.1]

### Changed

- Spell Engine 1.7 update

### Fixed

- Fix Crash with Outrage Spell

## [2.4.6+1.21.1]

### Changed

- fixe some target modifiers in Passive Spell Impact

## [2.4.5+1.21.1]

### Added

- add LNE Berserker Axe Variants

### Changed

- update to newest spell engine api
- Structures and Treasure Spells will be added later

## [2.4.4+1.21.1]

### Added

- Add armor meta type tags

## [2.4.3+1.21.1]

### Fixed

- fix broken sword enchanting

## [2.4.2+1.21.1]

### Added

- Add Berserker Spell Scroll and renamed it
- Add smelting recipes for disassembling weapons and armor pieces

### Changed

- Update item textures
- Update Mod Icon

### Removed

- Removed the special axes, they will be reintroduced with the 1.21 Loot & Explore Mod

## [2.4.1+1.21.1]

### Changed

- Spell Engine 1.6 Update
- changed some tags

## [2.4.0+1.21.1]

### Added

- added outrage status effect, removed all CustomImpacts, fully using Spell Engine API for the Berserker Spells
- Add TweaksConfig, so special Weapons can also be used without Better End & Nether and the Aether

### Changed

- Spell Engine 1.5 Update
- increase berserker Better Combat range to 3.0
- Outrage now consumes the Rage Effect at the End of the Casting
- Buffed Movement Speed while casting Rage
- Update to Fabric Loom 1.9

### Removed

- removed old unused spells and their related files
- removed the increased incoming damage from the Rage Buff, because the Berserker already takes big risks going low on health

## [2.3.0+1.21.1]

**- Spell Engine 1.4 Update!**
2.2.2 - 1.21
2.2.1
2.2.0
2.1.0
2.0.3
2.0.2
2.0.1
2.0.0
1.1.0
Official Release of the Mod!

### Added

- added the Holy Raid Axe (Aether Variant)

- Added 3rd tier Armor, Netherite Armor for the Berserker Class
- added all the other Vanilla Material Raid Axes to the Raid Axe Advancement

- new Status Effect, Blood Sacrifice for Bloody Strike due to Absorption logic changes in new minecraft version

### Changed

- AzureLib Armor 3.0 Update!
- Nordic Storm & Bloody Strike range now matching the melee weapon distance
- Updated Berserker Spell Icons (Comissioned Work by SovSeabird)
- **LICENSE CHANGE** All Textures are now under the ARR License

- Update for Spell Scrolls
- Sacrifice Drain, Nordic Storm & Rumbling Swing are disabled as passive spells for the special axes
- The spells will return in the future

- Spell Engine 1.2 Update
- Changed balancing of Armor, to match the new RPG Series balancing
- Northling Armor used Wildling Armor texture, oops

- Spell Engine API Update (1.1.0 + 1.21.1)
- outrage cast duration was 20 seconds accidentally, turned back to 4
- increased bloody strike self damage and nerfed the amount of absorption you get (configurable in effects config)

- 1.21.x Update

**GENERAL CHANGES**
- tweaked the rage Model a bit because the texture was flickering
- code clean up
- removed the primary group from the special spells
- added a crafting recipe for the Berserker Spell Tome
- made rare & netherite tier Axes fireproof
- updated bloody strike texture

**BALANCING**
- added a physical melee berserker spell school, your spells now get enhanced crit chance & damage from your rage attribute
- removed spell crit attributes from frozen and thunder Raid Axe and added Rage Attribute
- again added rage attribute on the Berserker Axes
- changed casting time and spell power coefficient of Sacrifice Drain
- deleted undertow from the Berserker Spell Pool, still available with datapacks
- Bloody Strike now gives Absorption Hearts in trade for your Health instead of Healing, for better synergy with the rage effect & attribute, to stay low on hp
- Outrage now only clears negative effects, if the maximum rage effect amplifier is reached, you also increase the duration of the rage effect if thats the case
- new Spell: Blood Reckoning, healing you and converting your absorption hearts to health, also doubles your active Rage Buff duration
- Wild Rage, Blood Reckoning, Bloody Strike & Outrage now work perfectly together, getting low hp dealing high damage and then healing yourself
- New Spell-Tier Order: 1: Wild Rage 2: Blood Reckoning 3: Bloody Strike 4: Outrage


1.0.8
- Added Compat to BetterEnd & BetterNether, you can craft a Aeternium Raid Axe or a Ruby Raid Axe
- Added Tags for the Berserker Axes

1.0.7
- italian translation thanks to Zano1999
- changed the loot injection for the 3 special weapons to the rpg series tag system

1.0.6
FIXES
- Wild Rage effect gave addition instead of multiply for the Rage Attribute
- fixed something with the Outrage damage calculation and buffed the range
BALANCING
- bloody strike now adds the bleeding effect on non-undead targets
- nerfed hunger costs of the spells
- buffed the damage for all spells
- buffed better combat range of raid axes
- made raid axes attack slower but dealing more damage
- removed the Spell Crit Chance & Spell Crit Damage from the Raid Axes and Berserker Armor
- Buffed the armor values of Berserker Armor and gave them attack speed
- While Soul Devourer is active, you heal yourself on killing enemies ( percentage of their may health, configurable)
VISUALS & ENHANCEMENT
- Updated for Spell Engine version 0.15
- changed Undertow to use new spell engine feature
- walk in normal speed while casting Sacrifice Drain & Outrage
- EnviromentZ & Frostiful Compat for my Berserker Armor
- Crafting with fur Items now functions with tags, to add compat for other fur items
- changed models and textures of raid axes (longer axe then the regular)

1.0.5
- Moved Berserker Spell Cost Damage Source to this mod from More RPG Classes Mod

1.0.4
- changed how Outrage works, now it deals damage according to your rage attribute
- buffed bloody strike, so it heals the player the full amount of the dealt damage
- added russian translation thanks to C'King

1.0.3
- added an effect config file
- added support for german language
- nerfed all spells, made them more exhausting because they don't use items as spell cost
- added advancements for the class
- gave vanilla axes the ability to cast spells

1.0.2
- Experimental Update for new Spell Engine 0.14 Version and Spell Power 0.10 Version
- Changed spell pool and spell assignment for the book and the weapons
- changed the loot system to the RPG Series tag based loot distribution of Spell Engine
- Re-Balanced some Spells
- Re-Balanced some Weapon Attributes

1.0.1
- Update for Spell Engine 0.13.0 compat

1.0.0
- First Release of the Berserker Class Mod
- WIP Beta Version

### Fixed

- fixed rpg series aether weapon tag

- fixed translation file damage calculating-translation for spells
