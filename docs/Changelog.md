# Changelog

All notable changes to RelishClans.

## [1.1.0] - 2026-11-29

### Added
- **Folia support** — the plugin now runs on Folia servers as well as Paper/Purpur. A `Tasks` compatibility layer routes every scheduled task to the correct Folia scheduler (global region, region-at-location, or entity scheduler) while keeping the classic Bukkit scheduler on Paper, so behavior there is unchanged. `plugin.yml` declares `folia-supported: true`.

### Changed
- Holograms, war capture ticks, claim borders, replay mannequins, core block placement/removal, and all inventory/Geyser form actions are dispatched onto the owning region's thread on Folia
- All player-bound output (chat, action bars, titles, sounds, boss bars, particles) is marshalled onto the recipient's region thread
- Shared state (`ClanManager`, `Clan`, `War`, claim/mail/log lists, GUI tracking maps) moved to concurrent collections for multi-region access
- `pvp_mode` is no longer server-locked by default — clans can unlock it (1500) and control friendly fire themselves
- Server-locked flags (`locked: true`) now show "Locked by server" in GUIs/forms instead of implying they are unlockable

### Fixed
- All teleports use `teleportAsync` on Folia (was throwing `UnsupportedOperationException` in region threading)
- Clan core restoration no longer sync-loads chunks off-region at startup; unloaded cores are placed lazily on chunk load
- Radius claims use coordinate math instead of `getChunkAt`, avoiding cross-region chunk access
- Claim-effect tick skips dead players (Folia keeps ticking corpses; `setHealth` broke respawn)

### Notes
- On Folia, holograms may pop in/out at region borders (players in an adjacent region don't count toward the proximity check) — cosmetic only and self-corrects on region entry
- WorldGuard region protection requires a Folia-compatible WorldGuard build on Folia servers
- Bedrock/Geyser form responses are marshalled onto the player's entity thread

## [1.0.2] - 2026-11-28

### Added
- **Clan browser** — `/clans` (aliases `/clan clans`, `/clan browse`, `/clan list`) opens a paginated GUI listing every clan with tag, leader, members, claims, bank, core tier, and war/ally status. One click acts: clanless players send a join request, officers declare war (premium-gated, `ClanPermission.WAR` + cooldown), and your own clan opens its menu. Bedrock players get matching Cumulus forms.
- **`/clan gui` for clanless players** now opens the clan browser instead of an error
- **Flag locking** — `locked: true` under `flags.definitions.<id>` in `config.yml` prevents players from unlocking, upgrading, toggling, or editing a flag; locked flags reset to their configured defaults on load/reload and display "Locked by server" in GUIs/forms
- License console output now matches RelishGuard — banner shows `License: Checking...` until the async check completes, then `Active (until <date>)` or `Inactive (<status>)`

### Fixed
- **Performance** — removed per-event chunk lookups from the claim-protection hot path, hoisted `Location` allocations in protection/move listeners, cached clan YAML parsing at startup (4 parses → 1), gated boss-bar refreshes to content changes, and reduced hologram visibility packet spam to actual state transitions
- **Claim logs** — saves debounced to one per 2s (was a full file rewrite per block event), interact events no longer double-logged per hand, and entry trimming is now O(n)
- **Bedrock/Geyser** — clan tag sprites are stripped for Bedrock viewers (plain symbols still render), and `isBedrock` checks are cached instead of reflective calls per message

## [1.0.1] - 2026-09-24

### Added
- **Entry Denial** flag (`entry_deny`) — block non-members from walking/teleporting into claims (settings for neutrals, allies, war enemies)
- **Clan fly braking** — `fly.brake` + per-tier `brake` on `clan_fly`
- PlaceholderAPI: location (`in_claim`, `claim_owner_display`, …), role checks, ratios, `bank_short`, smart ally/enemy display lists

### Fixed
- Territory boss bar / fly / visuals update correctly on teleport, world change, and respawn
- `%relishclans_at_war%` returns `"false"` (not `"0"`) when not in a clan

## [1.0.0] - 2026-07-27

### Added
- Chunk claiming with radius claim/unclaim, autoclaim, optional contiguous mode, and `/clan map`
- Upgradable clan core (beacon) — tiers improve war capture time / radius
- War system with core capture, protection drop, auto-end, and admin war tools
- Free / Premium licensing (`license-key`) with gated features and `/clan license`
- Update checker (`check-for-updates`) via GitHub releases — console banner + admin join notify
- Clan identity: color + icon tag (`/clan color`, `/clan tag`, `/clan identity`)
- Flags & upgrades (chest, fly, locks, war shield, claim/member boosts, and more)
- Clan bank, shared chest, allies, roles (Member → Leader)
- Configurable action cooldowns with `relishclans.cooldown.bypass`
- Storage backends: YAML, SQLite, MySQL
- Soft-depends: Vault, WorldGuard, PlaceholderAPI (`%relishclans_*%`), PacketEvents (claim replay playback)
- Full MiniMessage language file (`lang/en.yml`)
- Clan GUI for roster, claims, bank, flags, war, identity, and visuals
- Clan mail (`/clan mail`) and claim activity logs with optional movement replay (`/clan logs`)
- Documentation under `docs/`

## Next Steps

- [Installation](Installation.md)
- [Configuration](Configuration.md)
- [Commands](Commands.md)
