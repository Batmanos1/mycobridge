# MycoBridge

A Fabric client mod for the **MycoRealm [MYCR]** guild on Wynncraft. It shows the guild's Discord channels
in-game and, if you choose, relays guild chat to Discord. The mod talks to our bot, **Sporax**, which does
the Discord side.

> Still in active development, some source files may still contain Fabric template text.

## Requirements
- Minecraft **1.21.11**, Fabric Loader, Fabric API
- Membership of MycoRealm [MYCR]. The mod does nothing for anyone else.

## Features
- Discord channels in a GUI (`/dc` or `/discord`): folders, read-only channels, unread badges, live channel names
- Discord markdown, embeds (thumbnails, pictures, footers, dynamic times), clickable links and picture previews
- Guild chat relay to Discord with each sender's real Minecraft name and skin head, switchable any time
- Selectable texture styles and a one-piece window frame
- Signed auto-updates from GitHub releases (off / notify / install)

## Commands
| Command | What it does |
|---|---|
| `/dc` or `/discord` | Open the window |
| `/dc <message>` | Send to the bridge channel |
| `/dc link <code>` | Link your Discord account (code from Sporax's `/link`) |
| `/dc nick <name>` | Set a nickname (`off` removes it) |
| `/dc relay [on\|off]` | Toggle guild chat relay |
| `/dc relay learn <message>` | Set up your guild chat pattern from a line you sent |
| `/dc update [check]` | Install or check for updates |

## Privacy and how it works
- **Account check:** on connect the mod proves your Minecraft username to Sporax using Mojang's normal
  session login (no password or token is shared). Sporax then checks the public Wynncraft API to see whether
  you are in MycoRealm [MYCR]. **If you do not agree to this check, do not use the mod.**
- **What is sent:** your username, text you type with `/dc` or in the window, and, only while the relay is on,
  guild chat lines you see (sender name and message). Nothing else is collected.
- **Relay rules:** it only reads chat your game already shows, never sends anything into Wynncraft chat, and
  reports only while you are actively playing. At most two players report at a time.
- **Pictures:** your game never contacts Discord. Sporax fetches small previews and passes them on.
- **Server side:** channel lists, folders and permissions are controlled by Sporax, so changes apply to every
  version of the mod that connects to the right server.
- **Chat echo:** the bridge channel appears in your chat as `[Discord] name: message` (usable in Wynntils chat
  filters with `^\[Discord`). Configurable with `echoToChat`.

## Configuration
`config/mycobridge.json`. Notable options: `relayGuildChat`, `idleMinutes`, `showImages`, `openLinks`,
`style`, `checkForUpdates`.

## Disclaimer
MycoBridge is a community guild tool. It is not affiliated with or endorsed by Wynncraft, Mojang, Microsoft
or Discord.

## License
All Rights Reserved. See [LICENSE](https://github.com/Batmanos1/mycobridge/blob/main/LICENSE).
