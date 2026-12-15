# 🎄 Secret Santa

A single-file slot machine (`secret-santa.html`) that shows each person who their secret recipient is. It has no dependencies and no server, and it works on GitHub Pages or any static host.

## The game

1. **Draw (now):** Each person rolls the machine privately to get a recipient.
2. **December:** Do nice, kind things for your recipient without letting them find out it's you.
3. **Christmas Day:** Tell your recipient you were their Secret Santa and give them a special present.

## Rules the app follows

- **One-to-one:** each person gives to exactly one person and gets exactly one Secret Santa, so nobody is left out.
- **No drawing yourself.** Your own name never shows up on your reel.
- **One roll per person.** After you roll, your name shows "✓ Rolled," and you can't roll again.

The pairings form one shuffled loop (A → B → C → D → A) that's set up before anyone rolls. That means the last person can never be left with only their own name. With three or more people, two people never draw each other.

## How to roll

1. Open the page and tap your name. Names that still need a turn show a gold **Needs to roll** tag.
2. Make sure nobody else can see the screen, then tap **I'm ready. Spin!**
3. Press **STOP** (or the spacebar), and the reel slows down and lands on your recipient.
4. Tap **Got it. Hide this** before you hand the device to the next person.

**Forgot your person?** Tap your name again, then **Show my person**. The app shows your saved result and doesn't roll again.

## Tips

- **Same device, same browser.** Results are saved in that browser's localStorage. Other devices and browsers start empty, so do all the rolling on one device.
- **No private or incognito windows.** They erase results when you close them, and so does clearing your browser data.
- **Peeking is on the honor system.** Anyone can tap another person's name and see their result, so only check your own.
- **Starting over:** **Start over** at the bottom of the home screen erases every roll and reshuffles the pairings. You have to tap it twice. Don't use it once December has started.

## Using it for your own group

Everything you need to change is in the `CONFIG` block at the top of the `<script>`:

```js
const CONFIG = {
  players: ["B", "Young-Mi", "Hana", "Haru"],
  allowSharedRecipients: false,
  title: "Secret Santa",
  year: 2026,
  kindnessPeriod: "all December",
  revealMoment: "on Christmas Day",
  storageKey: null,
};
```

| Setting | What it does |
| --- | --- |
| `players` | Everyone taking part. You need at least 2, and every name must be different (not counting capitalization). Any group size works. |
| `allowSharedRecipients` | `false` = one-to-one Secret Santa (recommended). `true` = each roll is a separate random pick, so several people can get the same recipient and someone may get no one. |
| `title`, `year` | Shown in the page heading, the slot machine, and the browser tab. |
| `kindnessPeriod`, `revealMoment` | Fill in the reveal message: "Do something nice for them **all December** … with a special present **on Christmas Day**!" |
| `storageKey` | Leave as `null`. The app makes a unique key from the names, year, and mode. Set your own only if you want a specific key name. |

**Good to know**
- **Changing the players or the mode starts a new draw**, and the old results are ignored. Finish editing before anyone rolls.
- **Several copies on one website are fine.** Two groups hosted on the same GitHub Pages account each get their own saved results, because their names give them different storage keys. Only a copy with the exact same names, year, and mode would share results.
- **Long names shrink to fit the reel.** Very long names are cut off with "…".
- **Big groups work.** The stop takes about 3 seconds whatever the size of the group, and the home screen scrolls if there are a lot of names.
- **If the setup has a problem** (fewer than 2 names, or a repeated name), the page shows a "Setup needed" message that explains what to fix.
