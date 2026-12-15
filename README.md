# 🎄 Secret Santa 2026

A one-file slot machine (`secret-santa.html`) that shows each family member who their secret recipient is.

## The game

1. **Draw (now):** Each person rolls the machine privately to get a recipient.
2. **December:** Do nice, kind things for your recipient without letting them find out it's you.
3. **Christmas Day:** Tell your recipient you were their Secret Santa and give them a special present.

## Rules the app follows

- **Players:** B, Young-Mi, Hana, Haru.
- **No drawing yourself.** Your own name never shows up on your reel.
- **Recipients can be shared.** Each roll is a separate random pick, so two or more people can get the same recipient, and someone might get no one.
- **One roll per person.** After you roll, your name shows "✓ Rolled," and you can't roll again.

## How to roll

1. Open `secret-santa.html` and tap your name. Names that still need a turn show a gold **Needs to roll** tag.
2. Make sure nobody else can see the screen, then tap **I'm ready. Spin!**
3. Press **STOP** (or the spacebar), and the reel slows down and lands on your recipient.
4. Tap **Got it. Hide this** before you hand the device to the next person.

**Forgot your person?** Tap your name again, then **Show my person**. The app shows your saved result and doesn't roll again.

## Tips

- **Same device, same browser.** Results are saved in that browser's localStorage, so they're only on that device. Use one family laptop all month.
- **No private or incognito windows.** They erase results when you close them, and so does clearing your browser data.
- **Keep the file where it is.** Moving or renaming it can make the app forget who has rolled.
- **Peeking is on the honor system.** Anyone can tap another person's name and see their result, so only check your own.
- **Starting over:** **Start over** at the bottom of the home screen erases every roll. You have to tap it twice. Don't use it once December has started.
- **Everyone gets exactly one Secret Santa (optional):** in the script, set `ALLOW_SHARED_RECIPIENTS = false`, then tap **Start over**.
- **Changing the players:** edit the `FAMILY` list at the top of the script.
