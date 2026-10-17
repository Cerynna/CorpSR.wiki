**English** · [Français](Officiers)

# Running a raid session

For officers with the **Session** right and the loot master with the **Loot** right (see [Settings and rights](Settings-and-Rights)). Nothing starts by itself: every step is a click, so that every announcement reaches the raid chat.

## 1. Open a session

**Session** tab → **New session**. One session can cover several raids in the same night.

![Session](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Session.png)

- On the left, the sessions (newest first). On the right, for the selected one: who opened it, its state, the week's SRs (other people's only after the lock), who has CorpSR, and the points earned during the session.
- **Lock**: freezes everyone's SRs for the week (confirmation asked). Starting the first item does it for you.
- **Close** at the end of the night. A closed session can be **reopened**, **renamed** or **deleted**. Deleting cancels its attributions and gives the points back (it needs the Cancel right if there are attributions) and can be undone from the history.
- The member list is informational: right click marks someone present or absent, **Add newcomers** marks the guild members of your group who aren't yet. Points don't depend on it: they go to whoever is in the raid when the item is rolled.

## 2. Loot the boss

The master looter (or the raid leader with group loot) loots the boss: the **loot window** opens by itself when the loot holds something worth it. You can also open it with `/csr attrib`, a right click on the minimap button or the **Loot** tab.

The recommended way: the master looter takes **all** the boss loot in their bags, then hands it out item by item. **Alt + left click** an item in your bags (game bags or CorpUI bags) puts it in the loot window; the window opens if it was closed.

![Loot window](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Attribution.png)

## 3. Start an item

- **Pick the item**: click one of the loot icons (top right), drop an item from your bags on the item box, or type its number. `×1`: number of copies (left click +1, right click −1).
- **Roll time**: the field at the top, in seconds (5 to 120, 15 by default). It applies to every item and to the one running; raiders' bars follow it.
- **Start**: your click announces the item in raid chat (`/rw` if you lead or assist, `/ra` otherwise, `/p` in a group), with the ranges and the time, then starts the roll.
- The first item of the week locks the SRs.

## 4. Read the rolls

- Guild members and pickups (PUGs) roll with exactly the same rules: a pickup who reserved the item by whispering `!SR` rolls SR with their points.
- Rolls come in live, read from the chat. They are ranked by category (SR > +1 > +1 looted > +2 > Transmog), then by total. The SR total is roll + points.
- Refused rolls show their reason: wrong range, no SR on it, already won this week, not in the raid, too late, second roll…
- Players who click **Pass** show as “pass”.
- **Left click** a roll: that player becomes the winner instead of the ranking (click again to undo). It is recorded as the distributor's choice.
- **Right click** a roll: removes it.
- Chat could not be read? Enter a roll by hand at the bottom: player, category, value, **Enter**.
- When time is up, the window says “time is up: validate by hand”.

## 5. Validate

- **Validate**: your click announces the winner(s) in raid chat and records the attribution. If N copies dropped, the N best win.
- **Reroll ties**: on a tie, your click announces it and only the tied players roll again, in their category.
- **Announce**: sends the current text again.
- **Nobody**: nobody wants it. Then choose **Guild bank** or **Disenchant**.
- **Cancel**: stops the item without giving it.
- Raiders with CorpSR also see the winner in their chat.

## 6. Hand the items over

Each validated item is remembered in the **To hand over** tab of the loot window (saved between sessions).

![To hand over](https://raw.githubusercontent.com/Cerynna/CorpSR/main/docs/images/en/Remise.png)

- CorpSR immediately tries to **open a trade** with the winner. When the trade opens, the item is put in it by itself; it is marked handed over when the trade completes.
- Trade impossible (too far, in combat, a trade already open…)? A **Whisper …** button is ready: your click sends it. A winner with CorpSR is also warned at once.
- **Disenchanter**: choose the raid member who disenchants for the session. Items sent to **Disenchant** are handed to them the same way.
- Buttons: **Trade**, **Handed over**, **Remove**, **Clear handed over**.

## Good to know

- The game forbids addons to write in chat or whisper on their own: announcements and whispers are buttons, your click sends the text. These buttons are hidden during combat.
- A mistake? Every attribution can be cancelled from the **History** tab (Cancel right), with a reason. See [Points and history](Points-and-History).
