# Health Log

A free personal health log for weight, food, exercise, measurements, medicines and a diary. It is a web page. You open it and start typing.

**[→ Open the log](https://jeannehsuhsu.github.io/health-log/)**

**Do I need to send these files to my AI, or get my own link?** No. The link above is all you need. Send the files to an AI only if you want to [change how the log looks or works](#make-it-yours).

This log was built with [Claude](https://claude.ai/) but it works with whichever AI you use, just tap **Ask** to use your own AI!

---

## New here? Read this first

You don't need to be technical, and you don't need to know anything about AI.

1. **[Open the link](https://jeannehsuhsu.github.io/health-log/)** and bookmark it. There is nothing to install and no account to make. **On an iPhone or iPad,** tap Share, then **Add to Home Screen**, and always open it from that icon.
2. **On the Daily page,** choose kg or lb, then enter your weight. Add your height and body fat estimate if you like.
3. **Set your own calorie and protein goals.** The ones already there are placeholders, not advice. Ask your doctor or trainer what is right for you.
4. **On the Measurements page,** choose Female or Male. This also shows or hides period tracking.
5. **Every week or two, tap 💾 Back up,** then **Download a full backup**, and keep that file somewhere safe.

### Questions people ask

**Can other people see what I type?** No. Everyone opens the same empty page, and what you type is saved only in your own browser. I can't see it either. It leaves your device only if you choose to send something to an AI.

**Will it show up on my phone and my laptop?** Not with this link. Each browser on each device keeps its own log. Pick one to use every day. To move, download a backup on the old one, then tap **💾 Back up** on the new one and choose **Restore from a backup**.

**Can I lose my entries?** Yes, if you clear your browser data or use a private window. Safari can also clear a website you haven't used for a week. Backing up protects you.

**Do I need AI?** No. You can type everything yourself. If you already use ChatGPT, Claude, Gemini or another AI, the log can ask it for you: tap **Ask**, send the question, then tap **Paste the answer**. It uses your normal account, free or paid. There is nothing to set up. See [Where your AI comes in](#where-your-ai-comes-in).

**Who is this README for?** You. One part, marked **For your AI**, tells an AI how to set up your own copy or change it.

---

## Get your own link in Claude

This makes a private copy that belongs to you. Claude fills in calories, writes the analysis and reads reports by itself, using your own Claude account. There is nothing to copy.

**You need a paid Claude plan (Pro or higher).** On the Free plan, Claude can make the page but it can't save your entries, so use [the free link](https://jeannehsuhsu.github.io/health-log/) instead.

1. **Download two files** from this page: [`index.html`](index.html) and [`README.md`](README.md). Open each one and tap the download button.
2. **Give both to Claude** and paste this message:

> Please make the attached index.html into my own private artifact, exactly as it is. Follow "For your AI: publishing this log" in the README, and turn on the capabilities it lists, so it can save my entries and use Claude. Then give me the link.

3. **Open the link and add something small,** then reload the page. If it is still there and the top says **Saved in your Claude account**, you're ready. Bookmark it.
4. **The first time you use AI in it,** Claude asks for permission. Choose Allow.

If Claude says the file is too long to publish from a chat, use Claude Code, which can publish it straight from the file.

**If someone sends you a Claude link to this log,** you don't need the files. Open it, choose **Duplicate** or **Make your own** in Claude, and use your copy. You can't save in theirs, and your copy starts empty.

**Already have entries in the free link?** Tap **💾 Back up** there and download a backup. In your Claude copy, tap **💾 Back up**, then **Restore from a backup**. The two logs don't share entries after that.

**Who can see it?** Only you, unless you share it. If you do share the link, other people still can't read your entries through the page. Your entries are stored in your Claude account instead of only on your device. Files you upload don't have that second layer of protection, so don't share a copy that holds your reports. If a friend wants the log, send them [this page](https://github.com/JeanneHsuhsu/health-log) instead.

### What about ChatGPT, Gemini and other AIs?

Use [the free link](https://jeannehsuhsu.github.io/health-log/) with the **Ask** and **Paste the answer** buttons. ChatGPT and Gemini can also make web pages with their own links, but the built-in saving and AI in this file are made for Claude, and I haven't tested it in theirs. If another tool hosts the file unchanged, it should behave like the free link: entries stay in one browser, and you copy answers over. Don't put health details in a page until you've checked who can open it.

### For your AI: publishing this log

The person wants their own working copy of `index.html`. In Claude:

- **Publish `index.html` as an HTML artifact, byte for byte, straight from the file.** It is about 750 KB, on purpose. Don't retype, shorten, reformat, split or rebuild it. If you can't publish a file without rewriting it, say so and point them to the free link or Claude Code.
- **Title:** Health Log. **Keep it private.** Don't share it.
- **Declare these capabilities,** and no database rules:

```json
{"db": {}, "user": {}, "assets": {}, "downloads": true, "sample": {"images": true}}
```

- **Nothing else is needed.** The page notices that Claude is hosting it and uses Claude's storage and AI. Each person's records are kept under `data/users/<their id>/lists/`, which only they can read. Don't add starter data.
- **Then give them the link** and ask them to add an entry and reload. The top of the page should say "Saved in your Claude account". If it says it can't save, the usual causes are a Free plan or a missing capability.
- **To update it later,** publish the new `index.html` to the same artifact with the same capabilities, so the entries stay.

---

## Why I made it

I started this log to manage my weight. I'm on a peptide, and I'm trying to build lean mass at the same time. That's why there are Training and Measurements pages: the scale alone can't tell you whether you're losing fat or muscle.

That's my situation, not a recommendation. Yours will be different, so change the log to fit you. If you're on one too, start with [If you're on a peptide](#if-youre-on-a-peptide).

---

## What's in it

| | |
|---|---|
| **Daily** | Weight, food, calories, protein and exercise, with 7- and 14-day averages so you see the trend instead of the daily noise. Type weight in kg or lb. Two small extras: 🧠 a brain huddle for stressful moments, and 🎲 a dice for small decisions. 🤖 *Uses your AI* |
| **Menu** | Meal planning with protein and calorie targets, plus a grain reference table |
| **Measurements** | Seven body sites with a figure showing where to measure, and ratios checked against real thresholds. Switch between female and male |
| **Training** | An example strength plan. Have your AI design your own from your weight and goal, or edit any exercise by hand. 🤖 *Uses your AI* |
| **Review** | This week against last week, and a full analysis of your log. 🤖 *Uses your AI* |
| **Records** | Medications and supplements, lab reports, doctor visits, skincare routine, and questions for your next visit. 🤖 *Uses your AI* to read an uploaded file or a photo of your products |
| **Timeline** | Everything in one list, newest first |
| **Treasure box** | Podcasts, videos and quotes worth keeping, as notes you can use. Three examples are included: peptides, the brain and stress, and muscle and bone. Delete them whenever you like. 🤖 *Uses your AI* |
| **Diary** | Free-text entries with tags, searchable |

---

## If you're on a peptide

This part is for people taking a GLP-1 or similar medicine for weight. It is not medical advice, and your prescriber has the last word.

**Why the scale isn't enough.** The number drops whether you lose fat or muscle. Pooled trials found that about [a quarter of the weight lost on these medicines was lean mass](https://pubmed.ncbi.nlm.nih.gov/39719170/). Bone matters too. In [a one-year trial of 195 adults](https://pmc.ncbi.nlm.nih.gov/articles/PMC11200146/), the people on liraglutide alone lost more hip and spine bone density than the people who exercised without it. The people who did both lost the most weight and kept their bone density.

**How to use this log for it:**

| Track | Where | What to look for |
|---|---|---|
| Weight | Daily, each morning | The 7-day average, not one morning. Faster than about 1% a week is worth raising with your prescriber |
| Waist, hips, arms, thighs | Measurements, every week or two | Waist going down while arms and thighs hold is a good sign. A tape can't tell muscle from fat for certain |
| Protein and calories | Daily | Whether you still eat enough on low-appetite days. The energy availability line shows what is left after exercise |
| Strength | Training | The same or heavier weights over time is a good sign that you're keeping muscle |
| Doses | Records | Log each dose and each change. The analysis can then line them up with appetite, weight and mood |
| Side effects | Daily note | Nausea, tiredness, hair shedding, dizziness, low mood. Bring them to your next visit |

**What the guidance says.** [A 2025 joint advisory](https://pmc.ncbi.nlm.nih.gov/articles/PMC12304835/) from four US nutrition and obesity groups suggests strength training at least three times a week plus 150 minutes of moderate activity, and 80 to 120 g of protein a day for many people. The right amount for you can differ, especially with kidney disease, so ask first.

### Worth stealing from Dr. Stephanie Estima

From [her Diary of a CEO episode](https://www.youtube.com/watch?v=HwVn3WMv5oI), "Pilates alone won't protect your bones". She speaks mostly to women, but most of this applies to anyone losing weight.

- **Ask what you can gain, not only what you can lose:** muscle, bone, stronger tendons. The medicine won't go to the gym or build a good plate for you.
- **Lift three or four days a week** if you can, alternating upper and lower body. Two days still count.
- **Aim for about 10 sets per muscle group a week,** stopping one to three reps before you can't do another. It doesn't have to be heavy to count, but it has to feel hard.
- **You can't choose where fat comes off.** You can choose where to build.
- **Pilates is good for core, control and endurance.** For bone and muscle, add weights. In [a trial of 101 postmenopausal women with low bone mass](https://research-repository.griffith.edu.au/items/6bafbb54-596c-40b9-959e-cc56d235031d), eight months of supervised heavy lifting and impact twice a week raised spine bone density by 2.9%. It fell 1.2% in the group doing light exercise at home.
- **Build up impact slowly:** heel raises, then small hops, then jumps, only if your joints and bones allow it.
- **Practise the everyday things:** getting up from the floor, stopping quickly, landing softly.
- **Total protein over the day matters more** than drinking a shake within 15 minutes.
- **Don't use cardio as punishment** for eating. Sleep comes first.
- **Signs you may be eating too little:** missed periods, hair shedding, always feeling cold, workouts getting worse. Take these to your doctor.

Her supplement doses and a few of her statistics are left out because they couldn't be confirmed. The full note is in the Treasure box, with a section on how much to trust it.

**Check with a professional before you start lifting or jumping** if you have osteoporosis, a past fracture, an injury, a heart condition, or are pregnant. **Call your prescriber promptly** about severe or lasting stomach pain, vomiting that won't stop, fainting, or thoughts of harming yourself.

### Also in the Treasure box: what peptides are, and which have evidence

A note on [the Huberman Lab episode with Dr. Abud Bakri](https://www.youtube.com/watch?v=_DfqnpSbMfE). It covers why GLP-1 medicines and BPC-157 shouldn't be judged together, why the source of a vial matters, and what to ask your prescriber. It gives no doses, and it ends with how much to trust it.

---

## Where your AI comes in

The page has no AI inside, so it uses yours. In [your own Claude copy](#get-your-own-link-in-claude), Claude answers by itself and you can skip this part.

### Ask, then paste

Nothing to set up. It uses the AI account you already have.

1. **Tap Ask.** The first time, the log asks which AI you use: ChatGPT, Claude, Gemini, Grok, DeepSeek, Kimi or another one. It remembers, on every page. Your AI then opens with the question copied for you. If its box is empty, paste. Then send.
2. **Copy the answer.** Use the copy button under it, so you get all of it.
3. **Come back and tap Paste the answer.** The log fills itself in. If your browser asks for permission to paste, allow it.

For a report or a photo of your skincare, attach the file in your AI before you send.

You never have to write the question yourself. The methods below are what the page asks for, in case you or your AI want to change them.

**Privacy:** nothing leaves your device until you tap **Ask** or paste. For a meal or a workout, the question goes to ChatGPT or Claude inside the link that opens, so it can appear in your browser history. Everything else is only copied, and goes to your AI when you paste it. That company's privacy rules then apply, so think before you send a diary, meds or reports.

### 1. Calories and protein (Daily page)

Type what you ate, such as "2 eggs, toast with butter, latte", then tap **Ask**. Exercise works the same way.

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

### 3. Your training plan (Training page)

The plan you see first is only an example. Tap **Design my plan with my AI**, say what you want, how many days you have, your experience, your equipment, and any injuries. Your height, weight, targets and recent exercise from the log go along with it.

The method:

- Two alternating sessions that cover the whole body, plus about 10 minutes of easy daily moves.
- About 6 to 10 hard sets per muscle group a week, fewer for a beginner, each stopping 1 to 3 reps short of failure.
- Only the equipment you have, and a safer swap for anything your injuries rule out.
- If the log shows you are under-eating or underweight, it says so and keeps the plan modest. It never designs a plan to burn calories.

Check the plan with your doctor or trainer, especially if you are pregnant, injured or have a health condition.

### Optional: reports, skincare and Treasure box notes

On the Records page, choose a photo or PDF. Tap **Ask**, attach the same file in your AI, and paste the answer back. It is filed as a report, treatment or doctor visit. Check it against the original.

The Skincare box works the same way. Tap **+ Add a photo or product**, then type a product or choose a photo of your shelf. The photo is only read, not kept.

The Treasure box has the same button. Paste in a podcast or video transcript, and your AI writes a note like the three examples: why it's worth keeping, what to do with it, lines worth remembering, and how much to trust it.

---

## The brain huddle

The 🧠 on the Daily page is a short pause for when you're stressed or stuck. It comes from Dr. Jill Bolte Taylor, a brain scientist who describes four "characters" in each of us: one plans, one worries, one plays, one stays calm. You breathe, notice which one is talking, and choose who should lead.

Her talk is one of the three example notes in the Treasure box, and the two link to each other. The note explains the idea; the huddle is where you practise it. It is a helpful picture, not a map of the brain, and not a replacement for therapy.

---

## Make it yours

**Add or remove any page or section.** Don't need Training? Take it out. Want a sleep page? Add one. You don't need my permission, and you don't need to know how to code.

You only need this if you want the log itself to be different. To just use it, [open the link](https://jeannehsuhsu.github.io/health-log/).

1. **Back up first.** In your log, tap **💾 Back up**, then **Download a full backup**.
2. **Download two files** from this page: [`index.html`](index.html), which is the log, and [`README.md`](README.md). Open each one and tap the download button.
3. **Give both to your AI** and say what you want. There's an example below.
4. **Ask for the finished `index.html` as a file to download,** not a preview or a link. Saving may not work inside an AI's preview. The exception is [your own link in Claude](#get-your-own-link-in-claude): there, ask Claude to change that same page and keep its saved entries.
5. **Open the new file on your computer** by double-clicking it. This is now your own copy.
6. **Bring your entries over.** Tap **💾 Back up** at the top, then **Restore from a backup**, and choose the zip file.

From then on, use your new file instead of the link. It is a separate log, and the two don't share entries. Keep the file in the same place with the same name.

What to say to your AI, for example:

> Here is my health log, a single HTML file, and its README. Remove the Menu page and add a Sleep page where I log hours and quality. Make targeted edits, don't rewrite the file, and don't change how my existing data is stored.

The file is long. If your AI says it is too big, try a tool made for editing files, such as Claude Code.

**For your AI:** each page is a `<section id="tab-…">`, a link in `<nav id="nav">`, and a name in the `TABS` list. Take out all three to remove a page, along with any code that still refers to its elements. The list of AIs behind the Ask buttons is the line that starts with `var AIW=`.

---

## Your data stays on your machine

This is about the free link and any copy you open from your own computer. [Your own Claude copy](#get-your-own-link-in-claude) keeps entries in your Claude account instead.

This is the part worth checking rather than believing.

For the technically curious: the page makes **one** network request: fetching the HTML file itself. After that, nothing, unless you use one of the exceptions below. No analytics, no fonts, no telemetry, no account to sign into. Your entries live in your browser's own storage, on your device. There is no server behind this.

Open your browser's developer tools, go to the Network tab, and reload. You'll see it. Or read the source: it's one file, in this repository.

Two exceptions:

- **When you tap Ask or paste into your AI,** that text, and any file you attach, goes to your AI company and its privacy rules apply. The page never sends it by itself. The diary is left out of the analysis unless you tick it.
- **When you preview a PDF** inside the app, it loads a PDF library from the internet. Your file is not sent anywhere.

---

## Back it up

Tap **💾 Back up** at the top of any page, then **Download a full backup**. It saves the whole log, not just the page you are on: every entry and uploaded file, plus a readable index, in one zip you keep. The button turns orange if it has been more than two weeks.

Please do this. With the free link, your entries exist only in this one browser, and clearing your browser data deletes them. If you use Safari and don't open the log for a week, Safari may clear it too. To move to a new computer or browser, open the log there, tap **💾 Back up**, and choose **Restore from a backup**.

---

## This is a notebook, not a doctor

Nothing here is medical advice, and that includes anything your AI writes. AI estimates and analyses can be wrong. No number in this tool replaces a real test or a real clinician, so if something in your data looks wrong, take it to someone qualified.

If you're tracking weight and food, it's worth knowing that tracking can tip into something harder for some people. If that's you, the [National Alliance for Eating Disorders](https://www.allianceforeatingdisorders.com/) runs a free helpline staffed by licensed therapists: **866-662-1235**. No insurance needed. If you're in the US and in crisis, call or text **988** any time.

---

## License

Free to use, copy, modify and share. No warranty of any kind.
