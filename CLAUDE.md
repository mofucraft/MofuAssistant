# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Build the plugin JAR (creates build/libs/MofuAssistant.jar)
./gradlew shadowJar

# Full build with sources and javadoc
./gradlew beforeDeploy

# Clean and rebuild
./gradlew clean shadowJar
```

Note: There are no unit tests in this project. Testing is done manually on a Minecraft server.

## Project Overview

MofuAssistant is a Minecraft Paper/Spigot plugin (Java 16+, targets Paper 1.21.4+) with two main features:
- **Peaceful Mode**: Per-player, per-world hostile mob targeting prevention
- **Osusowaken System**: LuckPerms-integrated community item distribution with bi-weekly automated cycles

## Architecture

```
src/main/java/page/nafuchoco/mofu/mofuassistant/
├── MofuAssistant.java          # Main plugin entry, singleton via getInstance()
├── MofuAssistantApi.java       # Public API, manages player data cache
├── MofuAssistantConfig.java    # Config wrapper using Java records
├── community/                   # Osusowaken distribution system
│   ├── CommunityDistributionManager.java  # LuckPerms bridge
│   ├── DistributionScheduler.java         # Bi-weekly cron scheduling
│   ├── DistributionGUI.java               # Inventory-based UI
│   ├── CommunityPool.java                 # Atomic pool operations
│   ├── OsusowakenCommand.java             # /osusowaken handler
│   └── CommunityInviteCommand.java        # /community handler
├── database/                    # HikariCP-based persistence layer
│   ├── DatabaseConnector.java   # Connection pooling (SQLite/MySQL/MariaDB)
│   └── *Table.java              # Table implementations (repository pattern)
├── data/                        # Data models
└── listener/                    # Bukkit event handlers
```

## Key Patterns

- **Singleton access**: `MofuAssistant.getInstance()`, `MofuAssistantApi.getInstance()`
- **Database**: HikariCP pooling, prepared statements only, enum-based type selection
- **LuckPerms integration**: Soft dependency - community features require `osusowaken.enable` permission on groups
- **Concurrency**: Bukkit scheduler for async, atomic operations for pool distribution
- **Config**: Java 16 records for immutable nested configuration

## Configuration Files

- `plugin.yml` - Bukkit descriptor (version interpolated from build.gradle)
- `config.yml` - Runtime config (database, peaceful mode, Discord webhook)

## Database Tables

| Table | Purpose |
|-------|---------|
| `mofu_assistant` | Player peaceful mode settings |
| `community_distribution` | Distribution history |
| `community_pool` | Active item pools per community |
| `distribution_cycle` | Cycle tracking (start/end times) |
| `community_invite` | Community invitations |

## Distribution Formula

Member count → pool size: 1→160, 2→256(+96), 3→320(+64), 4-99→+32/person, 100+→+16/person

## External Dependencies

- **LuckPerms 5.4+** (soft): Community group detection via permissions API
- **Discord Webhook** (optional): Notifications on cycle start

## Language

Code comments and README are in Japanese. The codebase uses Japanese terminology:
- おすそわ券 (osusowaken) = item distribution tickets
- ピースフルモード (peaceful mode) = peaceful mode
