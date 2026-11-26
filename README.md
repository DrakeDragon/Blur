# BLUR — Speed Reading Academy

**Version 4.0** · A single-file, mobile-first web game that takes a complete beginner from slow reader to confident fast reader through an 8-stage course, four skill drills, 64 original passages, daily plans, levels and 48 badges.

Everything lives in one file (`index.html`). No server, no build step, no accounts, no tracking, no dependencies.

---

## Table of contents

1. [What it is](#1-what-it-is)
2. [Quick start and deployment](#2-quick-start-and-deployment)
3. [How to play](#3-how-to-play)
4. [The 8-stage course](#4-the-8-stage-course)
5. [How scoring works](#5-how-scoring-works)
6. [Reading styles](#6-reading-styles)
7. [The four drills](#7-the-four-drills)
8. [Passages and difficulty tiers](#8-passages-and-difficulty-tiers)
9. [Daily plan, streaks and the guide](#9-daily-plan-streaks-and-the-guide)
10. [XP, levels and ranks](#10-xp-levels-and-ranks)
11. [Badges](#11-badges)
12. [Your Text mode](#12-your-text-mode)
13. [Stats and insights](#13-stats-and-insights)
14. [Settings](#14-settings)
15. [Data, privacy and backup](#15-data-privacy-and-backup)
16. [Customizing the game](#16-customizing-the-game)
17. [Technical notes](#17-technical-notes)
18. [Honest notes on the science](#18-honest-notes-on-the-science)
19. [Known limitations](#19-known-limitations)
20. [Troubleshooting](#20-troubleshooting)
21. [Release checklist](#21-release-checklist)
22. [Credits and license](#22-credits-and-license)

---

## 1. What it is

BLUR teaches speed reading the honest way. Instead of promising miracle speeds, it:

- **Fixes the three habits that actually slow people down:** re-reading (regression), the inner voice that says every word (subvocalization), and seeing one word at a time (a narrow eye span).
- **Scores understanding, not just speed.** Your headline number is **effective WPM** = reading speed × percentage of questions answered correctly. You can't fake it by clicking through fast.
- **Adapts to you.** The training speed rises when you comprehend well and eases off when you don't.
- **Guides you step by step.** An 8-stage course, a daily plan, a 4-week roadmap and a troubleshooting guide are built in.
- **Keeps you coming back.** Streaks, a 14-day calendar, XP levels, rank titles and 48 badges make progress visible.

It is designed for phones (portrait, one-handed) but works on any modern browser.

### At a glance

| | |
|---|---|
| Course | 8 stages, each with a lesson, a reading goal and a drill goal |
| Passages | 64 original (49 short, 15 long reads) |
| Difficulty tiers | 4 (easy stories → expert/technical) |
| Reading styles | Pacer (guided highlight) and Flash / RSVP |
| Drills | Eye-Span, Schulte Table, Word Scan, Quick Sense |
| Ranks | 8 (Snail → Speed Demon) |
| Badges | 48 across 9 categories |
| Player levels | Unlimited, 10 named titles |
| Extra | Your Text mode, Guide & Plan, backup codes, stats |

---

## 2. Quick start and deployment

### Option A: open it locally
Double-click `index.html`. It opens in your browser and works offline.

### Option B: GitHub Pages (recommended for phone use)
1. Create a new GitHub repository (for example `blur`).
2. Upload `index.html` to the root of the repository. (Upload `README.md` and `CHANGELOG.md` too if you like.)
3. Go to **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select the `main` branch and the `/ (root)` folder, then **Save**.
5. After a minute, your game is live at `https://YOUR-USERNAME.github.io/blur/`.
6. Open that link on your phone. In the browser menu choose **Add to Home Screen** for an app-like icon.

### Option C: any static host
Upload `index.html` to Netlify, Cloudflare Pages, Vercel, or any web server. No configuration is needed.

> **Important:** progress is stored in the browser (`localStorage`) for the specific address you use. Playing at a different URL (or in a private window) starts fresh. Use the built-in **Copy code / Restore code** backup to move progress between devices (see [section 15](#15-data-privacy-and-backup)).

---

## 3. How to play

1. **Take the baseline (about 2 minutes).** Read a passage at your normal silent pace and tap **Done**. Answer 5 questions. This sets your starting training speed.
2. **Follow Today's plan.** The home screen shows a short checklist generated for your current stage. Tap any item to start it. It ticks off automatically.
3. **Work through the course.** Each stage has a short lesson, one reading goal and one drill goal. Hit both to unlock the next stage.
4. **Read the passage when the guided reading starts.** Follow the highlight (Pacer) or the flashing words (Flash). Eyes only move forward.
5. **Answer the questions.** Your result screen shows effective WPM, XP earned, and whether your training speed goes up, holds or eases.
6. **Come back tomorrow.** Streaks and the daily plan reward consistency. About 10 minutes a day is enough.

---

## 4. The 8-stage course

Each stage teaches one habit. To **clear** a stage you must (a) reach the reading goal with at least 60% of questions correct **twice**, and (b) reach the drill goal.

| # | Stage | What it teaches | Reading goal (effective WPM) | Drill goal | Text tier | Style |
|---|---|---|---|---|---|---|
| 1 | Wake Up Your Eyes 👀 | Stop re-reading; eyes only move forward | 150 | Eye-Span L2 | T1 | Pacer, 1-word chunks |
| 2 | Quiet the Voice 🤫 | Hum or tap to fade the inner voice | 200 | Eye-Span L3 | T1 | Pacer, 2-word chunks, hum prompt |
| 3 | See Chunks, Not Words 🧩 | Take in 3 words per glance | 250 | Eye-Span L5 | T2 | Pacer, 3-word chunks |
| 4 | Widen Your Vision 🔭 | Peripheral vision | 300 | Schulte L5 | T2 | Pacer, 3-word chunks |
| 5 | Flash Reading ⚡ | RSVP: words flash in one spot | 375 | Eye-Span L8 | T3 | Flash |
| 6 | Read With a Mission 🎯 | Preview a question before reading | 425 | Eye-Span L10 | T3 | Either |
| 7 | Hunt & Skim 🦅 | Skimming and shifting gears | 475 | Word Scan L4 | T4 | Either |
| 8 | Mastery 👑 | Sustain speed on the hardest text | 525 | Eye-Span L12 | T4 | Either |

Finishing stage 8 awards the **BLUR Expert** badge and marks the course complete. You can keep practising with Free Read, Drills and Your Text forever after.

From stage 5 onward, half of the course reads are **long reads** (5 questions), which measure you more accurately.

---

## 5. How scoring works

### Effective WPM
```
effective WPM = words per minute actually read × (questions correct ÷ total questions)
```
A fast read with poor understanding scores low. A slower read with perfect understanding can beat it.

### The adaptive training speed
After each guided read:

| Questions correct | What happens to your training speed |
|---|---|
| 80% or more | Speeds up about 10% |
| 60% to 79% | Holds steady |
| Below 60% | Slows down about 10% |

This keeps you at the edge of your ability without getting lost.

### Baseline and ranks
The baseline measures your natural, self-paced silent reading speed. Your **rank** is based on your **best effective WPM** across all guided reads (Your Text is self-rated, so it never counts toward rank).

| Rank | Best effective WPM |
|---|---|
| 🐌 Snail | 0+ |
| 🐢 Tortoise | 150+ |
| 🚶 Walker | 200+ |
| 🏃 Jogger | 250+ |
| ⚡ Sprinter | 300+ |
| 🏎️ Racer | 375+ |
| ✈️ Jet | 450+ |
| 👹 Speed Demon | 525+ |

### Pause behavior
Reading can be paused with the ⏸ button, and it **auto-pauses** if you switch apps or tabs. Paused time is excluded from your speed.

---

## 6. Reading styles

### Pacer (guided highlight)
The full passage is shown. A highlight glides through it in chunks (1 to 4 words depending on stage and speed) and the text scrolls as you go. Words already read dim slightly. Brief extra pauses are added at commas and periods, and for long words, to mimic natural reading. Best for beginners.

### Flash / RSVP
Words appear one at a time in the same screen position, with the **optimal recognition point** letter in pink. Because your eyes don't move, re-reading is impossible. It's very efficient, but can feel intense on dense text, so build up gradually.

You can choose your style on the home screen under **Settings**. Some course stages force a style to teach a specific skill.

---

## 7. The four drills

Drills are short brain-gym sets. Each has its own level that goes up with success and down after repeated misses. Every round counts toward your daily plan.

### 👁 Eye-Span
A phrase flashes for a fraction of a second, then you pick which of three options you saw. As you level up, phrases get longer (2 to 6 words) and flashes get shorter (down to about 110 ms). **4 correct in a row = level up.** 3 misses in a row = level down.

### 🔭 Schulte Table
A grid of shuffled numbers (3×3, then 4×4, then 5×5). Tap 1, 2, 3… in order while keeping your eyes on the **pink center cell** and using peripheral vision. Finish under the target time to level up. The time limit tightens as levels rise.

### 🦅 Word Scan
A block of words and one target word. Find and tap it before the timer bar empties. Trains skimming. **2 wins in a row = level up.** The block grows and the time shrinks with level.

### 🧠 Quick Sense
A short true-or-false sentence flashes word by word at a speed that rises with your level (starting around 270 WPM). Answer true or false. Trains understanding at speed. **3 correct in a row = level up.**

---

## 8. Passages and difficulty tiers

There are **64 original passages**, written specifically for this game (no copyrighted text). Every passage has multiple-choice questions with plausible wrong answers.

| Tier | Level | Short reads | Long reads | Typical length |
|---|---|---|---|---|
| T1 | Easy stories and simple facts | 12 | 3 | 80–156 words |
| T2 | Everyday facts | 14 | 4 | 89–168 words |
| T3 | Dense nonfiction | 13 | 4 | 104–194 words |
| T4 | Expert / technical, abstract ideas | 10 | 4 | 116–213 words |

- **Short reads** have 3 questions. **Long reads** (about 150–215 words) have 5 questions and give a more reliable speed reading.
- The baseline uses a T2 long read.
- Passages don't repeat until you've seen every passage in that tier.
- Topics include science, history, economics, health, technology, philosophy, nature, and short fiction.

You can lock the tier and length yourself in **Settings** (Auto, T1–T4, and "Long reads only").

---

## 9. Daily plan, streaks and the guide

### Today's plan
Shown on the home screen, tailored to your current stage. A typical plan:

1. 👁 Warm-up: Eye-Span (5 rounds)
2. 📖 Read 2 passages
3. 🎯 Skill drill for your stage (6 rounds)
4. 🧠 Cool-down: Quick Sense (3 rounds)

When your stage's own drill is Eye-Span, the warm-up and skill items merge into one 10-round Eye-Span item. Completing the full plan awards **+50 XP**, counts toward the Daily Plan badges, and shows a celebration.

### Streaks and calendar
Any activity (a read or a drill round) counts for the day. Consecutive days build your streak. A **14-day dot calendar** appears on the home screen and a **30-day calendar** in Stats. Days use your **local** date.

### Guide & Plan
A collapsible guide inside the app with:
- **Start here**: what BLUR trains and how to begin.
- **4-week roadmap**: week-by-week goals matched to the stages, highlighting where you are.
- **Daily routine**: a 10-minute schedule.
- **Troubleshooting**: score not rising, understanding drops, inner voice won't quiet, tired eyes, flash too fast, forgetting what you read.
- **How scores work**, **Honest limits**, and a **Glossary** (regression, subvocalization, fixation, eye span, peripheral vision, RSVP, focus letter, skimming).

---

## 10. XP, levels and ranks

### XP sources
| Action | XP |
|---|---|
| Guided read | effective WPM ÷ 5, plus 20 if you scored 80%+ |
| Baseline | +15 bonus |
| Your Text read | effective WPM ÷ 10 |
| Eye-Span or Quick Sense correct answer | +2 |
| Word Scan win | +3 |
| Schulte table | +10 if under target, +3 otherwise |
| Completing the daily plan | +50 |

### Player levels
`level = 1 + floor( sqrt( XP ÷ 60 ) )`

| Level | XP needed | Title |
|---|---|---|
| 1 | 0 | Page Peeker |
| 2 | 60 | Word Wanderer |
| 3 | 240 | Line Chaser |
| 4 | 540 | Page Turner |
| 5 | 960 | Chapter Hopper |
| 6 | 1,500 | Speed Scholar |
| 7 | 2,160 | Sentence Surfer |
| 8 | 2,940 | Paragraph Pilot |
| 9 | 3,840 | Bookworm Pro |
| 10+ | 4,860+ | BLUR Master |

Leveling up shows a toast. Your **rank** (Snail → Speed Demon) reflects speed; your **level** reflects total effort.

### Speed milestones
Every time your best effective WPM crosses a multiple of 50, a milestone toast appears.

---

## 11. Badges

**48 badges** in 9 categories. Earned badges pop up as a toast and are shown in color on the Stats page.

**Speed (9):** Tortoise Trot (150), 200 Club, 250 Club, 300 Club, 350 Club, 400 Club, 450 Club, 500 Club, 550 Club

**Understanding (3):** Perfect Read, Sharp Mind (5 perfect reads), Total Recall (15 perfect reads)

**Consistency (4):** 3-Day Streak, Week Warrior (7), Fortnight (14), Habit Formed (30)

**Volume (8):** Getting Going (10 reads), Page Turner (50), Centurion (100), 10,000 Words, 50,000 Words, 100,000 Words, One Hour, Five Hours

**Drills (7):** Sharp Eyes (Eye-Span 5), Eagle Eyes (10), Owl Vision (15), Table Master (Schulte 6), Skim King (Word Scan 6), Quick Mind (Quick Sense 6), All-Rounder (every drill at level 5+)

**Course (5):** Starting Line (baseline), Eyes Awake (clear stage 1), Chunker (stage 3), Flash Reader (stage 5), BLUR Expert (finish the course)

**Daily Plan (3):** Plan Starter (1 plan), Plan Pro (7), Plan Legend (30)

**Explorer (6):** Real World (read your own text), Long Haul (first long read), Marathoner (10 long reads), Flash Fan (first flash read), Deep Diver (first Tier 4 read), Safety Net (export a backup code)

**Levels (3):** Level 5, Level 10, 5000 XP

---

## 12. Your Text mode

Train on real reading. Paste an article, email, or book page (minimum 30 words, up to 6,000 words per session).

- Choose your speed with the **−20 / +20** buttons.
- It uses your selected reading style (Pacer or Flash).
- Afterward, rate how much you took in: **All / Most / Some / Very little**. This adjusts your next Your Text speed by ±20 WPM.
- Because ratings are self-reported, Your Text sessions earn XP and badges and appear in your history but **never count toward rank, stage goals or best speed**.
- Your last pasted text is saved so you can continue easily.

---

## 13. Stats and insights

The Stats page shows:

- Your **level**, XP and progress to the next level.
- A **graph** of your last 15 sessions' effective WPM.
- A **30-day activity calendar**.
- **Best speed**, **average understanding**, **total reads**, **words read**, **time spent reading**, and **daily plans completed**.
- Your level in all four drills.
- All **48 badges** grouped by category, earned ones highlighted.
- A **reality check** note about realistic speeds.
- Your **recent sessions** list (up to 60 kept).
- **Backup** tools and a **Reset progress** button.

---

## 14. Settings

Open **⚙️ Settings** on the home screen:

- **Reading style:** Pacer or Flash (RSVP).
- **Free-read text level:** Auto (matches your stage) or T1–T4.
- **Passage length:** Short + long, or Long reads only.
- **Text size:** A− / A+ (16 to 30 px) for the Pacer text.
- **Retest baseline:** take the baseline again to measure progress (recommended around day 28 and monthly after).

---

## 15. Data, privacy and backup

- **Nothing leaves your device.** There are no servers, accounts, analytics, ads or network requests. The game works fully offline.
- Progress is stored in your browser's `localStorage` under the key `blur_speedread_v2`.
- If you played the earlier version, your data under `blur_speedread_v1` is imported automatically the first time.
- **Clearing browser data erases progress.** Back up regularly.

### Backup and restore
In **Stats → Back up your progress**:
- **Copy code** copies a text code of your entire progress to the clipboard (saved somewhere safe, like a notes app).
- **Restore code** lets you paste a code to restore it, on this or another device.
- Exporting once earns the **Safety Net** badge.

---

## 16. Customizing the game

Everything is in `index.html` inside the `<script>` section. Open it in any text editor.

### Add a passage
Find the `P=[ ... ]` array and add an entry in this format:

```js
{tier:2, long:false, t:'Your Title',
 x:`The passage text goes here as one paragraph...`,
 q:[
  ['Question one?','Correct answer','Wrong A','Wrong B','Wrong C'],
  ['Question two?','Correct answer','Wrong A','Wrong B','Wrong C'],
  ['Question three?','Correct answer','Wrong A','Wrong B','Wrong C']
 ]},
```

Rules:
- `tier` is 1–4. Add `long:true` for a longer passage with 5 questions.
- The **first** answer in each question array is the correct one. The game shuffles the options automatically.
- Make sure all four answer options in a question are different.
- Use `\'` for apostrophes inside single-quoted strings. The passage text itself (in backticks) can use normal apostrophes.
- Give every passage a unique title.
- Passage text can be any length, but 80–220 words works best.

### Change stage goals
Find the `ST=[ ... ]` array. Each stage has `goal` (effective WPM), `dr:{t:'eye', l:N}` (drill type and level), `tier`, `style` and `chunk`.

### Change colors
At the top of the `<style>` block, edit the CSS variables: `--c` (cyan), `--m` (magenta), `--bg`, `--card`.

### Add true/false sentences for Quick Sense
Edit the `SENSE=[...]` array: `['Sentence here.', 1]` for true, `['Sentence here.', 0]` for false.

### Rename or retheme
Change the `<title>`, the heading text in `home()`, and the intro screens in `intro()`.

---

## 17. Technical notes

- **Single file:** HTML + CSS + vanilla JavaScript (about 138 KB). No libraries.
- **Storage:** `localStorage` only; failures are handled silently (the game still runs without saving).
- **Timing:** reading speed uses `setTimeout` chains and measured elapsed time (minus pauses), so the WPM shown is the **actual** achieved speed, not just the target.
- **Layout:** responsive, designed for portrait phones with safe-area padding; max width 520 px on larger screens.
- **Haptics:** light vibration feedback where the browser supports it.
- **Dates:** streaks and daily plan use the device's local date.
- **Browsers:** current Chrome, Safari, Edge and Firefox (desktop and mobile).
- **Tested:** every screen and flow (baseline, course reads, all four drills, Your Text, plan completion, badges, backup and restore, stage advancement) was exercised in an automated simulated browser run with zero script errors.

---

## 18. Honest notes on the science

BLUR is built to be honest about what training can and can't do.

- **There is a speed–comprehension trade-off.** Research reviews generally find that reading far faster than roughly 400–500 WPM costs understanding. Claims of 1,000+ WPM with full comprehension usually describe skimming. That's a useful skill, but it isn't the same as reading.
- **What training reliably helps:** reducing re-reading, practising steady pacing, building comfort with faster presentation, and reading with a purpose. Most people can gain meaningfully, especially if they start slow.
- **Eye-span, peripheral and Schulte-table drills:** these are popular and good for focus and visual attention, but the evidence that they transfer directly to faster reading is limited. They are included as supportive practice alongside actual reading, not as a magic shortcut.
- **Subvocalization:** some inner voice is part of normal comprehension, especially on difficult text. The goal is to loosen it, not to eliminate it.
- **Why effective WPM:** it keeps the game honest and aligned with what matters, which is understanding more text in less time.

BLUR is an educational training tool. It is not medical or clinical advice.

---

## 19. Known limitations

- Passages are short (80–215 words), so a single session's speed reading is an estimate. Long reads and repeated sessions improve accuracy.
- Comprehension is measured by multiple-choice questions, which can be answered partly by guessing. Five-question long reads reduce this effect.
- Progress is browser-local. Different devices or URLs have separate data unless you use backup codes.
- Your Text ratings are self-reported and don't affect rank.
- There is no audio or sound, and no accessibility mode for screen readers beyond standard HTML buttons.
- Flash mode can be tiring. Take breaks, and rest your eyes.
- Photosensitivity: flashing text is not strobing, but anyone sensitive to rapid visual changes should use Pacer mode and short sessions.

---

## 20. Troubleshooting

| Problem | Fix |
|---|---|
| Progress disappeared | Browser data was cleared or you're on a different URL or a private window. Use **Restore code** if you have a backup. |
| Score isn't rising | At 60–79% correct, speed holds by design. Aim for 80%+. Hum, keep eyes forward, and drill daily. |
| Text jumps too fast | Lower the speed in Your Text, or take the baseline again. Slower is fine. |
| I can't see the pink focus letter | Increase screen brightness or use Pacer mode. |
| Eyes tired | Rest every 20 minutes, look far away for 20 seconds, increase text size. |
| Nothing happens on tap | Reload the page. Make sure JavaScript is enabled. |
| Backup code won't restore | Copy the whole code with no extra spaces or line breaks. |
| Want to start over | Stats → **Reset progress** (back up first!). |

---

## 21. Release checklist

- [x] `index.html` is the complete game (single file)
- [x] 64 passages validated (all questions have 4 distinct options, unique titles)
- [x] 48 badges, 8 stages, 4 drills, 8 ranks verified
- [x] Syntax check passed
- [x] Automated simulated-browser run: no script errors
- [x] Local-date streak logic (no UTC offset bug)
- [x] Auto-pause when the app is backgrounded
- [x] Backup / restore codes working
- [ ] **Recommended before sharing:** play through on your own phone (baseline, one course read, each drill) to confirm layout and feel on your device

---

## 22. Credits and license

**BLUR — Speed Reading Academy** was created by Tim, with development assistance from Claude (Anthropic).

All passages, questions, lessons and interface text in this release are original and were written for this game.

**License:** no license file is included. Add one (for example MIT for open sharing, or "All rights reserved" for commercial use) that matches how you plan to publish and sell this.
