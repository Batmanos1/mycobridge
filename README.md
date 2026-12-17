# MycoBridge

> Your Wynncraft guild's Discord, inside the game. I made MycoBridge for my guild **MycoRealm [MYCR]**: it brings our Discord channels, guild ranks and badges into Minecraft, with windows you can restyle with your own themes.

**Minecraft 1.21.11 · Fabric · client-side only**

## What it does
- **Discord in the game:** open your guild's Discord with `/dc`. Read and write in its channels, see pictures and GIFs, get notifications, and pin your favourite channels. Messages support markdown.
- **Guild chat relay:** your Wynncraft guild chat is copied to the guild's Discord, and Discord's main chat shows up in your game chat. Anyone can keep their own messages off Discord by typing `relay opt out` in guild chat.
- **Ranks and badges:** your guild can make its own ranks and badges, with colours, effects and a description. They show in guild chat and under nametags. Hover over one to see what it means.
- **Themes:** change how every MycoBridge window looks. Pick a preset, draw your own with the built-in theme maker, or get one from the theme catalogue that every player shares. Your theme's badge shows next to your name for other MycoBridge players.
- **Guild editor:** the guild owner manages ranks, Discord channel access and who may help, all from the game.
- **Updates:** new versions are signed, so the mod checks each download is genuine before installing it. You can read what changed in each version with `/mb changelog`.

Open the menu with `/mb` to get started. Everything is also explained in the in-game **Help** page.

## Who can use it
- **MycoRealm members** get everything: Discord, the relay, ranks and themes.
- **Everyone else** gets themes, the theme catalogue and a profile, and shows as a **Visitor** to other MycoBridge players.
- **Any guild running its own bot** is coming in the next update.

## Installing
1. Install [Fabric Loader](https://fabricmc.net/use/) for Minecraft **1.21.11**.
2. Put [Fabric API](https://modrinth.com/mod/fabric-api) and the MycoBridge jar in your `mods` folder.
3. Start the game and type `/mb`.

Download MycoBridge only from the [GitHub releases](https://github.com/Batmanos1/mycobridge/releases), Modrinth or CurseForge.

## Playing fair
MycoBridge follows Wynncraft's and Minecraft's rules:
- It **never** sends chat, commands or clicks to Wynncraft for you, and has no automation of any kind.
- It **never** changes anyone's Wynncraft guild rank. Those are only changed in Wynncraft's own `/guild manage` menu. MycoBridge only reads them.
- The relay only runs while you're actually playing, never from an idle or unattended game.

## What it checks and connects to
- **Your Minecraft account:** the bot asks Mojang to confirm it's really you when you connect, the same way servers do. Your password and login token never leave your game.
- **Wynncraft's public API:** used to find which guild you're in and your guild rank.
- **Sporax**, MycoRealm's Discord bot: handles the Discord channels, messages, ranks, account linking and the theme catalogue.
- **GitHub, Modrinth or CurseForge:** used to check for updates and to read changelogs.

If you don't agree to these checks, please don't use the mod.

## Commands
| Command | What it does |
|---|---|
| `/mb` | Open the menu |
| `/dc` | Open the Discord window |
| `/dc <message>` | Send a message to the guild's Discord chat |
| `/dc link <code>` | Link your Discord account (get the code with `/link` in Discord) |
| `/dc relay [on\|off]` | Turn the guild chat relay on or off |
| `/mb rank` | See your ranks (`/mb rank <player>` for someone else's) |
| `/mb ranks` | Open the guild editor |
| `/mb changelog` | Read what changed in each version |
| `/mb help` | List every command |

## Credits
- Made by **Batmanos1** (aka Gorjy) for **MycoRealm [MYCR]**.
- Thanks to everyone in the guild who tested it and reported bugs.

MycoBridge is a fan project. It isn't affiliated with or endorsed by Wynncraft, Mojang Studios, Microsoft or Discord.

## License
All Rights Reserved. You may download and use MycoBridge for free, but you may not change, re-upload or share it. Modpacks may include it if it's downloaded from Modrinth or CurseForge, or if they credit it properly. See [LICENSE](https://github.com/Batmanos1/mycobridge/blob/main/LICENCE) for the full terms.
