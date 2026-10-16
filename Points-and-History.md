**English** · [Français](Points-et-historique)

# Points and history

## The Points tab

![Points](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Points.png)

- Everyone's points, one line per player and item.
- Filter by raid, search by player or item, sort by clicking a column header (a second click reverses the order). Your own lines stand out.
- **current**: the item is in the player's SRs this week. **reserve**: points kept from earlier weeks.
- **Right click** a line (Fix points right): correct the points, up or down, with a **required reason**. The correction is written to the history.

## The History tab

![History](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Historique.png)

- Every entry, newest first: date, author, what was done and its state (cancelled, or refused and why).
- Filters: type, week, search (player, item, reason). The tooltip of a line shows its effect on points.
- **Right click** a line (Cancel right): cancel it, with a **required reason**. Points, SRs and attributions are recalculated as if it had never happened. **Cancelling a cancellation** restores the entry.
- Nothing is ever erased: a mistake is fixed by a new entry (correction or cancellation), so the history stays complete.

## Why an entry can be refused

Every member replays the same history and gets the same result. An entry that breaks a rule is kept but marked refused, with its reason:

| Reason | Meaning |
|---|---|
| no right | its author's rank didn't have the right at that time |
| after the lock | SR changed after the week was locked |
| too many SR / double SR not allowed | the GM's limits |
| session closed / unknown session | the session was closed or deleted |
| entry not found | cancels something that doesn't exist |

## Corrections in practice

- A forgotten bonus, a player who was there but not credited: **Points** tab, right click, `+10` with the reason.
- A wrong winner: **History** tab, right click the attribution, cancel it with the reason, then give the item again from the loot window.
- A whole session to undo: **Session** tab, **Delete** (cancels its attributions and gives their points back; undoable from the history).
