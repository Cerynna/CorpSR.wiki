**English** · [Français](Raideurs)

# For raiders

## Reserving your items (My SR)

![My SR](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/MesSR.png)

- At the top, **My SR** shows one slot per SR you are allowed this week (2 by default; the GM may allow up to 10), and the state of the week: open, or locked since when.
- The list shows every known item: its origin, how many SRs you put on it, your points on it, and **current** (in your SRs this week) or **reserve** (points kept from earlier weeks).
- **Click** an item to reserve it. **Click again** for a double SR (if the GM allows it). **Right click** to remove one SR. Clicking a slot at the top empties it.
- The raid list also gives each raid's **bosses** (when the raid comes from Dungeon Journal): pick a boss to see only its loot. Each row shows the boss, and the search also finds boss names.
- You don't see an item? Drop it from your bags on **+ Item**, or type its item number. It is added to the known items for the whole guild.
- Your SRs must be **placed again every week**. Your points stay.
- Once the week is **locked**, nobody can change their SRs until the weekly reset, and everyone can see who reserved what.

## When an item drops

When the loot master starts an item, your **roll window** opens (if you have CorpSR):

<p align="center"><img src="https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Raideur.png" width="450" alt="Roll window"></p>

- The item, **your points** on it and **your SRs** on it.
- One button per roll you may make: **SR 110** (only if you have a valid SR on it), **+1 100** (or **+1 looted** if you already won an item in +1), **+2 50**, **Transmog 20**. One click does the right `/roll` for you.
- **Pass**: tells the loot master you don't want it. You earn no points for that item.
- A bar shows the time left: green, then gold, then red in the last 5 seconds. A roll up to 2 seconds after the end still counts; later, it is refused as “too late”.
- **Only your first valid roll counts.** You can also type `/roll 110` (or 100, 50, 20) yourself.

Without CorpSR, just roll in chat: the loot master's CorpSR reads it.

## Your points

- You roll with the points you already have on the item (0 the first time).
- If you reserved the item, were in the raid and didn't get it, you earn **+10 per SR** on it (+20 with a double SR) once the item has been rolled.
- If you win it with your SR, your points on it go back to 0.
- If you change items, your points wait in reserve. Reserve that item again later and you get them back.

All the details: [Rules](Rules). Everyone's points: [Points and history](Points-and-History).

## Pickups and players without the addon: `!SR`

`!SR` is made for **pickups (PUGs)**: they reserve without installing anything, and then follow exactly the same rules as guild members (SRs, points, every roll type). A guild member without the addon can use it too.

Whisper an officer who has the Session right:

```
!SR [Item link 1] [Item link 2]
```

- Item links glued together or separated by spaces both work, and so do item numbers (`!SR 16800 16805`).
- `!SR` alone gives you back your SRs of the week.
- The officer's CorpSR records them with the same rules (number of SRs, double SR, lock) and prepares an answer, which the officer sends with a click.
- In instances, whispers may be hidden from addons: send your `!SR` **before** going in.
