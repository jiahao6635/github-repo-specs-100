# Brunowots/RealMap-Global-8.0-TFS-1.2 — Reimplementation Specification

- **Rank**: 50
- **Repository**: `Brunowots/RealMap-Global-8.0-TFS-1.2`
- **URL**: https://github.com/Brunowots/RealMap-Global-8.0-TFS-1.2
- **Commit / Snapshot**: `e127776660c8345a850657868622e5c0cdf3d900` (`git_blobless`, branch `main`)

## 1. Purpose and Scope

This repository implements an open-source MMORPG game server targeting the **Tibia 8.0** client protocol on top of **The Forgotten Server (TFS) 1.2**, bundled with a Global RealMap world dataset and custom gameplay scripts (3,472 total files; 8,047,951 effective code bytes; MIT license; documented in `Readme.md`).

- **Core Capabilities**:
  - Multi-client real-time 2D tile-based MMORPG simulation (`src/game.cpp`) serving Tibia 8.0 and compatible OTClient builds (OTClient, OTClient Mehah, OTClient v8).
  - Full Global 8.0 world regions including Port Hope, Liberty Bay, Rookgaard (with Spike Sword quest), Svargrond, and mainland cities with seeded housing (`znote_schema.sql`).
  - Complete questlines, town raids, real-Tibia addon acquisition missions, balanced monsters, and tweaked 8.0 and 7.6 vocation spell damage scaling (`Readme.md`).
  - Custom gameplay extensions: Kasteria-style Teleport Trainer Dummy, Thais depot Casino NPC, Djinn and rune vendors in Thais, Raid player summon (skull and player loot mechanics), a QuestPoints minimap marking catalog (`data/lib/QuestPoints/Quest.lua`), custom serialized item and player storage (`data/lib/miscellaneous/special_lib.lua`), and dual web-shop order fulfillment for Znote AAC and Gesior AAC.
- **Explicit Scope and Non-Goals**:
  - In scope: C++11 server engine, embedded Lua scripting runtime, XML entity definitions (`data/npc/Spectulus.xml`), binary map loading (`src/iomap.cpp`), and MySQL persistence schema (`znote_schema.sql`).
  - Out of scope: graphical game client assets or binaries, client-side sprite archives, and the external PHP web Account Creation (AAC) storefront.

## 2. Tech Stack, Runtime, and Dependencies

The codebase is split between a **C++11** core engine (1,866,135 bytes across 72 C++ translation units plus 80 header files), an embedded **Lua** scripting layer (5,976,460 bytes across 1,819 Lua scripts), **CMake** build scripts (176,665 bytes), and a **MySQL 5.5+ InnoDB** relational schema (`znote_schema.sql`, `utf8` charset).

| Component | Version or Requirement | Source Manifest | Role in System |
| :--- | :--- | :--- | :--- |
| C++ Compiler | C++11 (`FindCXX11`), optional LTO (`FindLTO`) | `CMakeLists.txt` | Compiles native `tfs` server binary (`-Wall -Werror -pipe -fvisibility=hidden`) |
| CMake | `>= 2.8` (out-of-source enforced) | `CMakeLists.txt` | Cross-platform build orchestration with `cotire` precompiled headers |
| Visual Studio | VS 14 (2015, Format 12.00) | `vc14/theforgottenserver.sln` | Windows `Win32` and `x64` (`Debug` and `Release`) builds |
| Boost | `>= 1.53.0` (`system`, `filesystem`, `iostreams`) | `CMakeLists.txt` | Async TCP networking (Boost.Asio via `system`), filesystem IO, compressed streams |
| LuaJIT or Lua | LuaJIT auto-detected; fallback standard Lua | `CMakeLists.txt` | Embedded gameplay VM controlled by `USE_LUAJIT`; macOS adds 4 GB pagezero flags |
| Crypto++ | Required system package | `CMakeLists.txt` | RSA login decryption, SHA-1 credential hashing, cryptographic primitives |
| PugiXML | Required system package | `CMakeLists.txt` | DOM XML parsing for NPCs (`data/npc/Spectulus.xml`), events, items, and world XML |
| MySQL Client | MySQL client library (`MYSQL_CLIENT_LIBS`) | `CMakeLists.txt` | Sync (`src/database.cpp`) and async (`src/databasetasks.cpp`) SQL persistence |
| Native Threads | `CMAKE_THREAD_LIBS_INIT` | `CMakeLists.txt` | Multi-threaded IO, dispatcher, scheduler, and DB worker concurrency |

## 3. Architecture, Directory Layout, and Module Structure

The system follows an **authoritative single-world C++ engine with an embedded Lua event-driven extension layer**. Performance-critical networking, map indexing, container transactions, combat math, and SQL queuing run in C++, while quests, chat governance, periodic server automation, and web-shop fulfillment execute in Lua. To host both legacy TFS 0.3 and 0.4 scripts alongside modern TFS 1.2 scripts, the runtime loads bidirectional Lua compatibility bridges (`data/lib/compat/compat.lua` and `data/lib/101-compat.lua`).

| Layer | Grounded Files (`referenced_paths`) | Core Responsibility |
| :--- | :--- | :--- |
| Build & Schema | `CMakeLists.txt`, `src/CMakeLists.txt`, `vc14/theforgottenserver.sln`, `znote_schema.sql`, `Readme.md` | Target `tfs` build graph (72 C++ units), VS14 solution, MySQL DDL, and seed data |
| Engine Core & World | `src/game.cpp`, `src/creature.cpp`, `src/combat.cpp`, `src/condition.cpp`, `src/cylinder.cpp`, `src/container.cpp`, `src/depotchest.cpp`, `src/depotlocker.cpp`, `src/bed.cpp`, `src/house.cpp`, `src/housetile.cpp` | Authoritative `Game` state machine, creature hierarchy, combat damage, timed conditions, `Cylinder` inventory abstraction, depots, beds, and player housing |
| Engine Social & Access | `src/chat.cpp`, `src/groups.cpp`, `src/guild.cpp`, `src/ioguild.cpp`, `src/ban.cpp`, `src/commands.cpp` | Chat channels, account and group permission flags, guild lifecycle and wars, bans, and built-in commands |
| Engine IO & Network | `src/connection.cpp`, `src/configmanager.cpp`, `src/database.cpp`, `src/databasemanager.cpp`, `src/databasetasks.cpp`, `src/fileloader.cpp`, `src/iologindata.cpp`, `src/iomap.cpp` | Async TCP socket framing, Lua config loading, sync and async MySQL engines, binary OTBM node reader, login load and save, and map parsing |
| Engine Event Bridges | `src/baseevents.cpp`, `src/actions.cpp`, `src/creatureevent.cpp`, `src/events.cpp`, `src/globalevent.cpp` | XML script registries dispatching `onUse`, `onLogin`, `Player`, `Creature`, `Monster`, `Party`, `onThink`, `onTime`, `onStartup`, and `onRecord` to Lua |
| Lua Core & Compat | `data/lib/lib.lua`, `data/lib/compat/compat.lua`, `data/lib/101-compat.lua`, `data/lib/101-war.lua.lua`, `data/lib/miscellaneous/special_lib.lua` | Library bootstrap, legacy procedural and OOP metatable shims, war constants, table serialization, and `player_misc` storage |
| QuestPoints Catalog | `data/lib/QuestPoints/Quest.lua`, `data/lib/QuestPoints/Marks.lua`, `data/lib/QuestPoints/BuyMarks.lua`, `data/lib/QuestPoints/Show.lua` | City-indexed quest registry, minimap marker coordinates, paid map mark purchase, and quest progress text dialog |
| World Actions & NPCs | `data/actions/lib/actions.lua`, `data/npc/Spectulus.xml` | Shared tool handlers (rope, shovel, pick, machete, crowbar, spoon, scythe, kitchen knife, destroyable items) and XML NPC definitions |
| Lua Event Callbacks | `data/events/scripts/creature.lua`, `data/events/scripts/monster.lua`, `data/events/scripts/party.lua`, `data/events/scripts/player.lua`, `data/creaturescripts/lib/creaturescripts.lua`, `data/creaturescripts/scripts/premcheck.lua` | Combat, spawn loot registration, party shared-exp scaling, player look and stamina hooks, and non-premium outfit downgrade on login |
| Chat Channel Scripts | `data/chatchannels/scripts/advertising.lua`, `data/chatchannels/scripts/advertising-rook.lua`, `data/chatchannels/scripts/englishchat.lua`, `data/chatchannels/scripts/worldchat.lua`, `data/chatchannels/scripts/help.lua`, `data/chatchannels/scripts/tutor.lua`, `data/chatchannels/scripts/gamemaster.lua` | Channel membership gating (`canJoin`), level-1 blocks, 2-minute mute throttling, staff color escalation, and `!mute` moderation |
| Global Automation | `data/globalevents/lib/globalevents.lua`, `data/globalevents/scripts/startup.lua`, `data/globalevents/scripts/serversave.lua`, `data/globalevents/scripts/record.lua`, `data/globalevents/scripts/summon_teleport.lua`, `data/globalevents/scripts/shop.lua`, `data/globalevents/scripts/gesior-shop-system.lua` | Startup DB cleanup, 5-minute server save countdown, online record broadcast, summon leash teleportation, and Znote and Gesior shop pollers |

In addition to the 30 C++ files listed above, `src/CMakeLists.txt` compiles 42 engine units implementing bootstrap (`otserv`, `otpch`, `signals`), server listening and protocol codecs (`server`, `protocol`, `protocollogin`, `protocolgame`, `protocolstatus`, `networkmessage`, `outputmessage`, `rsa`, `waitlist`), task concurrency (`scheduler`, `tasks`), Lua VM binding (`luascript`, `scriptmanager`), spatial and item primitives (`map`, `iomapserialize`, `tile`, `position`, `thing`, `item`, `items`, `mailbox`, `teleport`, `trashholder`, `wildcardtree`, `tools`), and creature or gameplay subsystems (`player`, `monster`, `monsters`, `npc`, `outfit`, `party`, `vocation`, `spawn`, `movement`, `spells`, `talkaction`, `weapons`, `quests`, `raids`).

## 4. Entry Points and Execution Flow

### Build and Process Entry Points
1. **Unix and macOS Build**: Out-of-source CMake invocation of `CMakeLists.txt`, which includes `src/CMakeLists.txt` to compile and link executable `tfs`.
2. **Windows Build**: Visual Studio 14 solution `vc14/theforgottenserver.sln` targeting `theforgottenserver` (`Debug` or `Release`, `Win32` or `x64`).
3. **Database Bootstrap**: Importing `znote_schema.sql` into a MySQL InnoDB database (`global`) to initialize schema tables, triggers, default accounts, and seeded RealMap houses.
4. **Server Process Entry**: Native `main` in the `otserv` compilation unit (`src/CMakeLists.txt`).

### Startup Call Flow
1. **Configuration & Cryptography**: `otserv` loads server settings via `src/configmanager.cpp` and initializes the RSA keypair (`rsa` unit in `src/CMakeLists.txt`) and OS signal handlers (`signals` unit).
2. **Database Initialization**: `src/database.cpp` connects to MySQL; `src/databasemanager.cpp` verifies schema integrity; `src/databasetasks.cpp` spawns the asynchronous SQL writer thread.
3. **World & Asset Loading**: `src/iomap.cpp` uses `src/fileloader.cpp` to parse the binary OTBM world map, towns, spawns, and house tiles (`src/house.cpp`, `src/housetile.cpp`), then restores persisted house inventories (`iomapserialize` unit).
4. **Scripting & Registry Initialization**: `scriptmanager` and `luascript` initialize the Lua VM, load `data/lib/lib.lua` (which sequentially executes the core library, `data/lib/compat/compat.lua`, the quests library, and the miscellaneous library including `data/lib/miscellaneous/special_lib.lua`), and populate event registries via `src/baseevents.cpp` (`src/actions.cpp`, `src/chat.cpp`, `src/creatureevent.cpp`, `src/events.cpp`, `src/globalevent.cpp`, `src/groups.cpp`, `src/commands.cpp`).
5. **Startup Global Event**: `src/globalevent.cpp` fires `onStartup()` in `data/globalevents/scripts/startup.lua` to truncate `players_online`, purge pending `guild_wars`, remove deleted `players` and expired `ip_bans`, and archive expired `account_bans` into `account_ban_history`.
6. **Network Serving**: `src/game.cpp` transitions state to `GAME_STATE_NORMAL` and the `server` listener binds login, game, and status TCP ports, handing accepted sockets to `src/connection.cpp`.

### Runtime Threading and Packet Flow
The engine coordinates four execution contexts:
1. **Network IO Thread(s)** (`src/connection.cpp` over Boost.Asio): reads length-prefixed packets, performs RSA or XTEA decryption, and enqueues work items onto the Dispatcher.
2. **Dispatcher Thread** (`tasks` unit + `src/game.cpp`): executes all game-world mutations and Lua callbacks serially, preventing data races on tiles, creatures, containers, and Lua global tables (such as `PLAYER_STORAGE`).
3. **Scheduler Thread** (`scheduler` unit): owns timed delays (`addEvent`, `onThink`, `onTime`, decay, condition ticks) and posts due tasks to the Dispatcher.
4. **Database Tasks Thread** (`src/databasetasks.cpp`): drains `db.asyncQuery` statements against MySQL off the main tick loop.

## 5. Core Data Models, Schemas, and State

### Relational Schema (`znote_schema.sql`)
All tables use InnoDB with `utf8` character encoding and `NO_AUTO_VALUE_ON_ZERO`.

```sql
CREATE TABLE `accounts` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `name` varchar(32) NOT NULL UNIQUE,
  `password` char(40) NOT NULL, -- SHA-1 hex digest
  `type` int(11) NOT NULL DEFAULT 1, -- 1=Normal .. 5=GOD
  `premdays` int(11) NOT NULL DEFAULT 0,
  `lastday` int(10) unsigned NOT NULL DEFAULT 0,
  `email` varchar(255) NOT NULL DEFAULT '',
  `creation` int(11) NOT NULL DEFAULT 0
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

CREATE TABLE `guilds` (
  `id` int(11) NOT NULL AUTO_INCREMENT PRIMARY KEY,
  `name` varchar(255) NOT NULL UNIQUE,
  `ownerid` int(11) NOT NULL UNIQUE,
  `creationdata` int(11) NOT NULL,
  `motd` varchar(255) NOT NULL DEFAULT ''
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
-- AFTER INSERT trigger `oncreate_guilds` inserts three rows into `guild_ranks`:
-- ('the Leader', level=3), ('a Vice-Leader', level=2), ('a Member', level=1).
```

| Table | Primary Key & Indexes | Key Columns and Runtime Usage |
| :--- | :--- | :--- |
| `accounts` | PK `id`; UNIQUE `name` | Authentication via `src/iologindata.cpp`; seeded with admin `111111` (`type=5`) and normal `222222` (`type=1`) |
| `account_bans` | PK `account_id`; KEY `banned_by` | `reason`, `banned_at`, `expires_at` (0 = permanent); checked in `src/ban.cpp` |
| `account_ban_history` | PK `id`; KEY `account_id`, `banned_by` | Archive target for expired bans migrated by `data/globalevents/scripts/startup.lua` (`expired_at`) |
| `account_viplist` | UNIQUE `(account_id, player_id)`; KEY `player_id` | `description` (varchar 128), `icon` (tinyint 2 unsigned), `notify` (tinyint 1) |
| `guilds` | PK `id`; UNIQUE `name`, `ownerid` | `creationdata`, `motd`; `oncreate_guilds` trigger auto-creates 3 ranks in `guild_ranks` |
| `guild_ranks` | PK `id`; KEY `guild_id` | `name`, `level` (3 Leader, 2 Vice-Leader, 1 Member) managed by `src/guild.cpp` and `src/ioguild.cpp` |
| `guild_membership` | PK `player_id`; KEY `guild_id`, `rank_id` | One guild per player; stores optional `nick` (varchar 15) |
| `guild_invites` | PK `(player_id, guild_id)`; KEY `guild_id` | Pending guild invitations |
| `guild_wars` | PK `id`; KEY `guild1`, `guild2` | `name1`, `name2`, `status` (`0` pending, purged on startup), `started`, `ended` (bigint 15) |
| `guildwar_kills` | PK `id`; KEY `warid` | `killer`, `target` (varchar 50), `killerguild`, `targetguild`, `time` (bigint 15) |
| `houses` | PK `id`; KEY `owner`, `town_id` | `paid`, `warnings`, `name`, `rent`, `bid`, `bid_end`, `last_bid`, `highest_bidder`, `size`, `beds` (200+ seeded RealMap rows) |
| `players`, `players_online`, `ip_bans` | Queried in `data/globalevents/scripts/startup.lua` | Online roster truncated at boot; `players.deletion < now` and expired `ip_bans.expires_at <= now` purged asynchronously |
| `player_misc` | `player_id` (player GUID) | Blob column `info` storing serialized Lua tables via `data/lib/miscellaneous/special_lib.lua` |
| `znote_shop_orders` | `id`, filtered by `account_id` | `type`, `itemid`, `count` polled by `data/globalevents/scripts/shop.lua` |
| `z_ots_comunication` | Row per pending Gesior order | Recipient `name` and delivery payload polled by `data/globalevents/scripts/gesior-shop-system.lua` |

### In-Memory C++ and Lua Domain State
- **Engine Entities**:
  - `Game` (`src/game.cpp`): owns game state (`GAME_STATE_STARTUP`, `GAME_STATE_NORMAL`, `GAME_STATE_CLOSED`, `GAME_STATE_SHUTDOWN`), online players, creature registry, and house manager (`src/house.cpp`).
  - `Cylinder` (`src/cylinder.cpp`): uniform transactional interface implemented by tiles (`src/housetile.cpp`), containers (`src/container.cpp`), depot lockers (`src/depotlocker.cpp`), depot chests (`src/depotchest.cpp`), and player inventories.
  - `Creature` (`src/creature.cpp`): base for players, monsters, and NPCs; tracks health, mana, direction, outfit (`lookType`, `lookHead`, `lookBody`, `lookLegs`, `lookFeet`, `addons`), storage key-value map, summons, and active `Condition` list (`src/condition.cpp`).
- **Lua Global State and Constants**:
  - `WAR_GUILD = 0`, `WAR_ENEMY = 1` (`data/lib/101-war.lua.lua`).
  - `PLAYER_STORAGE`: Lua table keyed by `player:getGuid()`, lazily populated from `player_misc` (`data/lib/miscellaneous/special_lib.lua`).
  - `Quest` (`data/lib/QuestPoints/Quest.lua`): zero-indexed array `{[0] = {Name, Store, Qvalue, Price, Points, City}, ...}` tracking completion thresholds (`player:getStorageValue(Store) >= Qvalue`), map-mark fees (`Price`), and point weights (`Points`).
  - `Marks` (`data/lib/QuestPoints/Marks.lua`): zero-indexed array `{[0] = {pos = {x, y, z}, type = MAPMARK_*, description, Quest, City}, ...}` defining minimap markers (`MAPMARK_BAG`, `MAPMARK_FLAG`, `MAPMARK_GREENSOUTH`).
- **Key Invariants**:
  - Every `guilds` insert must atomically produce three `guild_ranks` rows via `oncreate_guilds`.
  - A player can hold at most one active `guild_membership` (`player_id` is Primary Key) and at most one active `account_bans` row per account (`account_id` is Primary Key).
  - Items marked with `ITEM_ATTRIBUTE_UNIQUEID` or `ITEM_ATTRIBUTE_ACTIONID` are indestructible by `onDestroyItem` (`data/actions/lib/actions.lua`).

## 6. External Interfaces, APIs, CLI Commands, Routes, and Protocols

This server exposes no HTTP or REST endpoints; client communication uses binary Tibia 8.0 TCP protocols (`src/connection.cpp` and protocol units in `src/CMakeLists.txt`), while external web portals exchange state through MySQL tables.

### Network Protocols (Tibia 8.0 Binary TCP)
| Protocol Unit (`src/CMakeLists.txt`) | Framing & Crypto | Purpose and Message Flow |
| :--- | :--- | :--- |
| `protocollogin` | 2-byte little-endian length prefix; RSA-1024 encrypted payload; XTEA-128 encrypted response | Authenticates `accounts.name` + SHA-1 `password` via `src/iologindata.cpp`, verifies `src/ban.cpp`, returns MOTD, character list, world IP and port, and remaining `premdays` |
| `protocolgame` | 2-byte length prefix; initial RSA-1024 login handshake establishing 128-bit XTEA session key | Bidirectional real-time gameplay: movement, tile deltas, combat effects, container operations, trade, NPC dialog, modal text dialogs (`showTextDialog`), minimap marks, and chat channels |
| `protocolstatus` | Plaintext or binary info packet (`0xFF`) | Serves XML server status metadata (players online, uptime, server name, map info) for server lists |

### Chat Channel Interface & Moderation Rules
Each script binds to `src/chat.cpp` via `canJoin(player) -> boolean` and `onSpeak(player, type, message) -> talkType | boolean`.

| Channel Script | `canJoin` Gate | Level-1 Block & Rate Limit | Talk Type & Command Rules |
| :--- | :--- | :--- | :--- |
| `data/chatchannels/scripts/advertising.lua` | `vocationId ~= VOCATION_NONE` or `>= ACCOUNT_TYPE_SENIORTUTOR` | Level 1 blocked; 2-min mute (`CONDITION_CHANNELMUTEDTICKS`, `CHANNEL_ADVERTISING`) | `>= ACCOUNT_TYPE_GAMEMASTER` bypasses limits and promotes `TALKTYPE_CHANNEL_Y` to `TALKTYPE_CHANNEL_O` |
| `data/chatchannels/scripts/advertising-rook.lua` | `vocationId == VOCATION_NONE` or `>= ACCOUNT_TYPE_SENIORTUTOR` | Level 1 blocked; 2-min mute (`CHANNEL_ADVERTISING_ROOK`) | Same GM bypass and `Y` to `O` promotion |
| `data/chatchannels/scripts/englishchat.lua` | Open (no `canJoin` override) | Level 1 blocked if `< ACCOUNT_TYPE_GAMEMASTER` | `>= GAMEMASTER`: `Y -> O`; `< GAMEMASTER`: `O -> Y`; restricts `TALKTYPE_CHANNEL_R1` |
| `data/chatchannels/scripts/worldchat.lua` | Open (no `canJoin` override) | Level 1 blocked if `< ACCOUNT_TYPE_GAMEMASTER` | Same `Y`, `O`, and `R1` role enforcement as English Chat |
| `data/chatchannels/scripts/help.lua` | Open (no `canJoin` override) | Level 1 blocked (`ACCOUNT_TYPE_NORMAL`); checks mute on `CHANNEL_HELP` | `>= ACCOUNT_TYPE_TUTOR` can run `!mute <playerName>` inside channel messages |
| `data/chatchannels/scripts/tutor.lua` | `>= ACCOUNT_TYPE_TUTOR` | None | `>= SENIORTUTOR`: `Y -> O`; `< SENIORTUTOR`: `O -> Y`; `R1` needs `>= GAMEMASTER` or `PlayerFlag_CanTalkRedChannel` |
| `data/chatchannels/scripts/gamemaster.lua` | `>= ACCOUNT_TYPE_GAMEMASTER` | None | `ACCOUNT_TYPE_GOD`: `Y -> O`; non-GOD: `O -> Y`; `R1` needs `GOD` or `PlayerFlag_CanTalkRedChannel` |

### Scripting, XML, and Web-Shop Interfaces
- **Engine Lua Event Hooks**:
  - `data/events/scripts/creature.lua`: `Creature:onChangeOutfit(outfit)`, `Creature:onAreaCombat(tile, isAggressive)`, `Creature:onTargetCombat(target)`.
  - `data/events/scripts/monster.lua`: `Monster:onSpawn(pos, forced)`.
  - `data/events/scripts/party.lua`: `Party:onJoin(player)`, `Party:onLeave(player)`, `Party:onDisband()`, `Party:onShareExperience(exp)`.
  - `data/events/scripts/player.lua`: `Player:onLook(thing, position, distance)`, `Player:onLookInBattleList(creature, distance)`, `Player:onLookInTrade(partner, item, distance)`, `Player:onLookInShop(itemType, count)`, `Player:onMoveItem(item, count, fromPosition, toPosition)`, `Player:onMoveCreature(creature, fromPosition, toPosition)`, `Player:onTurn(direction)`, `Player:onTradeRequest(target, item)`, `Player:onTradeAccept(target, item, targetItem)`, `Player:onGainExperience(source, exp, rawExp)`, `Player:onLoseExperience(exp)`, `Player:onGainSkillTries(skill, tries)`.
- **NPC XML Schema** (`data/npc/Spectulus.xml`): `<npc name="..." script="..." walkinterval="2000" floorchange="0">` wrapping `<health now="100" max="100" />` and `<look type="130" head="0" body="77" legs="78" feet="97" addons="2" />`.
- **Web-Shop SQL Polling Contracts**:
  - Znote AAC (`data/globalevents/scripts/shop.lua`): polls `znote_shop_orders` by online players' `account_id` (`id`, `type`, `itemid`, `count`).
  - Gesior AAC (`data/globalevents/scripts/gesior-shop-system.lua`): polls `z_ots_comunication` across all queued records, filters to online recipients via `getPlayerByName`, creates items with `doCreateItemEx(itemid, count)`, saves with `doPlayerSave(cid)`, and deletes or marks delivered rows via `doQuery(query)`.

## 7. Core Behaviors, Algorithms, and Control Flow

### 1. Server Save Countdown State Machine (`data/globalevents/scripts/serversave.lua`)
Triggered at configured wall-clock time via `onTime(interval)`. Transitions `Game` state sequentially across a 5-minute drain window using `addEvent`:

```lua
-- data/globalevents/scripts/serversave.lua state machine
function onTime(interval)
  broadcastMessage("Server is saving game in 5 minutes. Please logout.", MESSAGE_STATUS_WARNING)
  Game.setGameState(GAME_STATE_STARTUP)           -- block new player logins
  addEvent(firstServerSaveWarning, 120000)        -- T - 3 min: warn, schedule +120000 ms
  return not shutdownAtServerSave                 -- T - 1 min (secondServerSaveWarning): +60000 ms
end

local function serverSave()                       -- T - 0
  if shutdownAtServerSave then
    Game.setGameState(GAME_STATE_SHUTDOWN)        -- persist world, kick players, exit process
  else
    Game.setGameState(GAME_STATE_CLOSED)          -- kick non-staff, save world
    if cleanMapAtServerSave then cleanMap() end   -- sweep loose map items
    Game.setGameState(GAME_STATE_NORMAL)          -- reopen logins
  end
end
```

### 2. Custom Table Serialization & Special Storage (`data/lib/miscellaneous/special_lib.lua`)
Provides schema-less structured attributes on items (`ITEM_ATTRIBUTE_SPECIAL`) and players (`player_misc.info`) without altering C++ serialization:
- **Serialization (`serializeTable`, `indexToStr`, `insertIndex`)**: traverses `pairs(t)` into a table buffer joined by `table.concat`. Accepts `number` or `string` keys and `table`, `number`, `string`, or `boolean` values; emits `{["k"] = "v",[1] = true,}`; prints diagnostic warnings and skips invalid key or value types.
- **Deserialization (`unserializeTable`, `table.copy`)**: compiles `"return " .. str` with `loadstring`, invokes the chunk, and recursively deep-copies into `out` (returning `false` on syntax error).
- **Item Special Attributes**: `Item:setSpecialAttribute(...)` reads `ITEM_ATTRIBUTE_SPECIAL` (default `"{}"`), unserializes, recursively applies variadic `(key, value)` pairs via `setTableIndexes`, re-serializes, and writes back. `Item:getSpecialAttribute(...)` unserializes and returns variadic key lookups via `getTableIndexes`.
- **Player Special Storage**: `Player:getSpecialStorage(storage)` and `Player:setSpecialStorage(storage, value)` lazily invoke `Player:loadSpecialStorage()` (queries `player_misc` for `player:getGuid()`, extracts stream `info`, unserializes into `PLAYER_STORAGE[guid]`). `Player:saveSpecialStorage()` serializes `PLAYER_STORAGE[guid]`, executes `DELETE FROM player_misc WHERE player_id = <guid>`, and inserts `db.escapeBlob(tmp, #tmp)`.

### 3. World Tool Interactions (`data/actions/lib/actions.lua`)
- `onDestroyItem`: rejects non-item targets, items carrying `ITEM_ATTRIBUTE_UNIQUEID` or `ITEM_ATTRIBUTE_ACTIONID`, and items inside containers (`toPosition.x == CONTAINER_POSITION`, sending `RETURNVALUE_NOTPOSSIBLE`). Resolves replacement ID from `cutItems[targetId]` or `ItemType(targetId):getDestroyId()` and handles temporary transforms via `revertItem`, `removeRemains`, and `revertCask`.
- `onUseRope`: rejects container positions; if ground is in `ropeSpots` or tile contains item `14435`, teleports player to `toPosition:moveUpstairs()`; if `targetId == 8592` and `Storage.RookgaardTutorialIsland.tutorialHintsStorage < 22`, sends tutorial advance message.
- `onUseShovel`: if `targetId` is in `holes`, transforms target to `targetId + 1` and invokes `target:decay()`.
- `onUsePick`: checks exact coordinates `Position(32648, 32134, 10)` for stone item `1285`; removes it with `CONST_ME_POFF` and schedules respawn after `20000` ms (`Game.createItem(1285, 1, stonePos)`). Also opens pickable mud and stone tiles (`354`, `355`) gated by unique or action IDs.
- `onUseSpoon`: for The Ice Islands Quest (`Storage.TheIceIslands.Questline >= 21`), grants fine sulphur (`7247`) from lava hole (`388`) when `Storage.TheIceIslands.SulphurLava < 1`, sets storage `1`, sends `CONST_ME_MAGIC_RED`, and handles item `4184`.
- `onUseKitchenKnife`: restricted to knife IDs `{2566, 10511, 10515}`; cutting target `2992` awards Rabbit's Foot (`13159`), transforms target to `2993`, and triggers `CONST_ME_MAGIC_BLUE`.
- Additional tool handlers `onUseMachete`, `onUseCrowbar`, and `onUseScythe` share the same 6-argument `onUse` signature (`player, item, fromPosition, target, toPosition, isHotkey`) and helper `containsId(table, id)`.

### 4. Gameplay Hooks, Progression, and Background Loops
- **Party Shared Experience (`data/events/scripts/party.lua`)**: `Party:onShareExperience(exp)` starts at `sharedExperienceMultiplier = 1.20` (20% base bonus) and counts distinct non-`VOCATION_NONE` base vocation IDs (`getVocation():getBase():getId()`) across the party leader and all members to compute vocation-diversity bonus multipliers.
- **Player Look, Stamina, and Experience (`data/events/scripts/player.lua`)**: `Player:onLook` and `Player:onLookInBattleList` build `"You see " .. thing:getDescription(distance)` and append Item ID, Action ID, Unique ID (within `1..65535`), Health, Mana (when `maxMana > 0`), and `x, y, z` coordinates if `self:getGroup():getAccess()` is true. `Player:onGainExperience(source, exp, rawExp)` short-circuits unmodified `exp` when `source` is nil or another player, and applies stamina rules (`useStamina`) for monster kills.
- **Monster Spawn Loot Hook (`data/events/scripts/monster.lua`)**: `Monster:onSpawn(pos, forced)` attaches creature event `"DropMonsterLoot"` to every newly spawned monster.
- **Premium Outfit Downgrade (`data/creaturescripts/scripts/premcheck.lua`)**: on `onLogin(cid)`, non-premium players wearing restricted look types (e.g., `132`, `133`) are reset to free citizen look types (`128` male, `136` female) while retaining all four outfit color channels.
- **Summon Leash Teleportation (`data/globalevents/scripts/summon_teleport.lua`)**: `onThink(interval)` iterates `Game.getPlayers()`; if a player is outside `TILESTATE_PROTECTIONZONE`, any summon on a different floor (`summonPos.z ~= playerPos.z`) or farther than `distFromMaster` is teleported to `playerPos` with `CONST_ME_TELEPORT`.
- **Online Record Broadcast (`data/globalevents/scripts/record.lua`)**: `onRecord(current, old)` defers a `broadcastMessage` by 150 ms via `addEvent`.
- **QuestPoints Lookup and Map Marking (`data/lib/QuestPoints/BuyMarks.lua`, `data/lib/QuestPoints/Show.lua`)**: `ShowModal(player, playerSayCiudad)` loops `0..#Quest`, matches `City:lower()`, checks `getStorageValue(Store) >= Qvalue` to prepend `[OK] - <Name>  Pts:<Points>`, and opens book dialog item `1949` (`player:showTextDialog`). `buyMarks(player, msg)` matches `Quest[i].Name:lower()`, charges `Price` via `player:removeMoneyNpc`, and applies all matching entries from `Marks[0..#Marks]`.

### 5. Dual-Direction Lua Compatibility Layer
- **TFS 0.x Procedural on 1.2 Engine (`data/lib/compat/compat.lua`)**: injects `CreatureIndex` (`uid`, `type` -> `THING_TYPE_PLAYER`, `THING_TYPE_MONSTER`, `THING_TYPE_NPC`, `itemid` -> `1`) and `ItemIndex` metatable hooks, `pushThing`, `doCombat`, `isCreature`, `isPlayer`, `isMonster`, `isSummon`, `isNpc`, `isItem`, `isContainer`, `getCreatureName`, `getCreatureHealth`, and `getCreatureMaxHealth`.
- **TFS 1.x OOP on Procedural CIDs (`data/lib/101-compat.lua`)**: `createClass(class, inheritance)` creates callable class tables caching `{__index = class, cid = cid}` in `self[cid]` (accepting numeric `cid` or string names resolved via `getPlayerByNameWildcard`), wrapping `Creature:*`, `Player:*`, and `Game.createMonster` methods over `do*` and `get*` calls.

## 8. Configuration, Error Handling, Edge Cases, and Deployment

### Configuration Parameters
| Setting or Option | Scope | Source | Behavior and Default |
| :--- | :--- | :--- | :--- |
| `USE_LUAJIT` | CMake build option | `CMakeLists.txt` | Auto-enabled if LuaJIT is found; disables fallback `Lua`; adds `-pagezero_size 10000 -image_base 100000000` on Apple |
| `CMAKE_BUILD_TYPE` | CMake build option | `CMakeLists.txt` | Supports `Release` and `PERFORMANCE` (`-march=native`); GCC adds `-fno-strict-aliasing` |
| `CMAKE_DISABLE_IN_SOURCE_BUILD` | CMake policy | `CMakeLists.txt` | Hard-enforced `ON`; running CMake in repository root aborts |
| `shutdownAtServerSave`, `cleanMapAtServerSave` | Lua globals | `data/globalevents/scripts/serversave.lua` | Selects full shutdown vs closed-clean-normal cycle at server save T-0 |
| `distFromMaster` | Lua global | `data/globalevents/scripts/summon_teleport.lua` | Tile distance threshold triggering automatic summon teleport |
| Server runtime config | Engine Lua config | `src/configmanager.cpp` | Supplies MySQL credentials, bind IP, login and game ports, MOTD, map path, and world rates |

### Error Taxonomy, Edge Cases, and Security Risks
- **Unsandboxed Deserialization and Quote Escaping (`data/lib/miscellaneous/special_lib.lua`)**: `unserializeTable` executes `loadstring("return " .. str)` directly and `indexToStr` wraps string values in raw double quotes without escaping embedded `"` or backslashes. Reimplementations must escape serialized strings and parse using a safe lexer or restricted environment rather than raw `loadstring`.
- **Non-Atomic Storage Writes (`data/lib/miscellaneous/special_lib.lua`)**: `Player:saveSpecialStorage` executes `DELETE` followed by `INSERT` as two separate `db.query` calls; wrap in a transaction or `INSERT ... ON DUPLICATE KEY UPDATE` to avoid losing `player_misc` data on mid-write failure.
- **Unbounded CID Wrapper Cache (`data/lib/101-compat.lua`)**: `createClass` caches `self[cid]` indefinitely without evicting on logout or death; use weak-value tables or release entries when creatures despawn.
- **Zero-Indexed Lua Arrays (`data/lib/QuestPoints/Quest.lua`, `data/lib/QuestPoints/Marks.lua`)**: both tables start at index `0`, so standard Lua `ipairs` skips index `0`. Iteration must explicitly run `for i = 0, #table do`.
- **Shop Poller Guarding (`data/globalevents/scripts/gesior-shop-system.lua`)**: `doCreateItemEx` validates that `Game.createItem` exists, logging `[ERROR - gesior-shop-system] Error code: 1` otherwise; `getResults` short-circuits offline recipients before building item payloads; `onThink` normalizes millisecond intervals (`interval > 1000` divided by `1000`).
- **Crash Recovery (`data/globalevents/scripts/startup.lua`)**: unconditionally truncates `players_online` and sweeps expired bans and pending wars on boot so unclean process termination never leaves phantom online counts or stuck bans.
- **Default Seed Credentials (`znote_schema.sql`)**: ships seeded accounts `111111` (`type = 5`, GOD) and `222222` (`type = 1`) sharing SHA-1 password hash `3d4f2bf07dc1be38b20cd6e46949a1071f9d0e3d`; rotate or delete before public deployment.

## 9. Build, Run, Test, and Reimplementation Guide

### Build, Provision, and Run Commands
```bash
# 1. Provision MySQL 5.5+ InnoDB database and load schema + RealMap houses
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS global CHARACTER SET utf8;"
mysql -u root -p global < znote_schema.sql

# 2. Out-of-source CMake build (Linux or macOS; disable LuaJIT with -DUSE_LUAJIT=OFF)
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release ..
cmake --build . --parallel

# 3. Launch compiled tfs executable from repository root (after setting DB credentials)
# Windows alternative: open vc14/theforgottenserver.sln and build Release x64
```

### Verification Checklist
The repository ships no automated unit test suite; validate a reimplementation with integration checks:
1. **Schema & Trigger Check**: insert a row into `guilds` and verify `oncreate_guilds` inserts 3 rows into `guild_ranks` (`level` 3, 2, 1); verify `onStartup()` truncates `players_online` and moves an expired `account_bans` row into `account_ban_history`.
2. **Protocol & Login Check**: connect a Tibia 8.0 or OTClient instance over RSA+XTEA, authenticate seeded account `111111`, confirm `premcheck.lua` downgrades restricted outfits for non-premium accounts, and confirm `Player:onLook` shows Item ID, Action ID, and Unique ID for staff access.
3. **Gameplay & Event Check**: test `onUseRope`, `onUseShovel`, `onUsePick` (stone `1285` at `32648, 32134, 10` respawning in 20 s), `Party:onShareExperience` multi-vocation bonus, `Monster:onSpawn` loot registration, `summon_teleport.lua` leash outside protection zones, `serversave.lua` 5-minute countdown, chat channel `canJoin` and `onSpeak` rules, QuestPoints `ShowModal` and `buyMarks`, and `special_lib.lua` round-trip persistence in `player_misc`.

### Ordered Reimplementation Steps
1. **MySQL Persistence & Threading Core**: implement `znote_schema.sql` tables (plus `players`, `players_online`, `ip_bans`, `player_misc`, `znote_shop_orders`, `z_ots_comunication`), synchronous DB pool (`src/database.cpp`), schema manager (`src/databasemanager.cpp`), and async worker (`src/databasetasks.cpp`).
2. **Networking & Tibia 8.0 Codecs**: build Boost.Asio framing (`src/connection.cpp`), RSA-1024 and XTEA-128 crypto (`CMakeLists.txt` Crypto++), and `protocollogin`, `protocolgame`, and `protocolstatus`.
3. **World Loader & Core Simulation**: implement OTBM reader (`src/fileloader.cpp`, `src/iomap.cpp`), `Cylinder` inventory hierarchy (`src/cylinder.cpp`, `src/container.cpp`, `src/depotlocker.cpp`, `src/depotchest.cpp`), `Game`, `Creature`, `Combat`, `Condition`, `House`, `Guild`, and `Ban` subsystems on a serial Dispatcher + Scheduler.
4. **Lua VM & Event Dispatchers**: embed LuaJIT or Lua, bind engine userdata APIs, wire `src/baseevents.cpp` dispatchers (`src/actions.cpp`, `src/chat.cpp`, `src/creatureevent.cpp`, `src/events.cpp`, `src/globalevent.cpp`), and bootstrap `data/lib/lib.lua`.
5. **Compatibility & Storage Libraries**: implement `data/lib/compat/compat.lua`, `data/lib/101-compat.lua`, `data/lib/101-war.lua.lua`, and hardened `data/lib/miscellaneous/special_lib.lua`.
6. **Gameplay Scripts & Chat Governance**: implement `data/actions/lib/actions.lua`, `data/events/scripts/*.lua` event callbacks, `data/creaturescripts/scripts/premcheck.lua`, all seven channel scripts, NPC XML loading (`data/npc/Spectulus.xml`), and the QuestPoints subsystem.
7. **Operational Automation & Shop Integrations**: implement `data/globalevents/scripts/startup.lua`, `serversave.lua`, `record.lua`, `summon_teleport.lua`, and the Znote (`shop.lua`) and Gesior (`gesior-shop-system.lua`) order pollers.

### Grounded Source Provenance

- **Inspected File Paths (66)**: `CMakeLists.txt`, `Readme.md`, `data/actions/lib/actions.lua`, `data/chatchannels/scripts/advertising-rook.lua`, `data/chatchannels/scripts/advertising.lua`, `data/chatchannels/scripts/englishchat.lua`, `data/chatchannels/scripts/gamemaster.lua`, `data/chatchannels/scripts/help.lua`, `data/chatchannels/scripts/tutor.lua`, `data/chatchannels/scripts/worldchat.lua`, `data/creaturescripts/lib/creaturescripts.lua`, `data/creaturescripts/scripts/premcheck.lua`, `data/events/scripts/creature.lua`, `data/events/scripts/monster.lua`, `data/events/scripts/party.lua`, `data/events/scripts/player.lua`, `data/globalevents/lib/globalevents.lua`, `data/globalevents/scripts/gesior-shop-system.lua`, `data/globalevents/scripts/record.lua`, `data/globalevents/scripts/serversave.lua`, `data/globalevents/scripts/shop.lua`, `data/globalevents/scripts/startup.lua`, `data/globalevents/scripts/summon_teleport.lua`, `data/lib/101-compat.lua`, `data/lib/101-war.lua.lua`, `data/lib/QuestPoints/BuyMarks.lua`, `data/lib/QuestPoints/Marks.lua`, `data/lib/QuestPoints/Quest.lua`, `data/lib/QuestPoints/Show.lua`, `data/lib/compat/compat.lua`, `data/lib/lib.lua`, `data/lib/miscellaneous/special_lib.lua`, `data/npc/Spectulus.xml`, `src/CMakeLists.txt`, `src/actions.cpp`, `src/ban.cpp`, `src/baseevents.cpp`, `src/bed.cpp`, `src/chat.cpp`, `src/combat.cpp`, `src/commands.cpp`, `src/condition.cpp`, `src/configmanager.cpp`, `src/connection.cpp`, `src/container.cpp`, `src/creature.cpp`, `src/creatureevent.cpp`, `src/cylinder.cpp`, `src/database.cpp`, `src/databasemanager.cpp`, `src/databasetasks.cpp`, `src/depotchest.cpp`, `src/depotlocker.cpp`, `src/events.cpp`, `src/fileloader.cpp`, `src/game.cpp`, `src/globalevent.cpp`, `src/groups.cpp`, `src/guild.cpp`, `src/house.cpp`, `src/housetile.cpp`, `src/ioguild.cpp`, `src/iologindata.cpp`, `src/iomap.cpp`, `vc14/theforgottenserver.sln`, `znote_schema.sql`.
- **Verified Symbols**: `createClass`, `Creature:getPlayer`, `Creature:getMonster`, `Creature:getNpc`, `Creature:getId`, `Creature:getName`, `Creature:getHealth`, `Creature:getMaxHealth`, `Creature:getMana`, `Creature:getMaxMana`, `Creature:getStorageValue`, `Creature:getHiddenHealth`, `Creature:getSpeakType`, `Creature:getLookDirection`, `Creature:setMaxHealth`, `Creature:setMaxMana`, `Creature:setStorageValue`, `Creature:setHiddenHealth`, `Creature:setSpeakType`, `Creature:teleportTo`, `Creature:addHealth`, `Creature:addMana`, `Creature:say`, `Creature:addCondition`, `Creature:removeCondition`, `Creature:moveCreature`, `Creature:isCreature`, `Creature:isPlayer`, `Creature:isMonster`, `Creature:isNpc`, `Creature:remove`, `Player:getLevel`, `Player:getExperience`, `Player:getMagicLevel`, `Player:getManaSpent`, `Player:getFood`, `Player:getAccess`, `Player:getGhostAccess`, `Player:getSkillLevel`, `Player:getSkillTries`, `revertItem`, `removeRemains`, `revertCask`, `containsId`, `onDestroyItem`, `onUseRope`, `onUseShovel`, `onUsePick`, `onUseMachete`, `onUseCrowbar`, `onUseSpoon`, `onUseScythe`, `onUseKitchenKnife`, `canJoin`, `onSpeak`, `onLogin`, `Creature:onChangeOutfit`, `Creature:onAreaCombat`, `Creature:onTargetCombat`, `Monster:onSpawn`, `Party:onJoin`, `Party:onLeave`, `Party:onDisband`, `Party:onShareExperience`, `Player:onLook`, `Player:onLookInBattleList`, `Player:onLookInTrade`, `Player:onLookInShop`, `Player:onMoveItem`, `Player:onMoveCreature`, `Player:onTurn`, `Player:onTradeRequest`, `Player:onTradeAccept`, `useStamina`, `Player:onGainExperience`, `Player:onLoseExperience`, `Player:onGainSkillTries`, `doSecondsFormat`, `getPlayerByName`, `isPlayer`, `doPlayerSave`, `getResults`, `doQuery`, `doCreateItemEx`, `onThink`, `onRecord`, `serverSave`, `secondServerSaveWarning`, `firstServerSaveWarning`, `onTime`, `onStartup`, `buyMarks`, `ShowModal`, `CreatureIndex`, `ItemIndex`, `pushThing`, `doCombat`, `isCreature`, `isMonster`, `isSummon`, `isNpc`, `isItem`, `isContainer`, `getCreatureName`, `getCreatureHealth`, `getCreatureMaxHealth`, `insertIndex`, `indexToStr`, `serializeTable`, `table.copy`, `unserializeTable`, `Item:setSpecialAttribute`, `Item:getSpecialAttribute`, `Player:setSpecialStorage`, `Player:getSpecialStorage`, `Player:loadSpecialStorage`, `Player:saveSpecialStorage`.