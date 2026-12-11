# MycoBridge is a bridge mod still under construction
> I've decided to start a creating a guild-specific mod for us which I'm currently working on. The mod uses a discord bot as a "handler" called Sporax.

### Notice:
> This is a really early version. You might see fabric tamplate's text in some source files if you look close enough... Oops I didn't replace everything yet, mod is actively being worked on.

## How it works: 
- **Account checks:** To make a long story short, the mod check your Minecraft account's username and the Wynncraft player databases. That way it checks the guild you are on in-game and if you are currently in MycoRealm it does let you use it. `If you do not consent to those checks, do not use it`
- **Bridge Bot ( @Sporax#8120 ):** "__Sporax__" does all the background work ( sending discord channel data to your client, handling messages with **WebHooks** and account linking )
- **GUI:** Puts all of it together in a gui you can open with `/discord` or `/dc`. Categories, read-only chats and more with **MARKDOWN [MD]** support. `All of the GUI changes are handled server-side so any channel sorting changes will be synced on all versions of the mod as long as it's connected to the correct hosting server domain I use`
- **Chat:** #⌯⌲・general-chat is displayed by default on the in-game chat as `^\[Discord` chats ( which you can use in wynntils chat filters, no specific chat type identifier yet ). 

## License

All Rights Reserved, Check LICENSE
