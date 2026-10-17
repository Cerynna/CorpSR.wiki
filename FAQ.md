**English** · [Français](Questions-fréquentes)

# FAQ

**Why do I have to click to announce? Can't CorpSR post in raid chat by itself?**
No. On this client, the game forbids addons to write in chat or to whisper on their own. CorpSR prepares the text and puts it on a button: your click sends it, exactly as if you had typed it. That's why there is no automatic mode.

**The announce or whisper buttons disappeared.**
They are hidden during combat (the game doesn't allow touching them then). They come back when combat ends.

**Can pickups (PUGs) reserve without the addon?**
Yes: that is what `!SR` is for. They whisper `!SR [item] [item]` to an officer with the Session right, and then follow exactly the same rules as guild members (points, every roll type).

**My `!SR` whisper wasn't taken into account.**
In instances, the text of whispers may be hidden from addons. Send it before going in. Also check that the officer has the Session right and that the week isn't locked yet.

**My `/roll 110` was refused.**
The loot window shows why: no SR on that item, already won this week, not in the raid, wrong range, second roll, or too late (more than 2 seconds after the end).

**I can't change my SRs any more.**
The week is locked (first item of the week, or an officer locked it). SRs open again with the weekly reset.

**I don't have the points I expected.**
Points come **after** the roll, only to those who reserved the item, were in the raid and didn't get it. Clicking Pass, being absent or winning the item earns nothing. The History tab shows every change of points (tooltip of each line). An officer with the Fix points right can correct it.

**An item is missing from the list.**
Drop it from your bags on **+ Item** in My SR, or type its item number. It is added for the whole guild.

**The loot window didn't open when the boss was looted.**
It opens for the master looter (or the raid leader with group loot) when they have the Loot right and the loot holds an epic, a known item or a reserved one. Otherwise: `/csr attrib`, or a right click on the minimap button.

**Two officers see different points.**
Wait a moment or type `/csr sync`: the guild catches up. Check that both run the same version.

**Where did the minimap button go?**
`/csr minimap` shows it again.

**Can I try everything without bothering my guild?**
Yes: `/csr demo`. Nothing is sent to the guild.

Something else? Open an [issue on GitHub](https://github.com/Cerynna/CorpSR/issues).
