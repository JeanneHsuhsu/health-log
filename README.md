# Health Log

A personal health log that runs entirely on your own computer. One HTML file, no account, no server, no subscription.

**[→ Open it](https://jeannehsuhsu.github.io/health-log/)**

Or download [`index.html`](index.html) and open it from your own hard drive. Both work the same way. It runs with the wifi off.

---

## What's in it

| | |
|---|---|
| **Daily** | Weight, food, calories, protein, exercise — with 7- and 14-day rolling averages, so you see the trend instead of the daily noise |
| **Measurements** | Seven body sites with a figure diagram, plus ratio analysis against real thresholds (WHO waist-to-hip, waist-to-height). Switchable for female or male |
| **Menu** | Meal planning with protein and calorie targets, and a staple-grain reference table |
| **Training** | A two-session plan scaled to your own bodyweight. Add, remove or rewrite any exercise |
| **Review** | A weekly comparison — this week against last — that tells you what actually changed |
| **Records** | Medications and supplements with schedules and doses; lab reports (PDFs and images) kept in one place; doctor visits with a running list of questions to ask |
| **Timeline** | Everything on one time axis, so you can see what lines up with what |
| **Diary** | Free-text entries with tags, searchable |
| **Treasure box** | Anything else worth keeping |

---

## Your data stays on your machine

This is the part worth checking rather than believing.

The page makes **one** network request: fetching the HTML file itself. After that, nothing. No analytics, no fonts, no CDN, no telemetry, no account to sign into. Your entries live in your browser's own storage, on your device.

Nothing is uploaded anywhere, because there is nowhere for it to go — there is no server behind this.

Open your browser's developer tools, go to the Network tab, and reload. You'll see it. Or read the source: it's one file, in this repository, and you can search it yourself.

*(One exception, for completeness: if you preview a PDF lab report inside the app, it loads a PDF rendering library. If that fails or you're offline, it falls back to your browser's own PDF viewer. Your file is never sent anywhere either way.)*

---

## Backing it up

There's an **export** button that packages everything — every entry, every uploaded file, plus a readable index — into a zip you keep. Nothing is locked in. If you stop using this tomorrow, you still have all of it in a format you can open without this tool.

Browser storage can be cleared by the browser. Export now and then.

---

## Making it yours

This is one readable HTML file. That's deliberate.

Hand it to Claude, ChatGPT, or whatever you use, and ask for whatever you actually need — different fields, different units, a tab for something I never thought of, the weight tracking taken out entirely. You don't need my permission and you don't need to know how to code. That's the intended use, not a workaround.

---

## This is a notebook, not a doctor

Nothing here is medical advice. No number this tool shows you replaces a real test or a real clinician — and a tool that only tells you what you want to hear isn't worth having, so if something in your own data looks wrong, take it to someone qualified rather than to the app.

If you're tracking weight and food, it's worth knowing that tracking can tip into something harder for some people. If that's you, the [National Alliance for Eating Disorders](https://www.allianceforeatingdisorders.com/) runs a free helpline staffed by licensed therapists — **866-662-1235**. No insurance needed.

---

## License

Free to use, copy, modify and share. No warranty of any kind.
