# 🔍 Discord OSINT Tools - Complete Collection (2026)

**Lista exhaustivă** cu **TOATE** tool-urile gratuite pentru **recon Discord**: username, servere, membri, invite-uri, token-uri. **Actualizat 2026** - **pentesting/red team approved**.

[![Discord](https://img.shields.io/badge/Discord-OSINT-5865F2.svg)](https://discord.com) [![Stars](https://img.shields.io/github/stars/YOURUSERNAME/discord-osint?style=social)](https://github.com/YOURUSERNAME/discord-osint)

## 📋 Conținut Rapid

| Categorie | Nr. Tool-uri | 🎯 Top Picks |
|-----------|--------------|-------------|
| **Username/ID** | 5+ | [Discord.ID](https://discord.id), [Lookup.guru](https://lookup.guru) |
| **Servere** | 5+ | [DISBOARD](https://disboard.org), [Top.gg](https://top.gg) |
| **CLI/API** | 3+ | [discord-osint](https://github.com/ImKKingshuk/discord-osint) |
| **Mobile** | 2+ | Truecaller + Revanced |

## 🚀 TOATE LINK-URILE - Liste Complete

### 🎯 1. USERNAME & PROFILE SEARCH
| Tool | Link | Descriere |
|------|------|-----------|
| Discord.ID | [https://discord.id](https://discord.id) | Username → User ID + profile complet |
| DiscordLookup | [https://discordlookup.com](https://discordlookup.com) | User ID → username/avatar/badges |
| DiscoID | [https://discoid.dev](https://discoid.dev) | User ID → toate detaliile profil |
| Lookup.guru | [https://lookup.guru](https://lookup.guru) | Discord/Steam/Valorant lookup |
| UserSearch.org | [https://usersearch.org/discord](https://usersearch.org/discord) | Username cross-platform |

### 🖥️ 2. SERVER & INVITE RECON
| Tool | Link | Descriere |
|------|------|-----------|
| DiscordServers.com | [https://discordservers.com](https://discordservers.com) | 10K+ servere publice + statistici |
| DISBOARD | [https://disboard.org](https://disboard.org) | Servere cu invite + categorii |
| Top.gg | [https://top.gg](https://top.gg) | Bot-uri + servere populare |
| InviteTracker | [https://invitetracker.com](https://invitetracker.com) | Track invite uses/stats |
| DiscordBotList | [https://discordbotlist.com](https://discordbotlist.com) | Servere cu bot-uri expuse |

### 👥 3. MEMBER & GUILD DUMP
| Tool | Link | Descriere |
|------|------|-----------|
| GuildHash | [https://guildhash.xyz](https://guildhash.xyz) | Server ID → nume + icon |
| DiscordHub | [https://discordhub.com](https://discordhub.com) | Server discovery + membri |
| Maigret | [https://github.com/soxoj/maigret](https://github.com/soxoj/maigret) | `maigret --site discord username` |

### 🛠️ 4. CLI/API TOOLS (Professional)
| Tool | GitHub | Descriere |
|------|--------|-----------|
| discord-osint | [github.com/ImKKingshuk/discord-osint](https://github.com/ImKKingshuk/discord-osint) | Username → servere/membri complet |
| DiscordRecon | [github.com/search?q=discord+recon](https://github.com/search?q=discord+recon) | Guild member export masiv |
| TokenChecker | [github.com/topics/discord-token](https://github.com/topics/discord-token) | Validate/discover tokens |

### 📱 5. MOBILE & EXTENSIONS
| Tool | Link | Descriere |
|------|------|-----------|
| Truecaller | [https://www.truecaller.com](https://www.truecaller.com) | Discord phone links |
| Revanced (YouTube) | [https://revanced.app](https://revanced.app) | Discord server links din video |
| BetterDiscord | [https://betterdiscord.app](https://betterdiscord.app) | Custom plugins scraping |

## 💡 PRO TIPS & COMENZI

```bash
# 1. Extract User ID din link
https://discord.com/users/123456789 → ID: 123456789

# 2. Server ID (Developer Mode ON)
Right-click server → Copy ID

# 3. Bulk username → ID (curl)
curl -s "https://discord.id/api/v1/users/username"

# 4. Instalează CLI
pip install discord-osint-tools
discord-osint --username target_user

# 5. Maigret Discord
maigret --site discord target_username
