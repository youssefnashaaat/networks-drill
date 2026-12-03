# Networks Drill

A Duolingo-style practice app for the **Computer Networks** exam (University of Pécs). It contains all **164 questions** from the course's test bank, grouped by topic, with the answer key.

## Use it

### Option 1: in your browser (recommended)

Open **https://youssefnashaaat.github.io/networks-drill/**

There's nothing to install. It works on Windows, Mac and phones, and it's the only version with the **leaderboard**.

### Option 2: Windows app (.exe, works offline)

1. Go to [**Releases**](https://github.com/youssefnashaaat/networks-drill/releases) and download `NetworksDrill.zip`.
2. Unzip it and double-click `NetworksDrill.exe`.
3. Windows may say **"Windows protected your PC"** because the app isn't signed. Click **More info → Run anyway**.
4. A black window opens, and the app opens in your browser. Keep the black window open while you study. It closes on its own about 2 minutes after you close the browser tab.

## First launch

The app asks for **your name** and **your exam date**. The home screen then counts down to your exam. You can change both any time with the **settings button** (gear icon) at the top.

## Features

- **Lessons of 10 questions.** Tap the answer, or type it for written questions. Small typos are forgiven.
- **Sounds** for right and wrong answers. Use the speaker button at the top to mute them.
- **Mistakes are remembered forever.** "Still weak" means you haven't yet got it right twice in a row since missing it; "fixed" means you have. Fixed mistakes still come back now and then. "See all my mistakes" lists them with your last wrong answer.
- **Smart practice.** About 30% of each lesson comes from your past mistakes, and the rest is new or not-seen-lately questions, so you don't forget the easy ones.
- **Mock test.** 40 questions with the same number per topic as the real test, 20–30% of them from your mistakes. You get a score and grade on the real scale.
- **Browse.** See every question with its answer and your right/wrong history.
- XP, a daily streak and a "mastered" bar for each topic.

## Leaderboard (website only)

- **Ranks everyone by total XP,** and also shows mastered questions and day streak. It updates live.
- **Your name and scores are public** to anyone who opens the site. Use a nickname if you prefer.
- **You can only update your own row.** Each browser gets an anonymous ID, and the database rules only let that ID write its own entry.
- **The .exe has no leaderboard** because it works offline.

The leaderboard runs on Firebase (Firestore + anonymous sign-in). The rules are in [`firestore.rules`](firestore.rules).

## Where your progress is saved

| Version | Saved in | Notes |
|---|---|---|
| Website | Your browser on that device | Not synced between devices or browsers. Lost if you clear browsing data or use incognito mode. On a new device you start from 0, and that shows up as a separate leaderboard entry. |
| .exe | A file on your PC: `%APPDATA%\NetworksDrill\progress.json` | Survives restarts. Back up this file to keep your progress. |

## About the exam (from the test template)

- Each test draws **40 questions** from the bank: **1 minute per question**.
- Grading: over 50% pass (2), over 65% satisfactory (3), over 80% good (4), over 90% excellent (5).
- The **OSPF** questions are in the bank but not in the current test template, so they are marked as a bonus.

Answers follow the course's own answer key. A few look odd; those have a note explaining them. Learn the key's version for the test.
