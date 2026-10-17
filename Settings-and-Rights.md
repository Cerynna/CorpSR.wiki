**English** · [Français](Réglages-et-droits)

# Settings and rights

Everyone can open the **Settings** tab and see the values; **only the GM** changes them. The GM always has every right.

![Settings](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Reglages.png)

## Values

| Setting | Default | Notes |
|---|---|---|
| Points per SR | 10 | earned on an item you reserved and didn't get |
| SR per week | 2 | 1 to 10; My SR shows one slot per SR |
| Double SR | yes | both SRs on the same item |
| “Already looted” lasts | the week | or the session: how long a +1 win makes you +1 looted |
| SR roll | `/roll 110` | |
| +1 / +1 looted roll | `/roll 100` | |
| +2 roll | `/roll 50` | |
| Transmog roll | `/roll 20` | |

- **−** and **+** change a value by one, **Shift** by 10. Two categories can't share the same range.
- Changes are local until you click **Publish**: they then reach the whole guild. **Cancel changes** drops them.

## Rights by rank

One column per right, one line per guild rank. Click a box to give or take a right, then **Publish**. Hover a column header for its description.

| Right | Allows |
|---|---|
| **Session** | open, lock, close, reopen, rename or delete a session; record the SRs of a player (pickup or member) who whispers `!SR` |
| **Loot** | start an item, read the rolls, validate the winner, send it to the bank or to disenchant |
| **Fix points** | correct a player's points on an item, with a required reason |
| **Cancel** | cancel an entry of the history, with a required reason |
| **Items** | remove an item from the known items (anyone can add one) |

Reserving your own SRs needs no right. Rights are checked with the rank the author had when the entry was written.

## Known items (Items tab)

![Known items](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Raids.png)

- Every item the guild can reserve, with its origin (the raid instance where it was seen, or “Added by hand”).
- Items are learned when they drop (open loot, group loot rolls). Anyone can add one by dropping it or typing its number, here or in My SR.
- **Right click** an item (Items right) to remove it. Points on it stay.

## Reset everything

**Reset everything** (GM only, type `RESET` to confirm) starts over for the whole guild: points, SRs, sessions, history, items, settings and rights. Online members erase at once, the others when they log in. Any entry written before the reset is then refused everywhere. **It cannot be undone.**
