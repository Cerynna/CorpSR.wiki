**English** · [Français](Synchro-et-données)

# Sync and data

## A shared history

All CorpSR data is a **history of entries**: an SR placed, a session opened, an item given, a correction, a cancellation, the GM's settings… Nothing is ever erased. Points, SRs and attributions are **recalculated by replaying the history** in a fixed order, so every member gets exactly the same result, whatever order the entries arrived in.

## How it travels

- Only through the **guild addon channel**, plus whispers between guild members to catch up. No website, no server, nothing leaves the game.
- Each entry is sent by its author when it is written. The game itself tells who sent it, so nobody can write in someone else's name.
- At login, each member sends a short summary. Two members who differ compare their weeks and send each other what is missing.
- **Every member keeps a full copy.** Any online member can give you what you missed: an absent officer never loses anything.
- `/csr sync` asks the guild for the latest data right away.

## Saved where

- `WTF\Account\<account>\SavedVariables\CorpSR.lua`, shared by the characters of the account, stored per guild.
- Old weeks are summarized so the saved file stays small.

## Rights and trust

- Rights are checked when the history is replayed, with the rank the author had at that moment. An entry written without the right stays visible but is refused.
- The GM's **Reset everything** is an entry too: everything older is ignored, by everyone.

## The demo is separate

The demo mode uses its own simulated history. Nothing is sent to the guild, and quitting the demo brings your real data back untouched.

## Versions

When a guild member runs a newer CorpSR than yours, you are told in the chat. Keep everyone on the same version for the best results: a newer version may understand entries that an older one doesn't.
