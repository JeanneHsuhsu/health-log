# Health Log

A personal health log that runs entirely on your own computer. One HTML file, no account, no server, no subscription.

**[→ Open it](https://jeannehsuhsu.github.io/health-log/)**

Or download [`index.html`](index.html) and open it from your own hard drive. Both work the same way. It runs with the wifi off.

---

## Why I made it

I started this log to manage my weight. I'm on a peptide, and I'm trying to build lean mass at the same time. That's why there are Training and Measurements pages: the scale alone can't tell you whether you're losing fat or muscle.

That's my situation, not a recommendation. Yours will be different, so change the log to fit you.

---

## What's in it

| | |
|---|---|
| **Daily** | Weight, food, calories, protein and exercise, with 7- and 14-day averages so you see the trend instead of the daily noise. 🤖 *Uses your AI* |
| **Menu** | Meal planning with protein and calorie targets, plus a grain reference table |
| **Measurements** | Seven body sites with a figure showing where to measure, and ratios checked against real thresholds. Switch between female and male |
| **Training** | A strength plan scaled to your own bodyweight. Add, remove or rewrite any exercise |
| **Review** | This week against last week, and a full analysis of your log. 🤖 *Uses your AI* |
| **Records** | Backup, medications and supplements, lab reports, doctor visits, and questions for your next visit |
| **Timeline** | Everything in one list, newest first |
| **Treasure box** | Podcasts, videos and quotes worth keeping, as notes you can use. Three examples are included; delete them whenever you like |
| **Diary** | Free-text entries with tags, searchable |

---

## Two sections need your AI

The page has no AI inside. For two things, you ask your own: ChatGPT, Claude, or whichever you use. It works the same way each time:

1. Tap **Copy for my AI**. This copies the instructions together with your entry.
2. Paste it into your AI.
3. Paste its answer back into the page. The log fills itself in.

You don't have to write a prompt. The methods below are what the copied text asks for, in case you or your AI want to change them.

### 1. Calories and protein (Daily page)

Type what you ate, such as "2 eggs, toast with butter, latte", and tap **Copy for my AI**.

The method:

- Split the meal into separate foods and drinks.
- Use the amount you gave. If you gave none, use a typical portion.
- Estimate kcal and grams of protein for each one, and mark anything alcoholic.
- Treat the numbers as estimates. You can correct any of them, and a food label always wins.

### 2. The analysis (Review page)

Tap **Write a fresh analysis**. You choose whether to include your meds and reports, and your diary. One to two weeks of entries is enough to start.

What it looks at:

- **The last 60 days side by side:** weight, food, protein, exercise, alcohol, period and notes, plus the last 7 days against the 7 before.
- **Timing:** what happens in the days after a dose, a drink or a hard day, and what came before your best and worst days.
- **Whether you're eating enough:** protein against lean mass, energy left after exercise, BMI, and weight falling faster than about 1% a week.
- **Meds and supplements:** real interactions, timing clashes and side effects, marked as established or limited evidence.
- **Reports and visits:** results that are out of range or moving the wrong way, and overdue follow-ups.
- **Mood and dreams:** what lifts or drains you, in your own diary's words.

The rules it follows:

- Every point needs dates or numbers, and says so when the evidence is thin.
- Look for things you wouldn't spot yourself. Skip generic wellness advice.
- Suggest small experiments for the week, not strict rules.
- No diagnosis, and no starting, stopping or changing a prescription. Those become questions for your doctor.
- If you're near or under a healthy weight, or eating very little, say so plainly and don't encourage more weight loss.

### Optional: Treasure box notes

The Treasure box has the same button. Paste in a podcast or video transcript, and your AI writes a note like the three examples: why it's worth keeping, what to do with it, lines worth remembering, and how much to trust it.

---

## Make it yours

**Add or remove any page or section.** Don't need Training? Take it out. Want a sleep page? Add one. You don't need my permission, and you don't need to know how to code.

Give `index.html` to your AI and say what you want. For example:

> Here is my health log, a single HTML file. Remove the Menu page and add a Sleep page where I log hours and quality. Make targeted edits, don't rewrite the file, and don't change how my existing data is stored.

Two tips:

- Keep a copy of the old file, and download a backup first.
- Your entries are stored in your browser, separately from the file. To keep them, open the new file the same way and from the same place as the old one, with the same name. If they don't show up, restore your backup on the Records page.

**For your AI:** each page is a `<section id="tab-…">`, a link in `<nav id="nav">`, and a name in the `TABS` list. Take out all three to remove a page, along with any code that still refers to its elements. To connect an AI directly instead of copying and pasting, make `window.claude.use("sample")` return an object with a `json(prompt, options)` method that resolves to the parsed answer.

---

## Your data stays on your machine

This is the part worth checking rather than believing.

The page makes **one** network request: fetching the HTML file itself. After that, nothing. No analytics, no fonts, no telemetry, no account to sign into. Your entries live in your browser's own storage, on your device. There is no server behind this.

Open your browser's developer tools, go to the Network tab, and reload. You'll see it. Or read the source: it's one file, in this repository.

Two exceptions:

- **When you paste into your AI,** that text goes to your AI company and its privacy rules apply. The page never sends it by itself. The diary is left out of the analysis unless you tick it.
- **When you preview a PDF** inside the app, it loads a PDF library from the internet. Your file is not sent anywhere.

---

## Back it up

Tap **💾 Back up** at the top of any page. It saves every entry and uploaded file, plus a readable index, into one zip you keep. The button turns orange if it has been more than two weeks.

Please do this. Your entries exist only in this one browser, and clearing your browser data deletes them. To move to a new computer or browser, use **Restore from a backup** on the Records page.

---

## First five minutes

1. On the Daily page, enter your weight, height and body fat estimate.
2. Set your own calorie and protein targets. The ones already there are placeholders, not advice.
3. On the Measurements page, choose Female or Male. This also shows or hides period tracking.

---

## This is a notebook, not a doctor

Nothing here is medical advice, and that includes anything your AI writes. AI estimates and analyses can be wrong. No number in this tool replaces a real test or a real clinician, so if something in your data looks wrong, take it to someone qualified.

If you're tracking weight and food, it's worth knowing that tracking can tip into something harder for some people. If that's you, the [National Alliance for Eating Disorders](https://www.allianceforeatingdisorders.com/) runs a free helpline staffed by licensed therapists: **866-662-1235**. No insurance needed.

---

## License

Free to use, copy, modify and share. No warranty of any kind.
