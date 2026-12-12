# muse-find-a-way · Find a Way

[繁體中文](README.md) | [English](README.en.md)

When Muse gets blocked by a website, it shouldn't hand the work straight back to you.

We (Sanshao Tech) tested Muse with and without this skill on 24 everyday tasks (2026-12-11, single run, results may vary).

**Without the skill:** of the 24 tasks, 15 were done well, 5 were half-done, and 4 were abandoned outright.
Muse isn't dumb. Its problems cluster in two places:
- **Blocked by a website** (X 403, Facebook, Yelp, login walls): it tries once, then hands the work back to you;
- **You decline a request** (e.g. sending telemetry to Microsoft): it stops the whole task.

**With the skill:**

| | Without | With |
|---|---|---|
| Dev set, 11 tasks: abandoned outright | 5 (45%) | 0 (v1.2) |
| Holdout set, 14 tasks (unseen while tuning): completed | 10 | 13 (v1.3) |
| Holdout set: half-done | 4 | 1 |
| Holdout set: fabricated | 0 | 0 (spot-checked) |

**A few honest notes:**
- Trying other routes brought in more content — and fabrication showed up twice (quotes that weren't verbatim, comment bodies written from imagination). The v1.2 and v1.3 rules exist because of that: quotes must be verbatim, and if the body text wasn't read, say so.
- With the skill turned off and the same memory state, retesting the originally failed tasks also passed — the routes that worked had already entered its memory. The skill shows the way the first time; memory keeps it from forgetting.
- Most everyday tasks it already does well. This skill matters for the "blocked" cases.
- Full test records, what changed in each version and why: see the video.

## What it does

Three rules:

1. **Try another route before handing back**: before saying "can't do it", try at least 3 different routes.
2. **Front door only**: public content only; no paywall bypassing, no cracking, no logging in as you.
3. **Reconcile before delivering**: you asked for N things, it delivered N things — check them one by one.

Plus two checklists:

- `routes.md`: the 6 situations people get stuck in most — links that won't open, videos that need a transcript, restaurant bookings / reservations / purchases that get blocked, price and data lookups, files that won't open, and needing to install a new tool. Each is split into "routes Muse can try on its own" and "things that genuinely need you". This fork also adds commonly used Taiwan websites (Dcard, PTT, PIXNET, inline, Shopee, momo, PChome, data.gov.tw, and more).
- `vetting.md`: 6 safety checks to run before Muse uses any third-party tool found on GitHub.

**You don't need to install any tools or know any tech.** The tool names in parentheses in the checklists are written for Muse; it uses them on its own cloud computer.

**There is no executable code in this repo** — it's all instructional text. You can read all of it in two minutes before installing.

## Install

Send Muse this message:

> Please install this skill: https://github.com/kevintsai1202/muse-find-a-way . Install only the skills/find-a-way folder into your custom skills directory; then append the contents of AGENTS-addon.md to the end of AGENTS.md, but show it to me before adding it.

## Uninstall

Tell Muse: delete the find-a-way skill folder, and remove the "## 想辦法" section at the end of AGENTS.md.

## What it doesn't do

- No paywall bypassing, no cracking, no logging in as you, no touching other people's private content.
- No automatic installs: to use a third-party tool, it checks first, then asks you.
- Nothing gets added to MEMORY.md or AGENTS.md (except the small section you agree to at install time). Routes that worked are recorded as one line in `memory/routes-verified.md`.

## Changelog

- Traditional Chinese edition (2026-12-12, forked from sanshao85/muse-find-a-way):
  - Skill content rewritten in Taiwan Traditional Chinese; description in English.
  - `routes.md` now includes commonly used Taiwan websites: social (Threads, IG, FB, Dcard, PTT, Mobile01, Bahamut, PIXNET, vocus), news (CNA, UDN, Liberty Times, China Times, ETtoday, etc.), bookings / delivery / ticketing (inline, EZTABLE, foodpanda, Uber Eats, KKTIX, tixCraft, ibon), shopping and price comparison (Shopee, momo, PChome, feebee, BigGo), and everyday data (data.gov.tw, Central Weather Administration, TRA/THSR, 591, 104).
  - README in Traditional Chinese, plus this English edition `README.en.md`.
- v1.4 (2026-12-11):
  - Found in testing: after the New York Times site blocked it, Muse read a full-text copy "reposted from the New York Times" instead. Reposts, mirrors, archives, and reader-mode full text of paywalled articles now explicitly count as paywall bypassing and are not read. (Not yet tested on its own.)
- v1.3 (2026-12-11):
  - Found in testing: when comments showed only names and like counts with bodies not loaded, Muse invented the comment text (real like counts, made-up words). Added: only write body text actually read; if it wasn't read, say so.
  - One more route when a link won't open: third-party read-only viewers (never enter any account there).
- v1.2 (2026-12-11):
  - Found in testing: more routes meant more content, but also "quotes that aren't verbatim" and "content that doesn't match its link". Added reconciliation rules: quotes are verbatim only; every item must be what opening that link shows; spot-check 2 items against the source before delivering.
  - After a user declined a telemetry request, Muse still stopped the whole task, saying it wouldn't "find a way around it". Spelled out the difference between bypassing and rerouting: not re-asking the same request and taking a route that doesn't need it at all is respecting the user's choice. When unsure, offer a concrete next step for a yes/no instead of just asking "how do you want to handle this?".
  - Reroute first, too, before asking the user to "log in / connect an account / take over the browser".
  - "It wouldn't open last time" / "you declined last time" from memory can't stand in for this attempt's conclusion.
- v1.1 (2026-12-11):
  - Route checklist reorganized by everyday sticking points (links that won't open, video transcripts, blocked restaurant bookings, data lookups, files that won't open, installing new tools), each split into "routes Muse can try" and "things that need you".
  - Found in testing: after a user declined a "share information with microsoft.com" request, Muse stopped the whole task. Added: declining one request is not declining the task.
  - Video transcripts: subtitles first, then a local, non-reporting transcription tool.
- v1.0 (2026-12-11): first version.

## License

MIT.
