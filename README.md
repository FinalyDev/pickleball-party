# Pickleball Party

A sign-up and game-day site for a beginner-friendly pickleball social, hosted on GitHub Pages with Google sign-in.

**Format: rotating partners.** Everyone gets a new partner every game. Points go on a live leaderboard, and the 3 players with the most total points win 1st, 2nd and 3rd.

- **Players** sign in with Google and register (their name, an optional spouse or friend, their experience level, whether they need to borrow a paddle, and how many kids are coming). On their phone they get a bottom bar with **Event**, **My games** (their court, partner and results), **Now playing**, **Leaderboard** and **Rules**.
- **You (admin)** get pages no one else can see: registrations with emails, walk-ins, who's playing, building each round, score entry, and settings.

Security comes from Firebase rules, not from hiding pages: only your Gmail can change the event or read registrations.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site |
| `banner.jpg`, `banner-thumb.jpg` | The party banner, pinned as the first photo |
| `firebase-config.js` | Settings for the `pickleball-party-dd624` Firebase project (already filled in) |

## Firebase (done)

Project `pickleball-party-dd624` is set up: Google sign-in is on, `finalydev.github.io` is an authorized domain, the Firestore database exists, and the security rules are published with your Gmail as the only admin. To change the admin email later: Firebase console → Firestore Database → Rules, edit the email in `isAdmin()`, and Publish.

## Before the day

1. Open the site and **sign in with your admin Gmail**. You'll see the Admin badge and the organizer tabs.
2. In **Setup**, add a **Shared photo album link** (a Google Photos or iCloud shared album) if you want one. It shows as a Photos button on the Event page and Leaderboard. Fill in the date (the Event page then shows a countdown), time, location, address and parking directions (used for the Google and Apple Maps buttons), and the notes for players (for example, "Pizza provided"). Leave **Registration open** on.
3. Copy the site link and send it to everyone. They tap **Sign in with Google to register**. The **Rules** page is open to everyone, so beginners can read it ahead of time.
4. Check **Players** as people sign up. The **Paddles to bring** count tells you how many loaners to pack, and each player's level (New, Some, Regular) can be changed there. Add walk-ins there too. Everyone sees a **Who's coming** list on the Event page with names only (no emails). New sign-ups show up there while you have the site open, so open it now and then. Put couples on one line with a plus sign (`Eddie + Jess`) so they aren't paired as partners.

## On the day

1. In **Players**, untick **Playing** for anyone who isn't there yet. Tick them back in when they arrive.
2. In **Setup**, turn on **Show courts, partners and leaderboard to everyone**.
3. On **Play**, tap **Start round 1**. Everyone's phone shows their court and partner.
   - Need a change before a game starts? Tap two names to swap them, or tap **Reshuffle**.
4. Enter each score as games finish, or let players do it: they send their score from **My games**, the **Play** tab shows a red badge, and you tap **Approve** (or **Dismiss**). Turn this off in Setup if you'd rather enter every score yourself. When all are in, tap **Start round 2**, and so on.
5. After the last round (7 by default), tap **Finish and announce top 3**. You can also finish early after any round, or tap **Play another round** if there's time.
6. The Leaderboard shows the top 3 with their prizes (set them in **Setup → Prizes**). Tap **Undo finish** on Play if you need to keep going.

## Continuous play (on by default)

Tap **Start round 1** once to fill every court. After that, each time you enter or approve a score, that court gets its next game right away.

- Whoever has waited longest plays next. Players you add mid-event haven't played yet, so they go to the front of the line and then rotate like everyone else.
- If a new game would repeat partners, or the same four have already played twice in a row, the court waits for another court to finish so people can mix. **Make the next game** starts it anyway.
- **Remove game** shuffles the next one: players are drawn mostly at random and the removed line-up is avoided. Anyone who hasn't played yet still goes first.
- **Games per player** (Setup → Format) is the stopping point, so fast courts don't rack up extra points.
- Untick **Make each court's next game as soon as its score is in** in Setup → Format to go back to full rounds.

## How the rounds are built

- Nobody gets the same partner twice until it can't be avoided, and repeat opponents are kept low.
- Games are balanced using each player's win rate so far. Before anyone has played, the experience level they picked at sign-up does the balancing, and it matters less as results come in.
- **Helpers:** at sign-up, people can choose to come and help with the kids instead of playing (for a couple: both, just one, or neither play). Helpers show as "helping" on the Who's coming list and are never put on a court. You can still tick them in on **Players** if they change their mind.
- **Kids' zone watchers:** with **Players sitting out watch the kids' zone** on, set **At least this many sit out each round** (0 by default, since helpers can cover the kids) in Setup → Format. The site leaves enough people off the courts every round, even with exactly 12 or 16 players, and Format shows how many games each person gets. For only 2 courts at a time, set **Courts** to 2.
- With uneven numbers, the extra players **sit out in turns**: never twice in a row, and everyone sits about the same number of times. With **Players sitting out watch the kids' zone** on (in Setup), they're shown as watching the kids.
- 16 players fills 4 courts, 12 fills 3. With 13–15, 1–3 people sit out each round.
- The leaderboard ranks by total points scored, then wins, then point difference. With 13–15 players, some people sit out one more round than others, which costs them a game's worth of points.

## Photos

- The **Photos** tab lets anyone signed up for the party (and you) tap **Take a photo**. The picture goes straight into a shared gallery, with no separate upload step. **Add from your phone** adds pictures already on their phone.
- The party banner (`banner.jpg`) is always pinned as the first photo. Nobody can delete it; to change it, replace `banner.jpg` and `banner-thumb.jpg` in this repo.
- Only you and people signed up for the party can see the photos. People can delete their own, and you can delete any.
- Photos are shrunk on the phone before they're saved, so they stay within Firebase's free plan. Turn the tab off anytime with **Photos tab** in Setup.

## Good to know

- Players can edit or cancel their own registration anytime, even after you close registration.
- On **Players**, tap **Edit** under anyone's name to change their name, their spouse or friend's name or their note. Players who share a name get a red **Same name** tag so you know to rename one (for example, "Sam L."). For walk-ins, tap ✎ on their row to change their name, who they came with, their food, or a private note.
- **Setup → Backup** exports everything as a file anytime. **Clear all rounds** wipes the games but keeps players and settings, which is handy after a practice run.
