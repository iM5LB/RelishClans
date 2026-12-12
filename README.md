<div align="center">

## Clan Claims • Upgradable Cores • Wars • Flags • Bank • GUI

![RelishClans](https://github.com/iM5LB/RelishClans/raw/master/docs/assets/RelishClansBanner.png)

<p>
  <a href="https://relishes.studio/"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/website.png" alt="Relish Plugins" height="56"></a>
  <a href="https://papermc.io/"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/paper.png" alt="Paper" height="56"></a>
  <a href="https://purpurmc.org/"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/purpur.png" alt="Purpur" height="56"></a>
  <a href="https://papermc.io/downloads/folia"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/folia.png" alt="Folia" height="56"></a>
  <a href="https://adoptium.net/"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/java21.png" alt="Java 21" height="56"></a>
  <a href="https://relishes.studio/RelishClans/#/README.md"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/gitbook.png" alt="Documentation" height="56"></a>
  <a href="https://modrinth.com/plugin/relishclans"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/modrinth.png" alt="Modrinth" height="56"></a>
  <a href="https://discord.gg/jDr2KZcGXk"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/discord-plural.png" alt="Discord" height="56"></a>
  <a href="https://github.com/iM5LB/RelishClans"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/github.png" alt="GitHub" height="56"></a>
  <a href="https://github.com/iM5LB/RelishClans/issues"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/issues.png" alt="Issues" height="56"></a>
  <a href="https://creators.sa/m5lb"><img src="https://raw.githubusercontent.com/iM5LB/RelishClans/master/assets/badges/donate.png" alt="Donate" height="56"></a>
</p>

</div>

---

## 🌟 **Why Choose RelishClans?**

RelishClans is a modern clan plugin for Paper, Purpur, and Folia — chunk claims, territory protection, upgradable clan cores, wars, flags, shared bank and chest, clan identity, and PlaceholderAPI. Built for 1.21+ with YAML, SQLite, or MySQL storage.

### ✨ **Key Highlights**

🗺️ **Chunk claims** — claim, unclaim, autoclaim, radius claim, contiguous mode, and chat map  
🏰 **Upgradable core** — beacon clan core; tiers improve war capture defense  
⚔️ **Wars** — declare war, capture cores, protection drop (Premium)  
🚩 **Flags & upgrades** — economy-backed unlocks and per-clan tiers  
🆔 **Clan identity** — color + icon tag across holograms, titles, chat, and GUI  
🖥️ **Full GUIs** — roster, claims, bank, flags, war, identity, and visuals; native Cumulus forms for Bedrock  
🧵 **Folia supported** — fully region-scheduler compatible  
🏛️ **Integrations** — Vault, WorldGuard, PlaceholderAPI, Floodgate  

---

## 📋 **Requirements**

| Component | Requirement |
|-----------|-------------|
| **Minecraft** | 1.21+ |
| **Server** | Paper, Purpur, Folia, or Paper-based forks |
| **Java** | 21+ |
| **Soft Dependencies** | Vault (economy), WorldGuard (regions), PlaceholderAPI (optional), Floodgate (Bedrock forms) |

---

## 🚀 **Features Overview**

### 🗺️ **Claims & Protection**

- Claim, unclaim, autoclaim, radius claim (`/clan claim 1` = 3×3), and optional contiguous territory
- `/clan map` — chat claim map + border flashes
- Territory protection: block break/place, containers, interact, and entry denial flags
- Claim buffer — configurable minimum gap between clans

### 🏰 **Clan Core**

- Beacon core placed on first claim — `/clan home` teleports to it
- Upgrade tiers (Iron → Netherite) improve war capture time and radius — **Premium**
- Core relocator moves the beacon (`/clan movecore`) — **Premium**
- Starter core item — admins can hand out `/clan admin startercore`

### ⚔️ **Wars** ⭐

- Declare war, surrender, and capture the enemy core
- Protection drops while a core is being captured; auto-end timer
- War alerts, GUI management, and admin war tools

### 🚩 **Flags & Upgrades**

- Unlockable flags: shared chest, clan fly, claim/member boosts, entry deny, pvp mode, and more
- Per-tier settings and upgrade costs paid from clan bank, then wallet
- `locked: true` in config makes a flag server-controlled — players see "Locked by server"

### 🏦 **Economy, Mail & Logs**

- Clan bank deposit/withdraw via Vault
- Shared clan chest GUI (base tier)
- Clan mail between members
- Claim activity logs with movement replay — **Premium** (`/clan logs`)

### 🆔 **Clan Identity**

- `/clan color`, `/clan tag`, `/clan identity` picker GUI
- Named colors + hex `#RRGGBB` tints applied to names, holograms, chat, and claim particles
- Paid tags purchasable with clan bank/wallet

### 🖥️ **GUIs & Bedrock**

- Chest-inventory clan GUI for roster, claims, bank, flags, war, identity, and visuals
- `/clans` clan browser — paginated list of every clan; one click joins or declares war
- Bedrock/Geyser players get native Cumulus forms via Floodgate

⭐ = premium feature (license key required)

---

## 🎮 **Commands**

**Commands:** `/clan`, `/c` (bare shows help) · `/clans` (bare opens the clan browser)

### Player / Clan Commands

| Command | Description |
|---------|-------------|
| `/clan create <name>` | Create a clan |
| `/clan disband` | Disband (confirm twice) |
| `/clan invite <player>` | Invite a player |
| `/clan join <clan>` | Join a clan by name |
| `/clan request <clan>` | Send a join request |
| `/clan accept` / `/clan deny` | Answer join requests |
| `/clan invites` | View pending invites |
| `/clan leave` | Leave your clan |
| `/clan roster` | Member roster |
| `/clan kick/promote/demote/transfer <member>` | Manage members |
| `/clan claim [radius]` | Claim chunk or area |
| `/clan unclaim [radius\|all]` | Unclaim chunk, radius, or all |
| `/clan autoclaim` | Toggle walk-to-claim |
| `/clan map` | Chat claim map + borders |
| `/clan gui` | Open clan GUI |
| `/clans` · `/clan browse` | Clan browser — join or declare war in one click |
| `/clan bank` | Clan bank GUI |
| `/clan chest` | Shared storage |
| `/clan rename <name>` / `/clan description <text>` | Edit clan identity |
| `/clan mail` | Clan mail |
| `/clan logs` | Claim activity log + replay (Premium) |
| `/clan teleport` | Teleport to core |
| `/clan color [name]` | Set clan color |
| `/clan tag [symbol]` | Set icon tag |
| `/clan identity` | Color & tag picker GUI |
| `/clan ally <clan>` | Request / accept alliance |
| `/clan info [clan]` | Clan details |
| `/clan fly` | Toggle clan fly (Premium) |
| `/clan war <clan>` | Declare war (Premium) |
| `/clan surrender <clan>` | End war (Premium) |
| `/clan movecore` | Move clan core (Premium) |
| `/clan toggle <option>` | Particles / titles / bossbars / fly |

### Admin Commands

| Command | Description |
|---------|-------------|
| `/clan admin clans` | Browse and manage all clans |
| `/clan admin wars` | View / force-end wars |
| `/clan admin endwar <a> <b>` | Force-end a war |
| `/clan admin startercore [player]` | Give a starter core item |
| `/clan license` | License status |
| `/clan reload` | Reload config and language |

---

## 🔑 **Permissions**

| Permission | Default | Description |
|------------|---------|-------------|
| `relishclans.command` | `true` | Use `/clan` |
| `relishclans.admin` | `op` | Admin bypass, reload, `/clan admin` |
| `relishclans.cooldown.bypass` | `op` | Bypass action cooldowns |

Clan **roles** (Member → Officer → Admin → Leader) gate in-game actions such as claim, war, bank withdraw, and identity.

---

## ⚙️ **Configuration**

### **Basics**

```yaml
settings:
  max-members: 25
  max-claims: 50
  contiguous-claims: false
  max-claim-radius: 2
  claim-buffer: 1

storage:
  type: YAML   # YAML | SQLITE | MYSQL

language: "en"

license-key: ""
check-for-updates: true

cooldowns:
  teleport: 30
  claim: 3
  war: 60
```

### **Clan identity & core**

```yaml
clan-identity:
  default-color: red
  default-tag: "⚔"
  colors: [red, dark_red, gold, yellow, green, aqua, blue, light_purple, white, gray]

core:
  levels:
    1: { icon: IRON_BLOCK, upgrade-cost: 0, extra-capture-seconds: 0, radius-bonus: 0 }
    4: { icon: NETHERITE_BLOCK, upgrade-cost: 40000, extra-capture-seconds: 120, radius-bonus: 3 }

war:
  capture-seconds: 120
  auto-end-seconds: 300
```

### **Flags**

Flag definitions live under `flags.definitions` in `config.yml` — icon, unlock cost, defaults, `locked` server control, and per-level settings:

```yaml
flags:
  definitions:
    pvp_mode:
      icon: IRON_SWORD
      unlock-cost: 1500
      default-unlocked: false
      default-active: false
      levels:
        1:
          upgrade-cost: 0
          lore:
            - "<gray>Allows clan members to fight each other"
```

---

## 🔌 **Integrations**

- **Vault** — economy provider for bank, flag costs, tag purchases, war rewards
- **WorldGuard** — region claim/fly/war flag hooks
- **PlaceholderAPI** — `%relishclans_*%` placeholders for chat, TAB, scoreboards
- **Floodgate/Geyser** — Bedrock players get native forms for every GUI
- **Folia** — fully region-scheduler compatible via the `Tasks` layer

**PlaceholderAPI** identifier: `relishclans`

```text
%relishclans_name% / %relishclans_tag% / %relishclans_display_name%
%relishclans_bank% / %relishclans_bank_short%
%relishclans_claims% / %relishclans_max_claims% / %relishclans_members%
%relishclans_core_level% / %relishclans_power% / %relishclans_rank%
%relishclans_role% / %relishclans_is_leader%
%relishclans_at_war% / %relishclans_allies_display% / %relishclans_enemies_display%
%relishclans_in_claim% / %relishclans_claim_owner_display%
```

---

## 🌍 **Languages**

Bundled: **English** (`lang/en.yml`).

Copy to `lang/<code>.yml`, set `language: "<code>"` in `config.yml`, then `/clan reload`.

---

## 📄 **License**

**RelishClans is proprietary software. All rights reserved.**

### License Types

#### ⏳ Trial Version
- 14-day free trial, requested automatically on first boot — one per device
- Full feature set during the trial

#### ⭐ Premium Version
- Requires a valid license key from the [Relish Store](https://relishes.studio/product/relishclans)
- Pasted into `license-key` in `config.yml`
- Validated on startup and every 30 minutes; license responses are RSA-signed
- Ops are warned in-game during the last 3 days before expiry
- Free features (clans, claims, bank, chest, identity, basic flags) remain available without a key

For full license terms, see the [LICENSE](LICENSE) file.

---

<div align="center">

**Made With ❤️ by M5LB**

</div>
