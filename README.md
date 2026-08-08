# ABTalks — Redesign

**#ABTalksHackathon submission · Problem Statement 1: Redesign ABTalks**
Built solo by Ankita Kumari.

## The Situation

ABTalks runs a 60-day coding challenge for Indian college students. Students pick a track, build something every day, and maintain a public learning streak by submitting a GitHub commit and a LinkedIn post. Most students use the platform on their phones, late at night after college.

The product works — it just hasn't been designed. This is that redesign.

## What's built

Three required screens, mobile-first at 390px:

| Route | Screen |
|---|---|
| `/` | Landing page — first impression for a student who's never heard of ABTalks |
| `/dashboard` | Student dashboard — streak, today's task, progress, standing |
| `/day/12` | A single challenge day — task, checklist, proof-of-work submission |

## The signature idea: Recruiter Pitch Card

ABTalks' own stated purpose is to make students **visible to recruiters** — but the current platform never actually helps with that part. The dashboard now includes a **Recruiter Pitch Card**: a one-tap, auto-generated summary of a student's progress (days completed, track, top skill, consistency %) that they can copy straight into a LinkedIn bio or resume. It's a small feature that closes the loop between "doing the work" and "getting noticed for it" — the platform's real promise.

## Other thoughtful additions

- **Streak recovery nudge** — when a streak breaks, the UI offers a one-time recovery instead of just showing a dead `0`, since a missed day is the #1 dropout risk on any streak product.
- **30-day contribution heatmap** on the dashboard — a GitHub-style grid giving a quick visual read on consistency, fitting for a Data Science–leaning student base.
- **Live countdown** on today's task card, so the dashboard feels current rather than static.
- **Empty-profile state** for a brand-new student with no track chosen yet.

## Edge cases handled

- First day with no streak
- A missed day
- An empty/new profile

A small state switcher on the dashboard (Active / Missed day / Empty profile) lets you preview all three without needing separate accounts.

## Scope

- Mobile-first (390px), desktop as secondary consideration
- Mocked JSON data only — no auth, no real accounts, no production database
- Single self-contained HTML file — vanilla JS, no external framework dependency, no build step

## Tech

Plain HTML/CSS/JS with hash-based client-side routing (`#/`, `#/dashboard`, `#/day/12`). Fonts: Space Grotesk, Inter, JetBrains Mono (Google Fonts CDN). No frameworks, no backend.

## Run locally

Just open `index.html` in a browser — no build step, no server required.

## AI usage

Built with Claude. Full prompt history in [`PROMPTS.md`](./PROMPTS.md).
