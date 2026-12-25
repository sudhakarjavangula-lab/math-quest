# FunTime (Ver: 12/25/2026)

## Logging fix (12/25/2026)
- **Upload both files.** `local-csv-logger.js` changed in this version.
- Before this version, a failed write was dropped without any warning. That happened when a FunTime CSV was open in Excel, or when the browser took back folder permission partway through a session. The files stopped changing, but the home screen still said "Log saving ✓".
- Now a row counts as saved only after the write succeeds. If a write fails, the row waits in the browser and the app tries again every minute and whenever the page comes back into view. When the browser gives permission back on its own, the app reconnects without a popup.
- The line on the home screen tells you which problem it is:
  - "📁 Log can't write to the files (are they open in Excel?)": close the file. Nothing is lost.
  - "📁 Log paused · grown-ups: reconnect": open Grown-ups, click **Reconnect folder**, and choose **Allow on every visit**.
- **Rebuild lesson log from app history** (in Grown-ups) rewrites `FunTime_Lesson_Log.csv` from the history saved in the browser, which fills any gap. Rows already lost from the progress and session files can't be rebuilt.
- To look at the logs, open a copy, or open them in Notepad, rather than leaving them open in Excel.

---

# Ver: 12/20/2026


## 🧠 Life skills track (lessons 55–64), from his IEP goals
| # | Lesson | IEP goal |
|---|---|---|
| 55 | Ask first or do it myself? | Social/Emotional, goal 47: "ask first" vs "independent" |
| 56 | At school: ask or not? | goal 47 |
| 57 | At home: ask or not? | goal 47 |
| 58 | Why? Because! | Reading, goal 41: simple inference ("Why is the boy holding an umbrella?") |
| 59 | Why? At home and school | goal 41, including inferring others' emotions |
| 60 | Because and so | Communication, goal 48: cause and effect with "because" and "so" |
| 61 | Longer, heavier | Mathematics, goal 43: longer/shorter, heavier/lighter |
| 62 | Which holds more? | goal 43: which container holds more |
| 63 | Cheaper and faster | goal 43: cost, budgeting, time comparisons |
| 64 | Life skills champion | Review |

Each question uses 2–3 choices, as the IEP describes. A wrong answer gets a 💡 explanation read aloud, and the question comes back at the end of the lesson. The "Ask first" lessons include routine situations where he **doesn't** need to ask, like when the bell rings, packing up, or going back to his seat. The IEP notes that he currently asks permission for these.

Today's plan now takes **one new Places lesson and one new Life skills lesson** each day, plus his weakest lessons, Tricky practice and a review.

---

# Ver: 12/13/2026

## New in 12/13/2026 (based on his Dec 6–13 logs)
- **📋 Today's plan** on the home screen: a short routine of up to 7 lessons, picked for him each day:
  - up to 2 new lessons
  - his weakest lessons
  - Tricky practice
  - 1 mastered lesson for review

  After each lesson, **▶ Next** goes straight to the next one in the plan. When the plan is done, he can still tap any sticker to play freely.
- **8 new Places lessons (47–54)** for his biggest gap, which is picking states and cities when asked for countries:
  - Is it a country?
  - My 6 countries
  - Is it a state?
  - My 6 states
  - Sort the places
  - Which continent?
  - Name 5 countries
  - Places champion 2

## The three log files
| File | What it is |
|---|---|
| `FunTime_Lesson_Log.csv` | One row per lesson. Its history starts Nov 21, because the old app kept only its last 1,000 entries. **Keep the old `funtime-log.csv`**: it is the only copy of Nov 1–20. |
| `FunTime_Progress_Log.csv` | One row per answer, the most detailed file. |
| `FunTime_Session_Log.csv` | A summary of each sitting, saved every 5 minutes. A sitting can have several rows: **the last row for each session_id is the final one**. |

---

# Earlier: Places track (12/06/2026)

## 🌍 Places: city, state, country, continent

A second track of 12 lessons (35–46) for the life skill of telling place types apart. Each type always has the same icon and color: 🏙️ city or town, 🗺️ state, 🏳️ country, 🌍 continent.

| # | Lesson | What it teaches |
|---|---|---|
| 35 | Four kinds of places | The 4 sizes, with a boxes-inside-boxes picture |
| 36 | Cities and towns | South Windsor, Hartford, Boston |
| 37 | States | Connecticut, Florida, Texas; "Is Hartford a state?" |
| 38 | Countries | USA, India, Canada, Mexico |
| 39 | Continents | North America, Asia |
| 40 | Where we live | South Windsor → Connecticut → USA → North America |
| 41 | Where family lives | Hyderabad → Telangana → India → Asia |
| 42 | City, state or country? | Sorting single places |
| 43 | Find the countries | **Tap all the countries** in a mixed list (like "name 5 countries") |
| 44 | Find the states | Tap all the states in a mixed list |
| 45 | Inside what? | Which state or country a place is inside |
| 46 | Places champion | Review |

A wrong answer explains which kind of place it is, for example "Texas is a state, in the USA. It is not a country." The question then comes back at the end of the lesson.

## Mastered lessons
A 🏆 on a sticker means **mastered**: his last run was perfect and none of its questions are still tricky. Mastered lessons aren't suggested any more, but he can still replay them. From his history, **14 of the 24 original time lessons** are already mastered: 1, 2, 3, 4, 7, 8, 9, 15, 17, 18, 20, 21, 22 and 23.

The home screen now offers the next **Places** lesson first, then the next **Time** lesson, then **🎯 Tricky practice**. Tricky practice covers both tracks.

---

# Earlier changes (12/06/2026)

A daily time-learning app for Aran. It needs **two files uploaded together** to GitHub:

- `FunTime.html`
- `local-csv-logger.js` (the same logger as Word Quest)

## What's new in 12/06/2026

**Logging**
- **Log status on the home page**, under the version:
  - `📁 Log saving ✓ · last saved …` means it's working.
  - Red text such as "Log not connected" or "Log paused" means you need to act (see below).
- **Three files** are written to the folder you connect:

| File | Contents |
|---|---|
| `FunTime_Lesson_Log.csv` | One row per lesson, in the **same columns as the old funtime-log.csv**, with his **full history** copied in the first time you connect |
| `FunTime_Progress_Log.csv` | One row per answer: question, what he picked, right or wrong, first try, seconds |
| `FunTime_Session_Log.csv` | One summary row per sitting, including how many tricky questions are left |

- The old `funtime-log.csv` is **no longer updated**. You can delete it once the new files appear.
- Nothing is lost while the folder isn't connected. Rows wait on the device and are written when you connect.

**Learning (based on his November log)**
- **10 new lessons (25–34):**
  - minutes vs hours: little things take minutes, big things take hours, an hour is long
  - half an hour = 30 minutes
  - hour hand vs minute hand
  - why the bus takes longer than the car
  - Level 2 clock reading: quarter past, quarter to, and 5-minute times
- **Explanations after a wrong answer.** For the questions he keeps missing, a 💡 card explains why, read aloud, before he tries again.
- **Missed questions come back once** at the end of the lesson ("🔁 Let's try this one again").
- **🎯 Tricky practice** on the home page: up to 6 of the questions he still gets wrong, so he no longer has to replay lessons 1–8.
- **Skills** in Grown-ups: each question he has missed shows Learning, Almost (x/3), or Mastered (right on the first try 3 times in a row). The starting point is worked out from his history.
- **Break reminder** after every 6 lessons.

## Setup on his computer (one time, about 2 minutes)

1. Upload **both** files to your GitHub repository, replacing the old ones. Wait 2–3 minutes.
2. On his computer, open FunTime in **Chrome or Edge**, using the GitHub Pages link (`https://…github.io/…/FunTime.html`), **not** a downloaded copy. Press **Ctrl + F5**.
3. Check the top of the home page says **Ver: 12/06/2026**. If it doesn't, the old version is still loading.
4. Press and hold **⚙️ Grown-ups** → **Connect folder** → choose `C:\Users\Public\MathQuest` → allow editing.
5. The home page should now say **📁 Log saving ✓**, and `FunTime_Lesson_Log.csv` appears in the folder with his history.

**If the home page later shows "Log paused"** (the browser forgot its permission after a restart): open Grown-ups, click **Reconnect folder**, and choose **Allow on every visit**. That choice makes it stick.

## Good to know
- His progress stays in the browser on his computer. Always use the same browser and the same link.
- Clearing browser data erases the in-app progress, but the CSV files in the folder are kept.
