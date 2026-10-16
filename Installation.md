**English** · [Français](Installer)

# Installation

CorpSR runs on the World of Warcraft Classic **“Forever”** client (Interface 16001). It needs no other addon. [CorpUI](https://github.com/Cerynna/CorpUI) is optional: when it is installed, CorpSR also adds a page to `/corp`.

## With Wago

1. Install the [Wago app](https://addons.wago.io/app).
2. Search for **CorpSR**, or open [addons.wago.io/addons/corpsr](https://addons.wago.io/addons/corpsr).
3. Install it, then start the game. The Wago app keeps it up to date.

## By hand

1. Download the zip of the latest version from [Wago](https://addons.wago.io/addons/corpsr/versions) or from [GitHub releases](https://github.com/Cerynna/CorpSR/releases).
2. Open the zip: it contains a `CorpSR` folder.
3. Put that folder in `Interface\AddOns` inside your WoW Classic folder. You should end up with `Interface\AddOns\CorpSR\CorpSR.toc`.
4. Restart the game (a `/reload` is not enough the first time).

## Updating

- Replace the `CorpSR` folder with the new one, then `/reload`. A full restart is only needed when a version adds new files; the changelog says so.
- When a guild member runs a newer version than yours, CorpSR tells you in the chat.
- Your data is kept: it is saved in `WTF\Account\<account>\SavedVariables\CorpSR.lua`, and the guild gives you anything you missed.

## Checking it works

- A CorpSR button appears around the minimap. Left click opens CorpSR.
- `/csr` opens or closes the window.
- In the **Guild & Communities** window, a CorpSR tab appears on the right edge when your guild is selected.

Next: [Getting started](Getting-Started).
