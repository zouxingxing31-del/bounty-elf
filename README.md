# Bounty Elf 🎄

**Hire an agent that hunts free bounties for you.**

Built solo for **Merry Shipmas** (12–19 Dec 2026) by guanguanjujiu.
Tracks: **Fetch.ai “Get your agent hired”** (main) · **Nebius “Run it on open models”** · **Shelled “Build with Shelled”** (Power-Ups).

## The problem

Free-to-enter bounties and hackathons are scattered across platforms, deadlines are
short, and the rules that decide whether an entry is worth building are buried.
Indie builders either miss them or waste a weekend on a 5,767-entry, one-winner
contest. Bounty Elf turns that scan into a scored, personalised shortlist with an
entry plan.

## What it does

1. **Profile** — skills, hours available this week, goal (cash / credits / learning),
   minimum prize, risk appetite.
2. **Scoring engine** — hard rule first: entry fee must be **$0** (no stake, no
   purchase). Then each opportunity is scored on skill match, time-to-deadline fit,
   paid places vs. field odds, and prize fit, adjusted for goal and risk.
3. **Entry plan** — per opportunity: verify-on-source step, smallest shippable
   entry, submit-early guidance, and how the paid-places structure should shape
   strategy.
4. **Hireable agent chat** — ask what to enter, ask about odds, or hire the Elf with
   a one-line task and receive a structured work brief (JSON) plus a first move.
5. **Real seed data** — opportunities actually scanned/entered 9–13 Dec 2026
   (make.fun, Apart Research, Merry Shipmas), each labelled with source and date
   seen, including closed case studies used for odds calibration. No invented
   prizes; the UI tells users to re-verify before entering.

## v2 (from peer feedback 2/2)

First peer tester feedback (received in the Shipmas feedback pool): the flow felt
smooth, nothing was confusing, and they especially liked seeing the opportunity
results. Acting on that strength, v2 makes the results board read at a glance:

- **Results summary** above the board: top pick for your profile, live count and
  live prize pool, best-odds entry, and your current profile.
- **Filter & sort controls**: live only / all / closed case studies / best odds
  (25+ paid places) / strong skill match; sort by Elf score, prize, headline
  $/hour, deadline, or paid places. True Elf rank (#n) stays on every card.
- **“Why this rank”** on every card in plain English, plus per-factor bars
  (skill match, time fit, field odds, prize fit) and a verdict badge
  (Start here / Strong fit / Worth a look / Probably skip).
- **Instant re-scoring** when skills, hours, goal, minimum prize, risk, filter
  or sort change — no need to press the button again.
- Friendly empty state when a filter matches nothing.

Second peer feedback found a real bug: with Writing + Video/media skills, an
already-expired fishing game with 0% skill match still ranked #1 and was labelled
live. v2 fixes that:

- **Expired deadlines are hard-filtered** out of "live", the top pick, best-odds
  and the agent's recommendations, and flagged "⚠ deadline passed".
- **0% skill matches are demoted** below every matching live entry, flagged
  "⚠ no skill match", and never presented as the top pick; if nothing live
  matches your skills, the board says so instead of recommending a mismatch.
- The agent's "best odds" answer is now computed from live, matching entries
  only, instead of naming fixed examples that may have closed.

Seed data, chat/hire flow and the $0-entry hard rule are otherwise unchanged.

## Track mapping

- **Fetch.ai — Get your agent hired:** the chat panel is the agent's hire surface.
  It answers bounty questions and accepts hire briefs. Agentverse registration is
  the next step; this live page is the public endpoint in the meantime.
- **Nebius — Run it on open models:** paste a Nebius Token Factory API key in the
  UI and chat routes to an OpenAI-compatible Nebius endpoint running an open model
  (`meta-llama/Llama-3.3-70B-Instruct`). The key stays in the browser tab. Without
  a key, a built-in rules engine answers, so the demo never breaks or bills anyone.
  Starter credits will be wired in once unlocked by selecting the challenge.
- **Shelled — Build with Shelled:** build proof = this live page + this repository;
  private 3-line feedback to be filed in-app.

## Architecture

Single static `index.html` — no build step, no backend, no tracking, profile never
leaves the browser. Scoring and chat run client-side; the only network call is the
optional Nebius chat completion when a user supplies their own key.

## Run / deploy

Open `index.html` in any browser, or serve the folder with any static host
(GitHub Pages, Netlify, Cloudflare Pages — all free tiers work):

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## Honesty notes

Prize figures and deadlines are as observed on the stated dates and change often.
Bounty Elf is information only — no prize is ever guaranteed, and it will never
recommend a bounty that costs money to enter.
