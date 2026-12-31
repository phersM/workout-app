# Workout

A personal gym tracking app built as a single HTML file. No server, no account, no internet required after the first load. Add it to your iPhone home screen and it runs like a native app.

---

## What it does

Tracks your training across five workout types, logs every session to your device, and builds a history of sets, weights, reps, holds, and notes — all stored locally in your browser.

---

## The 90-day program

Runs 31 December 2026 to 30 March 2027 on a Monday-to-Sunday fortnight: a 4-day gym week (Mon, Wed, Thu, Sat), then a 3-day one (Tue, Wed, Sat) from 4 January. Other days get an easy home session.

| Session | Focus |
|---|---|
| **Upper A** | Bench, wide-grip row, two pulldowns, rear delts, shoulders, arms |
| **Lower A** | Squat, hinge, quads, calves, abs |
| **Upper B** | Pull-ups, incline press, row, shoulders, arms |
| **Lower B** | Leg press, hip thrust, split squat, hamstrings, abs |
| **Full Body** | The Saturday session in 3-day weeks |

Cardio and Splits + Flex are optional extras. Every exercise has at least four options, and one of them always works at home without equipment.

Phases: Rebuild (days 1 to 7, usual weights and two sets), Build (to 42), Lighter week (to 49), Progress (to 84), Review week (to 90).

`classic.html` is an exact copy of the app before this program. It keeps its own data.

---

## Features

### Workout tracking
- **One tap per set**: planned weight and reps are filled in, and nothing is saved until you tap Done
- **Large controls**: 58 px minus and plus buttons, and a changed weight carries to the sets after it
- **Change exercise** lists every option by name, with undo. Sets already done are kept
- **Timed sets**: tap to start, tap to stop and save
- **Rest timer**: one bar at the bottom with the next set, -15, +15, Pause and Skip. Choose 0:45, 1:00, 1:30, 2:00 or off
- **Session timer** starts with your first set. Both timers carry on if the phone closes the app
- The screen stays on during a session where the phone allows it. Locking the phone silences the timer

### Home screen
- Today's date displayed large with a daily rotating motivational quote
- **Energy check** — log how you feel before training (Average / Strong / Cooked)
- **Session checklist** — Warmup · Main Workout · Core · Stretch · Log notes
- **Quick Start** — one tap to reload your last workout's exercise selection and warmup type
- **Workout day cards** — visual grid of all five programs with background photos

### Warmup
- Select warmup type before each session: **Bike · Rower · Skier · Skipping · Treadmill**
- Log duration in minutes
- Warmup type and duration saved with the session record

### Cool Down / Stretch
- Collapsible cool-down section at the bottom of every workout
- Six guided stretches: Child's Pose, Hip Flexor, Hamstring, Supine Twist, Chest Opener, Box Breathing
- Hold timers on every stretch, logged with the session if completed

### Progress & history
- **Stats bar** — total sessions, sessions this month, weeks in a row with 2 or more sessions
- **4-week heatmap** — calendar grid showing training days
- **Session cards** — tap to expand full detail: exercises, sets, weights, reps, warmup, energy, duration
- **What to change**: up to four pointers drawn from your log, such as lifts ready for more weight, stuck lifts, missed sessions and low protein
- **Next session**: a target for every exercise, marked Add weight, Add a rep, Same, Drop or Light, with the reason
- **Your 90 days**: photos and tape measurements on days 1, 30, 60 and 90, shown side by side. Photos stay in this browser's storage. They are never uploaded and are not in the backup or the coach report
- **Daily habits**: training, protein, steps, water and bedtime over the last 7 days, with one thing to focus on
- **Your lifts**: first and latest best set, change, and whether each lift is improving, steady, stuck or down. Light sessions are left out
- **Debrief** after logging, comparing each lift with last time
- **Editable notes** — felt / next time fields are editable directly in the expanded card
- **Delete sessions** — remove a mistaken or duplicate log with confirmation
- **PB tracking** — personal best detected automatically per exercise; badge shown on session card and exercise header
- Multiple sessions on the same day are fully supported and clearly labelled by workout type

### Coaching
- **Week plan**: shows which session is due, and catches up missed ones
- **Food tab**: food, water and supplements have their own tab. Home keeps one line with the day's protein
- **One-tap meals**: workday breakfasts, lunches, dinners and snacks, some packaged meals, and Guzman y Gomez regular bowls and sides from its 26 November 2026 guide
- **Review the day**: every food logged in one list, with remove, move to another meal and undo
- **Food, last 7 days**: protein and Calories for each day against your targets, with days not logged marked. Tap a day to open it
- **Food log**: search and add items to each meal, adjust amounts, save meals, repeat last time's. Values per 100 g come from the Australian Food Composition Database Release 3, © Food Standards Australia New Zealand, [CC BY 3.0 AU](https://creativecommons.org/licenses/by/3.0/au/). Names are shortened and serve sizes are rough guides added here
- **Gym or Home**: picked from the day's plan, and one tap on Home changes it. Home swaps every exercise to its no-gym version
- **Push-ups**: twice a week on home days, with the dial and form guide from Rope & Rung, a rest timer, and a circuit for sore shoulders. Sets stop short of failure and grow by a rep once every set is hit
- **Supplements**: your own list with doses, ticked off each day and included in the coach report
- **Water and drinks**: tap to add water. Coffee, milk, juice and soft drink from the food log count toward the day's fluids
- **Daily check-in**: sweets (with one-tap logging of what they were), bedtime, steps, weight, waist and notes, for today or the last 6 days
- **Coach report**: 7 days, 28 days or the whole plan, copied as text or saved as a file
- **Today prompts**: when to add weight, add a rep or hold steady
- **Light weeks**: planned ones, plus automatic ones after 7 or more days off
- **Biceps limit**: never more than 5 direct sets in any 7 days
- **Exercise pictures**: start and finish positions, drawn in code from the `POSES` table. Main muscles light up orange and helpers amber, from the `WORKS` table. Each training day has its own outfit with fitted tights: half length on Upper and Lower days, full length for Full Body and cardio, from `FIG_OUTFITS`
- **Session photos**: `images/kit-*.jpg`, computer-rendered gym equipment made for this app as one matched set. The home photo changes daily between the `images/home-hero*.jpg` files
- **Swap keeps your sets**, and logged exercises can be renamed

### Audio cues
| Moment | Sound |
|---|---|
| Final 3 seconds of rest timer | Ascending scale tones: C5 → E5 → G5 (game-style, one note per second) |
| Rest timer complete | C major arpeggio rising into a full chord hit with bass |
| New personal best logged | Grand fanfare: ascending motif + 7-note chord with room reverb |

### Data
- **Export** — downloads your full session history as a `.json` backup file
- **Import**: restores a backup, or adds sessions from an old-version backup, with undo
- All data lives in `localStorage` on your device — nothing leaves it
- A content security policy blocks the app from sending data anywhere. The only outside connection is Google Fonts
- Imported backups are rebuilt field by field, so a damaged file can only bring in numbers, dates and plain text

---

## Installation

No build step. No dependencies. Open the file and go.

```
index.html
```

**To use as a home screen app on iPhone:**
1. Open `index.html` in Safari
2. Tap the Share button
3. Tap **Add to Home Screen**
4. Tap **Add**

The app runs full-screen without the browser chrome, just like a native app.

**To use in a browser:** Just open the file directly — Chrome, Safari, Firefox all work.

---

## File structure

```
fitness-app/
├── index.html          ← the entire app (HTML + CSS + JS)
├── classic.html         ← the app before the 90-day program
├── audio-demo.html       ← standalone preview of the three audio cues
├── images/
│   ├── home-banner.jpg
│   ├── pull-card.jpg
│   ├── push-card.jpg
│   ├── lower-card.jpg
│   ├── splits-card.jpg
│   ├── conditioning-card.jpg
│   ├── pull-banner.jpg
│   ├── push-banner.jpg
│   ├── lower-banner.jpg
│   ├── splits-banner.jpg
│   └── conditioning-banner.jpg
└── app-icon-*.png        ← home screen icons (120, 152, 167, 180, 192, 512px)
```

---

## Tech

| Layer | Detail |
|---|---|
| Structure | Single HTML file — no framework, no bundler |
| Fonts | Bebas Neue (display), JetBrains Mono (UI), Inter (body) via Google Fonts |
| Audio | Web Audio API — all sounds synthesised in-browser, no audio files |
| Storage | `localStorage` — data persists across sessions on the same device |
| PWA | `apple-mobile-web-app-capable` meta tags for iOS home screen install |

---

## Backup & restore

Your data is stored only on your device. Export regularly.

1. Tap **Export** in the top-right corner — saves `workout-backup-YYYY-MM-DD.json`
2. Keep the file somewhere safe (iCloud, email to yourself)
3. To restore: tap **Import** and select the backup file

---

## Notes

- Designed for iPhone but works on any modern browser
- Dark theme only
- All weights in kilograms
- Location toggle: Gym / Home — logged with each session for context
