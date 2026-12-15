# MycoBridge

A Fabric client mod for the **MycoRealm [MYCR]** guild on Wynncraft. It connects your game to the guild's Discord server, so you can read and chat in Discord channels, see pictures and get notifications without leaving Minecraft.

> **Still in active development.** Expect changes, and please report bugs in the guild Discord.

---

## Requirements

- Minecraft **1.21.11**
- [Fabric Loader](https://fabricmc.net/use/)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- A MycoRealm Discord account, linked to your Minecraft account (see **Getting started**)

## Getting started

1. Put the MycoBridge jar (and Fabric API) in your `mods` folder and start the game.
2. In Discord, ask the bot for a link code, then type `/dc link <code>` in game.
3. Type `/dc` to open the Discord window.

---

## Features

### Discord in game
- **Discord window:** browse channels, categories and forum posts, read history and send messages, all from in game.
- **Favourite channels:** pin the ones you use most. A right-click menu on each channel has more options.
- **Guild chat relay:** your guild chat is relayed to Discord and Discord replies show up in game. You can turn it off any time.
- **Discord formatting:** bold, italics, code, spoilers, mentions and clickable links all show properly.

### Pictures
- Pictures and GIFs from Discord show as previews in chat and in the Discord window.
- Click a preview to open it full size.
- GIFs can be animated or still.

### Badges and the mushroom
- Other mod users get a **mushroom** next to their name in chat, in the tab list and above their heads, so you can see who's on the bridge.
- A **green mushroom** means that player is relaying guild chat right now.
- Each theme comes with its own badge, so others see the one you picked.

### Themes
- Built-in themes: **Default**, **Craftsmas**, **Grayscale** and **Sporax**.
- **Make your own in game:** draw each texture pixel by pixel over a faded guide of the original. There are pen, fill, line, shapes, dither, shading, mirror, select/copy/paste, a colour picker and a **glow** tool for underglows. Standard shortcuts work (Ctrl+Z, Ctrl+C, Ctrl+V…).
- Add your own picture as the chat background. It's darkened so text stays readable.
- **Colour grade** a whole theme or a single texture: hue, saturation, brightness, contrast and tint.
- Right-click a theme card to use, edit, colour grade, duplicate or delete it. Built-in themes can't be edited, but you can duplicate one and edit the copy.
- Advanced: import a full texture atlas made from the templates in `docs/textures`.

### Notifications
- Get a ping when someone mentions you, for announcements and when a mod update comes out.
- Turn notifications on or off for each channel or category.

### Updates
- The mod checks for new versions and can update itself. Every update is signed and checked before it's installed.
- Read what changed in each version with `/md changelog`.

---

## Commands

| Command | What it does |
|---|---|
| `/dc` (or `/discord`) | Open the Discord window |
| `/dc <message>` | Send a message to the bridge channel |
| `/dc link <code>` | Link your Discord account using the code from the bot |
| `/dc nick <nickname>` | Set your nickname on the bridge |
| `/dc relay [on\|off]` | Turn guild chat relaying on or off (no argument toggles it) |
| `/dc relay learn <message>` | Teach the mod what your guild chat looks like, by pasting a guild chat line |
| `/dc help` / `/md help` | List every command (click one to type it) |
| `/md update` | Install the latest update |
| `/md update check` | Check whether an update is out |
| `/md changelog` | Read what changed in each version |

In guild chat, type `relay opt out` to keep your messages off Discord, or `relay opt in` to allow them again.

`/dc` commands only work once your account has been verified with the bridge. `/md` commands work for everyone.

---

## Privacy and how it works

- MycoBridge talks to **Sporax**, the guild's bot, over a secure WebSocket connection. Your game never logs into Discord, and the mod never sees a Discord token.
- **Guild chat relay** sends only guild chat messages, and only while relaying is on. Anyone can opt out with `/dc relay off` or `relay opt out`.
- **Pictures** load straight from Discord's media servers (or Tenor/Giphy for GIFs), falling back to the bot if that fails. Those sites therefore see your IP address, just like opening the picture in a browser would. To always go through the bot instead, set `imagesFromWeb` to `false`.
- **Updates** are downloaded from this GitHub repository and checked against a signature before they're installed.
- The mod keeps everything it saves in a `mycobridge` folder in your game folder: settings, favourite channels and your themes.

---

## Configuration

Most settings are in the game: open the Discord window with `/dc` and use the settings and themes screens. Everything is also saved in:

```
.minecraft/mycobridge/config/mycobridge.json
```

Some useful options:

| Option | Default | What it does |
|---|---|---|
| `relayGuildChat` | `true` | Relay your guild chat to Discord |
| `showImages` | `true` | Show picture previews |
| `animateGifs` | `true` | Play GIFs instead of showing them still |
| `imagesFromWeb` | `true` | Load pictures straight from Discord, Tenor or Giphy (false = always through the bot) |
| `openLinks` | `true` | Let links in messages be clicked |
| `showUserIcons` | `true` | Show the mushroom and badges next to other mod users |
| `chatBadge` | `true` | Show your theme's badge in chat |
| `notifyMentions` | `true` | Notify you when you're mentioned |
| `notifyAnnouncements` | `true` | Notify you about announcements |
| `notifyUpdates` | `true` | Notify you when a mod update is out |
| `checkForUpdates` | `true` | Check for new versions on startup |
| `idleMinutes` | `10` | Minutes of inactivity before you show as idle |

Your own themes are in `.minecraft/mycobridge/themes/`. You can also open that folder from a theme's right-click menu.

---

## Disclaimer

MycoBridge is a fan-made mod for the MycoRealm guild. It is not affiliated with or endorsed by Wynncraft, Mojang, Microsoft or Discord. It only changes what you see on your own screen and doesn't automate gameplay, but check Wynncraft's rules yourself if you're unsure. Use it at your own risk.

## License

See [LICENSE](https://github.com/Batmanos1/mycobridge/blob/main/LICENSE).
