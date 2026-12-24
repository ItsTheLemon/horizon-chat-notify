# ChatNotify for Horizon

Plays a sound and highlights the message when your name or a word you pick comes up in chat.

This is an unofficial port of the Fabric mod **[ChatNotify](https://modrinth.com/mod/chatnotify)** by **TerminalMC** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-chat-notify/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/chatnotify> |
| Source code | <https://github.com/TerminalMC/ChatNotify> |

![Your name lights up in chat](screenshots/mention.jpg)

> **Multiplayer:** Automatic replies send chat messages for you. Some servers don't allow that. None are set up at the start.

## What it does

- **Your name is watched** from the start. Add your own words, patterns or message types.
- **Highlighting** in the colour and style you choose, for the word or the whole message.
- **Any sound** in the game, with volume and pitch.
- **More reactions**: automatic replies, titles, action bar text and toasts.
- **Exceptions** so a trigger stays quiet when it should.

## How to use it

Open **Options > Mods > ChatNotify > Config**. Or type `/chatnotify` in chat.

## Screenshots

All taken in game with this port.

| ![The notifications list](screenshots/options.jpg) |
| --- |
| The notifications list |

## Good to know

- Chat height can't go above 100%.
- Patterns use Rust's regular expressions, which have no look-around.
- Messages for the CommandKeys mod aren't sent.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `chatnotify-3.104.2-horizon.1.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-chat-notify/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-chat-notify`

## Credits and licence

- **ChatNotify** by TerminalMC, Apache-2.0. 
- **Cloth Config** by shedaniel ([LGPL-3.0](https://github.com/shedaniel/cloth-config)), ported along with it.
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **Apache-2.0**, the original's licence: [LICENSE.txt](LICENSE.txt). Bundled libraries keep their own: [LICENSE-cloth](LICENSE-cloth). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
