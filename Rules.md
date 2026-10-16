**English** · [Français](Règles)

# Rules

Default values in brackets; the GM can change them (see [Settings and rights](Settings-and-Rights)).

## SRs

- **2 SRs per week** in total (1 to 10), on any item from any raid. No raid has to be created: items are learned when they drop, and anyone can add one.
- **Double SR**: both SRs on the same item (allowed by default). It doubles the points you earn on it.
- SRs are placed **again every week**. They can change until the week is **locked** (first item of the week, or an officer). After the lock, everyone sees who reserved what.

## Roll categories

The range of the roll gives the category. Priority is strict: a better category always wins, whatever the numbers.

| Priority | Category | Roll | Total |
|---|---|---|---|
| 1 | **SR** | `/roll 110` | roll + your points on the item |
| 2 | **+1** (main spec) | `/roll 100` | roll |
| 3 | **+1 looted** (main spec, already won in +1) | `/roll 100` | roll |
| 4 | **+2** (off spec) | `/roll 50` | roll |
| 5 | **Transmog** | `/roll 20` | roll |

- An SR roll needs a valid SR on the item. Otherwise it is refused (“no SR on it”, or “already won this week”).
- **+1 looted**: from your first win in **+1** during the week (or the session, GM setting). Wins in SR, +2, Transmog or free roll don't count. A `/roll 100` then counts as +1 looted. The items of one boss are handed out one after the other: whoever wins item 1 in +1 is already +1 looted on item 2.
- **Only your first valid roll counts.** A second roll is refused.
- **Ties**: the tied players roll again, in their category only.
- **Several copies**: if N copies drop, the N best win.
- Rolls must be made by guild members present in the raid (except for a free roll, open to everyone).

## Points

- Points are **per player and per item**.
- You **roll with the points you already have** (0 the first time the item drops).
- **Once the item has been rolled**, everyone who reserved it, was in the raid and **didn't get it** earns **+10 per SR** on it (+20 with a double SR).
- The **winner earns nothing**. If they won **with an SR**, their points on that item go back to **0**.
- Players who click **Pass** in their roll window earn nothing. Absent players earn nothing.
- A drop credits once, even with several copies or a leftover free roll.
- **Changing items** keeps your points in reserve: reserve the item again later and they come back.

Example: you double-SR an item and lose it four weeks in a row: 4 × 20 = 80 points. The fifth time you roll 40: your total is 120.

## An item won uses up your SR

If several bosses can drop the same item, you can only win it once with your SR in a week:

- As soon as you win the item (in SR, +1, +2, Transmog or free roll), your SRs on it are **used up** until the end of the week, double SR included.
- When it drops again, you earn no points on it, your `/roll 110` is refused (“already won this week”) and your roll window no longer offers SR. You can still roll +1, +2 or Transmog.
- An item sent to the guild bank or to disenchant uses up nothing.
- Cancelling the win gives the SR back. Next week, you can reserve it again.

## Nobody wants it

The loot master chooses: **free roll** (`/roll 100`, open to the whole raid, pickups included), **guild bank** or **disenchant** (handed to the session's disenchanter). Free-roll and bank wins don't make you +1 looted.

## The loot master has the last word

A left click on a roll picks that player instead of the ranking. The attribution is recorded as the distributor's choice, and everyone can see it in the history.
