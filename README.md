# MIT Manipal Syllabus Finder

**Live site → https://tamper2005.github.io/MIT-Syllabus/**

A fun, vibe-coded side project I built for my own use. The MIT Manipal academic handbook is a huge PDF. This site turns it into something you can search, browse and track your progress through, from a phone or a laptop.

> **Unofficial.** This is a personal project, not affiliated with or endorsed by MIT Manipal or MAHE. The syllabi come from the 2025–26 and 2026–27 academic handbooks, and some may have been copied in wrong. For anything that matters, like exams or registration, check the official handbook.

## What it does

- **Search** about 1,900 courses (705 in 2026–27, 1,198 in 2025–26) by course code, title or a topic inside the syllabus.
- **Browse by programme:** pick a B.Tech branch and jump straight to a semester or its electives. The first-year physics and chemistry cycles are covered too.
- **Read a syllabus:** each course shows its full topic list, L-T-P and credits, reference books, the programmes it belongs to, and the handbook page it came from.
- **Track your prep:** tick off topics as you study them. Each course shows a "% covered" bar.
- **Save** the courses you care about, and **compare** up to 4 programmes side by side.
- **Copy or print** a syllabus, switch between **day and night** themes, and change **handbook year** whenever you like.

Your ticks, saved courses and settings stay in your own browser (`localStorage`). There's no account and no server: it's one HTML file plus some JSON.

## Run it locally

The page loads its data with `fetch()`, so it has to come from a web server. Opening `index.html` straight from disk won't work.

```bash
python -m http.server 8000
# then open http://127.0.0.1:8000/
```

Any static server works (`npx serve`, the VS Code Live Server extension, and so on).

## How it's built

| File | What's in it |
|---|---|
| `index.html` | The whole app: markup, CSS and plain JavaScript. No framework, no build step. |
| `courses-YYYY.json` | Every course in that year's handbook. |
| `programmes-YYYY.json` | Each programme, its semesters, and the course IDs in each one. |
| `mark-day.png`, `mark-night.png` | Background watermark images for the two themes. |

A course entry looks like this:

```jsonc
{
  "id": "SMS1101",                  // unique key, referenced by programmes
  "c":  "SMS 1101",                 // course code as printed
  "t":  "Engineering Mathematics I",
  "l":  [3, 1, 0, 4],               // lecture, tutorial, practical, credits
  "b":  "Computing Inverse of a matrix…",  // syllabus text
  "r":  ["Kreyzig E, Advanced Engineering Mathematics…"],  // references
  "pg": 8,                          // page in the handbook
  "pr": ["fy26-core"],              // programmes that include it
  "s":  "SM"                        // department prefix
}
```

Pushing to `main` redeploys the site on GitHub Pages within about a minute.

## Where this could go

Right now this is a **syllabus outline**. The plan is to grow it into **full course material** built on that outline, so every topic you tick off links to something you can study from:

- [ ] Notes and explainers for each syllabus topic
- [ ] Past exam papers matched to their courses
- [ ] Hand-picked videos, lecture slides and practice problems for each unit
- [ ] Lab manuals and experiment write-ups for lab courses
- [ ] A revision mode that turns the topics you haven't ticked into a study plan

The data is already split into courses and topics, so each of these is mostly a matter of adding fields to the JSON and a section to the course page.

## Contributing

Found a wrong syllabus, a missing course, or have notes for a subject? Open an issue or a pull request. Corrections to the data are the most useful thing you can send.
