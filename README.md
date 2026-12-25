# TRG Selection Program (web app)

The full TRG selection program as a single-page web app: 10-day roster strip, every day sheet, logs, progress charts and the course/test planner. It works offline after the first visit. Each person's log stays in their own browser on their own device.

## Put it on GitHub Pages

1. On GitHub, create a new repository, for example `trg-program`. GitHub Free hosts Pages sites from public repositories only. Pro and Team plans can host from private repositories, but the site itself is still public on the internet.
2. Click **Add file**, then **Upload files**. Drag in everything in this folder: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, `.nojekyll` and the `icons` folder. Commit to `main`. (`.nojekyll` is a hidden file; skip it if your computer hides it.)
3. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick `main` and `/ (root)`, then click **Save**.
4. Allow up to 10 minutes. The Pages settings then show your site address: `https://<your-username>.github.io/<repository>/`.

## Install it on a phone

- **iPhone:** open the address in Safari, tap **Share**, then **Add to Home Screen**. Open it from the Home Screen icon from then on. The Home Screen app and a Safari tab can keep separate logs, so stick to one.
- **Android:** open the address in Chrome, open the menu, then **Install app** or **Add to Home screen**.

## Your log

- Your log lives in your browser on your device. Other people using the same site never see it, and nothing syncs between devices.
- **Back it up:** Setup, Backup, **Export backup**. On iPhone, save the file to Files. To restore it or move to a new phone, use **Import backup** on the new device.
- Safari deletes saved data for websites not used for 7 days. Home Screen web apps keep their own count of days of use, and WebKit says it does not expect their data to be deleted. Export a backup at the end of each cycle anyway.
- Your own changes to sessions and finishers (**Options**, then **Edit session** or **Edit finisher** on any training day) and your 1RMs are part of the same log and the same backup.
- **Coming from the Claude app version?** Open TRG Selection Program in Claude, go to Setup, Export backup, then Import backup here.

## How weights and reps move

- **Weights:** the app takes last time's weight, converts it to today's rep range with the SASR load table, and adds one step when every set made its reps (2.5kg on a bar or dumbbell, one pin on a cable). Miss reps and the weight stays. Miss two sessions in a row and it drops 10%.
- **Unload cycles** (A6, A10, A14, S6, S9) use the program's percentages and leave your working weight alone.
- **After a break:** 28 days or more since the lift means no step up. 56 days or more means 10% down.
- **Push-ups, heaves and circuits:** same number of sets, reps from what you held last time plus about 10%, up to the program's number.
- **Logging:** tap a circle for full reps, tap again to take one off. Tap the weight to change it, type your sets, or set the equipment and step for that lift.
- Switch this off, or switch off paired lifts, in Setup under **Gym and progression**.

## Moving a session

Hold a session in the strip at the top for about a third of a second, then drag it to another day in the cycle.

- **Onto a rest day**: it moves straight away, and its old day turns into a rest day.
- **Onto another session**: the app asks. **Swap them** trades the two days. **Do both** puts the two sessions on the one day and frees the other.
- **From a day with two sessions**: pick which one you're moving, or move both.

**Undo** shows for a few seconds after each move. Options, **Move or add a session** does the same without dragging, and lets you write an extra session of your own. Test week days stay put. Logs stay with their session.

### Set the days yourself

The last option under the Coach's suggestions, and under the plans in Can't do it today. Tap a session, then tap the day you want it on. You can swap, double up, move a session onto a rest day, or drop it for that cycle. The arrows take you to later cycles.

- Nothing changes until you tap **Save changes**.
- A session you drop doesn't count as missed, and its ladder holds at the same step. Pick it up again from **Dropped this cycle**, or tap **Put it back** on its day.
- Sessions you've done stay where they are. A session you missed earlier in the cycle can move to a day still to come.
- The app counts your training days in a row and says when you go past 8, the most the program runs.

## Coach

The **Coach** tab reads your own log each time you open it. Nothing leaves the device to work it out.

- **Today**: go as planned, go lighter or rest, with the reasons, your last result and any test item that fits.
- **Suggestions**: moving a session to days you train more, catching up a missed one, long gaps, test items with no result, stalled lifts, push-up fade, run pacing, and runs that keep repeating after a miss. Each stays until it's sorted. **Not now** puts it off for 10 days. The top one also shows on the Day tab.
- **What's changed**: suggestions you acted on, and how that session has gone since.
- **Cycle reports**: one for every 10-day cycle, with what was done, what was missed and what got stronger.
- **How it decides, and your settings**: switch any rule off, or change how many days count as a gap.
- Away days, rest days and test week days don't count against you. Suggestions start once 8 sessions have come due.

## Can't do it today

Every training day has a **Can't do it today** button (on the Day tab and in the Coach). Give the reason and the app shows you where the session can go before it changes anything.

- **Reasons**: poor sleep, sick, sore or injured, work, weather or kit, or something else. Sick and injured take a number of days.
- **Plans**: a rest day takes a session so nothing drops, your rest days stay and the least important session drops, two sessions share a day off, or you let it go. Each shows what moves, what drops out and why.
- **Not that day** keeps a session off a date and works the plan out again. A swim you keep off a date stays off it. No swim lands on Christmas Day.
- **Rest days**: the day you couldn't train counts as rest, so Night 2 or the first day off can take a session. Easier sessions go there first, because sleep after a night shift runs short. If that makes nine training days in a row, the plan says so. **Keep it rest** rules a day out.
- **What it protects**: the test week, the course taper, sessions you've done, and recovery between hard sessions (from the SASR guide's recovery windows).
- **What gives way**: a session only pushes out one that matters less. Test days and marches rank first, then runs, strength, swims, push-ups, circuits and easy cardio. Overdue sessions and untried test items rank higher.
- **Undo** straight after, or **Put it back** on the day itself. The Coach keeps a list of the days you couldn't train.

## First-time setup

A new user sees five short steps on the Day tab before anything else. Nothing saves until **Start the program**, apart from away dates.

1. **Your work pattern**: the same days each week, a rotating roster of 2 to 56 days, or no fixed work days.
2. **When you start**, and which day of the roster that is. Any day works.
3. **Training and rest days**: what fits on each shift, and any single day to keep free.
4. **Dates and leave**: fitness test, course, age and away dates. All optional.
5. **Your plan**: the first cycle laid out on their shifts, sessions per cycle, and what the dates mean.

People with a backup can import it from step 1, or tap **Look around first**.

## Roster

The program runs on a ten-day roster: 2 day, 2 afternoon, 2 night, 4 off. If yours changes, open **Setup**, **Roster**, **Change roster**.

- Enter the shifts in order (5 day, 2 off, 4 afternoon, 3 off, say), the first day on the new roster, and which day of the roster that is. Any roster from 2 to 56 days works.
- Cycles become as long as the roster. Under 5 days, a few turns make one cycle. Over 28, the program keeps its ten-day cycles and lays each one over the shifts.
- On a shorter cycle, the second run, GPP, push-ups and the swim take turns sitting out. A longer one adds rest, or repeats key sessions if you choose that.
- For each shift, pick rest, short sessions or any length. You can change single days too, and see where every session lands before you save.
- The fitness test and course dates hold. The app adds or drops cycles to reach them and tells you which.
- Everything before the change stays as it was. A planned change can be edited or removed until it starts.
- Moving to another team on the same roster? Keep the shifts, change the start day. Your own day swaps carry over.

## Weighted vest

- Every push-up and pull-up entry has a **Vest** button: push-up and heave days, Strength 2 push-ups, circuits, finishers and gym entries under Did something else.
- Tap it on for the whole exercise. Tap it part way through and the sets you've already logged keep what they had. **Type reps** lets you mark single sets.
- Vest and bodyweight sets keep separate targets, histories and bests. A small V marks each vest set.
- The first tap asks for the vest's weight. It's then kept in Setup, **Your numbers**.

## Look and colours

- Setup, **Look**: pick **Topo map** or **Tactical**, light or dark.
- **Colours:** set the accent, the Phase B accent and a colour for each session type. Each look keeps its own set. The app adjusts a pick where it has to so text stays readable.
- **Animations** switch off there too, and stay off when your phone's Reduce Motion is on.
- Swipe left or right on the Day tab to change days.

## Sharing it

Send the site address. The app walks each person through their work pattern, start day, rest days, dates and leave the first time they open it. 1RMs, kit, bar and plates are in Setup.

## Updating

Upload the new `index.html` and `sw.js` over the old ones. The app checks the network first, so the next open shows the new version. Logs, session edits and 1RMs stay where they are.
