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

- Hold a session in the strip at the top for a moment, drag it to another day and let go. The two days swap, and logs stay with their session. **Undo** shows for a few seconds after.
- It works within one 10-day cycle, on the Day and Plan tabs. Test week days stay put.
- **Options**, then Move or add a session, does the same from a list and can put two sessions on one day.

## Coach

The **Coach** tab reads your own log each time you open it. Nothing leaves the device to work it out.

- **Today**: go as planned, go lighter or rest, with the reasons, your last result and any test item that fits.
- **Suggestions**: moving a session to days you train more, catching up a missed one, long gaps, test items with no result, stalled lifts, push-up fade, run pacing, and runs that keep repeating after a miss. Each stays until it's sorted. **Not now** puts it off for 10 days. The top one also shows on the Day tab.
- **What's changed**: suggestions you acted on, and how that session has gone since.
- **Cycle reports**: one for every 10-day cycle, with what was done, what was missed and what got stronger.
- **How it decides, and your settings**: switch any rule off, or change how many days count as a gap.
- Away days, rest days and test week days don't count against you. Suggestions start once 8 sessions have come due.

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

Send the site address. Each person sets their own start date, course and fitness test dates, age, 1RMs, kit, bar and plates in Setup.

## Updating

Upload the new `index.html` and `sw.js` over the old ones. The app checks the network first, so the next open shows the new version. Logs, session edits and 1RMs stay where they are.
