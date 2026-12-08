# WoW Warmane — WotLK 3.3.5a Resources

[![WoW](https://img.shields.io/badge/World%20of%20Warcraft-WotLK%203.3.5a-blue)](https://www.warmane.com/)
[![Community](https://img.shields.io/badge/Project-Community%20curated-brightgreen)](https://github.com/allandev1995/warmane-wotlk-3-3-5a-resources)
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-orange)](CONTRIBUTING.md)

A community-curated collection of useful addons, guides, macros, databases, talent calculators and tools for **World of Warcraft: Wrath of the Lich King 3.3.5a**, with a focus on Warmane players.

Uma coleção comunitária de addons, guias, macros, bancos de dados, calculadoras de talentos e ferramentas úteis para quem joga **World of Warcraft: Wrath of the Lich King 3.3.5a**, com foco na comunidade Warmane.

> **Goal / Objetivo:** reunir recursos confiáveis em um só lugar, facilitar a vida de jogadores novos e experientes e manter os créditos dos autores originais. Este repositório organiza links; não redistribui arquivos de terceiros.

---

## Contents | Índice

- [Getting started](#getting-started--começando)
- [Essential addons](#essential-addons)
- [Warmane-specific addon projects](#warmane-specific-addon-projects)
- [Talent calculators and databases](#talent-calculators-and-databases)
- [Class guides: PvE and PvP](#class-guides-pve-and-pvp)
- [Useful macro examples](#useful-macro-examples)
- [Addon installation](#addon-installation)
- [Quick tips](#quick-tips)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)

## Getting started | Começando

- **Warmane website:** https://www.warmane.com/
- **Warmane forum:** https://forum.warmane.com/
- **Warmane addon catalog (WotLK 3.3.5a):** https://warperia.com/warmane-addons/

New to WotLK? Start by checking your realm's rules, client version and community guides before downloading or installing anything.

## Essential addons

The following addons are commonly used by WotLK players. Use the catalog links to find a build intended for the 3.3.5a client; addon names alone do not guarantee compatibility with every realm or client setup.

| Addon | What it does | Find it |
|---|---|---|
| **Questie** | Helps track quests and objectives on the map | [Warmane addon catalog](https://warperia.com/warmane-addons/) |
| **Deadly Boss Mods (DBM)** | Boss timers, warnings and encounter alerts | [DBM Warmane project](https://github.com/Zidras/DBM-Warmane) |
| **Details! Damage Meter** | Tracks damage, healing and other combat data | [Warmane addon catalog](https://warperia.com/warmane-addons/) |
| **Bagnon** | Combines bags and provides easier inventory browsing | [Warmane addon catalog](https://warperia.com/warmane-addons/) |
| **AtlasLoot Enhanced** | Lets you browse dungeon and raid loot tables | [3.3.5a addon collection](https://github.com/NoM0Re/WoW-3.3.5a-Addons) |
| **GearScore Lite** | Displays a gear-score estimate on character tooltips | [Warmane addon catalog](https://warperia.com/warmane-addons/) |

**Tip:** check the addon's page for its supported game version, last update, dependencies and installation notes. Back up your `WTF` and `Interface\AddOns` folders before replacing an existing setup.

## Warmane-specific addon projects

- **Warmane AddOns Collection:** https://github.com/matejkadlec/warmane-addons — custom addons developed for Warmane's WotLK 3.3.5a servers.
- **DBM Warmane:** https://github.com/Zidras/DBM-Warmane — a DBM project focused on Warmane.
- **WoW 3.3.5a Addons:** https://github.com/NoM0Re/WoW-3.3.5a-Addons — a collection of addon references and files for the 3.3.5a client.
- **Warperia — Warmane Addons:** https://warperia.com/warmane-addons/ — searchable catalog with addon categories and realm filters.

Always read each project's README and license. Give credit to the original authors and respect their distribution terms.

## Talent calculators and databases

| Resource | Use |
|---|---|
| [WoWAzeroth — WotLK Talent Calculator](https://wowazeroth.com/en-us/talents/) | Plan talents and glyphs using the WotLK 3.3.5a data set |
| [WotLKDB — Talent Calculator](https://wotlkdb.com/?help=talent-calculator) | Build and share a WotLK talent setup |
| [WoWAzeroth — WotLK Database](https://wowazeroth.com/en-us/database/wotlk-3-3-5a/) | Look up items, spells, NPCs and quests for WotLK 3.3.5a |
| [WotLKDB — Items](https://wotlkdb.com/?items=) | Search items and review item sources |
| [WotLKDB — Spells](https://wotlkdb.com/index.php?spells=-2) | Search spells and class abilities |

Database information is a reference, not a guarantee that every item, drop, spell or mechanic behaves identically on every Warmane realm. Check important details in-game and in current realm discussions.

## Class guides: PvE and PvP

Use the Warmane forum's class sections to find player-written guides for rotations, talents, glyphs, gearing, arena compositions, raids and dungeon roles.

- [Druid — Introduction & List of Guides](https://forum.warmane.com/showthread.php?t=221886)
- [Warrior — Introduction & List of Guides](https://forum.warmane.com/showthread.php?t=152768)
- [Priest — Introduction & List of Guides](https://forum.warmane.com/showthread.php?t=81654)
- [Warmane Forum](https://forum.warmane.com/) — search for your class and include `3.3.5a` plus `PvE` or `PvP` in the search terms.

Guides can be old or realm-specific. Check the patch version, publication date, comments and whether the advice applies to your character's role.

## Useful macro examples

Macros are often class- and role-specific. Test them on a dummy or in a safe area before using them in a dungeon, raid or Arena.

### Start auto-attack

```lua
/startattack
```

Useful as a line inside an offensive ability macro to begin auto-attacking when the ability is pressed.

### Mage — Counterspell on focus, otherwise current target

```lua
#showtooltip Counterspell
/cast [@focus,exists,harm,nodead] Counterspell; Counterspell
```

This example is for Mages. It casts Counterspell on a valid hostile focus target; otherwise it attempts to cast on the current target. Set a focus target first.

## Addon installation

1. Exit World of Warcraft.
2. Download the addon version marked for **WotLK 3.3.5a** from its original project or a trusted catalog.
3. Extract the addon folder into `World of Warcraft/Interface/AddOns/`.
4. Check that the addon's `.toc` file is directly inside its own folder. Avoid an extra nested folder such as `AddOns/AddonName/AddonName/`.
5. Start the game, open the character-selection **AddOns** menu and enable the addon. Enable **Load out of date AddOns** only when needed and when you trust the source.
6. Enter the game. If you changed addon files while logged in, use `/reload` or restart the client.

If the game reports a missing dependency or Lua error, check the addon's instructions and remove or update the incompatible addon. Do not delete Blizzard's default interface folders.

## Quick tips

- Confirm that the download is specifically for client **3.3.5a (build 12340)** when the author provides a build number.
- A version that works on one private server may not work perfectly on another.
- Keep a backup of your `WTF` folder to preserve addon settings.
- Download from the original author or a trusted project whenever possible.
- Never share account credentials, authentication codes or private account information when asking for help.

## Contributing

Suggestions and corrections are welcome! Before opening a Pull Request, please:

1. Check whether the resource is already listed.
2. Prefer the original author/project page over re-uploaded files.
3. Include the resource name, category, direct URL and a short description.
4. State the supported game version and realm, if known.
5. Mention when and how compatibility was checked. Do not claim that a resource was tested if it was not.

Read [CONTRIBUTING.md](CONTRIBUTING.md) for the contribution guidelines.

## Disclaimer

This is an independent, community-maintained resource list. It is **not affiliated with, endorsed by or an official project of Warmane or Blizzard Entertainment**. World of Warcraft and related marks belong to their respective owners. Addons and guides remain the property of their original authors. Links are provided for convenience; use them at your own discretion and follow each site's terms and licenses.

---

If this list helped you, consider giving the repository a ⭐ **Star** and sharing it with other WotLK players.

**Repository:** https://github.com/allandev1995/warmane-wotlk-3-3-5a-resources
