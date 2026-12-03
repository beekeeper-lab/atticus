# Publish the daily AI brief to Beekeeper Lab

Status: draft, awaiting approval. Date: 2026-12-03.

## Goal

Add a public **Briefs** page to beekeeper-lab.com, alongside Courses, Writing and Presentations: a list of daily AI briefs, each linking to the full brief. Backfill the last 10 days once, then publish each new brief automatically every morning.

## Decisions already made

- Content is published as-is, under a disclaimer at the top: unverified, untrusted, an aggregation of news from multiple sources.
- One-time backfill of 10 days, then a daily process.

## Recommendation: a separate daily publisher, not a final step in brief.py

Two options for the daily step:

| | A. Final step inside `brief.py` | B. Separate publisher on its own timer (recommended) |
|---|---|---|
| Coupling | Atticus needs the website repo, Cloudflare credentials and a build toolchain | Atticus is unchanged; the publisher only reads the vault |
| Failure | A Cloudflare or git failure can fail or confuse the brief run, which is the thing you read at breakfast | A failed publish never touches the brief; it retries on the next run |
| Missed days | A missed publish is lost unless someone re-runs it | Idempotent: each run publishes everything in the vault not yet on the site, so it self-heals |
| Backfill | A separate code path | The same command with `--days 10` |

Recommendation is B. Backfill and daily run are one command, so the daily path is exercised on day one.

### Shape of B

- `scripts/publish-briefs.py` in the **website repo** (it owns the page format). Flags: `--days N` (default 3), `--dry-run`, `--no-deploy`.
- A systemd user timer on Forge, `beekeeper-briefs.timer`, at **07:30** daily, 30 minutes after the 07:00 brief. Unit files live in `atticus/ops/` next to the other timers.
- Each run:
  1. Read `reports/ai-brief-YYYY-MM-DD/` from the vault (path via env var) for the last N days.
  2. Skip any date already in `briefs.json`.
  3. For each new one: sanitise (below), write `briefs/<date>/index.html`, add a `briefs.json` entry from the brief's `meta.json` (title, date, summary).
  4. If anything changed: run `scripts/build-dist.sh`, deploy, then commit and push the website repo to `main` (deploy first so a failed deploy leaves git unchanged and the next run retries).
  5. If nothing changed: exit 0 quietly.
- On failure, send an ntfy alert and exit non-zero so `health-check` sees it.

## Website changes (beekeeper-lab_website)

Follows the existing presentations pattern (`talks.json` plus a Worker route).

1. **`briefs.json`**: manifest, same shape as `talks.json`: `slug` (the date), `title`, `summary`, `date`, `item_count`, `status: "published"`, `publish_at: null`. This reuses `isVisibleToPublic`.
2. **`briefs/<date>/index.html`**: the sanitised brief.
3. **`_worker.js`**:
   - `/briefs/` index route: reverse-chronological list, newest first, with date and one-line summary per entry. Search is optional for v1.
   - `/briefs/<date>/` route serving the static file.
   - `/briefs.json` public manifest, filtered like the others.
   - **Disclaimer injection with `HTMLRewriter`** on `/briefs/<date>/` responses, inserted right after `<body>`. Doing it in the Worker rather than baking it into each file means the wording is defined once, applies retroactively to every past brief, and cannot be forgotten by the publisher.
4. **Disclaimer on the `/briefs/` index** (same text, same component).
5. **Navigation**: add "Briefs" to `siteNav()` and the footer, and a fourth "door" on the homepage (`index.html`).
6. **`scripts/build-dist.sh`**: add `briefs` and `briefs.json` to `ASSETS`.
7. Docs: a short `BRIEFS-WORKFLOW.md`, modelled on `PRESENTATIONS-WORKFLOW.md`.

### Disclaimer text (draft)

> **Unverified aggregation.** These briefings are generated automatically from news, release notes and community discussion found across multiple sources. They have not been fact-checked or reviewed by a person, and may contain errors or omissions. Treat everything here as a pointer to the linked original sources, not as established fact. Not advice.

## Sanitising what gets published

The publisher copies `index.html` only, then:

- **Strips the audio-player block** (`<!--atticus-audio-->` up to its closing marker). Audit finding: 7 of the last 10 briefs embed a player whose link points at an internal path (`forge/atticus/docs/...`), which must not be public. Audio is out of scope for v1.
- **Does not publish** `covered.json`, `agent-stdout.txt`, `podcast-script.md`, `podcast.mp3`, `podcast.json`, or `meta.json` beyond the manifest fields above.
- **Fails closed** if, after stripping, the HTML still contains any of: `forge`, `wardog`, `plaud`, `/srv/`, `/home/`, `atticus`, `radar`, `ATTICUS_`, a private IP, or an `<iframe>`/`<form>`. A brief that fails is skipped, the run alerts, and the others still publish.
- Keeps the brief's own `<style>` and layout. Briefs are already self-contained and phone-first.

## One-time backfill

Run `publish-briefs.py --days 10 --dry-run`, review the list and the sanitiser output, then run it for real. The dry run prints each date, whether it passed the leak check, and what was stripped. This is the same code path as the daily run.

## Acceptance criteria

1. `/briefs/` lists the last 10 briefs newest first, each with date and summary, and shows the disclaimer.
2. Each `/briefs/<date>/` renders the brief with the disclaimer above it and contains none of the forbidden strings.
3. "Briefs" appears in the nav, footer and homepage.
4. The next morning's brief appears on the site by about 07:45 with no manual step.
5. Re-running the publisher with nothing new makes no commit and no deploy.
6. A simulated deploy failure leaves git unchanged and the next run publishes the missing brief.
7. A brief containing a forbidden string is skipped, the alert fires, and the other briefs still publish.
8. `brief.py` and the 07:00 timer are unchanged.

## Risks

- **Deploy credentials on Forge.** `wrangler` is not on PATH and I haven't confirmed that a Cloudflare API token exists on Forge. Without one, the daily deploy cannot run unattended (see open questions).
- **Unfact-checked content under the Beekeeper Lab name.** Accepted, mitigated by the disclaimer. The leak check does not catch factual errors.
- **Third-party material.** Briefs link and paraphrase. The new chinese-ai.news items are machine translations, so the brief skill already tells the model to cite originals and hedge quotes.
- **Worker complexity.** `_worker.js` is about 1,100 lines of hand-built HTML. The Briefs routes should copy the presentations handlers rather than refactor them.

## Open questions

1. **Deploy path.** Is there a Cloudflare token on Forge, and is deployment currently manual from another machine? If it's manual, the daily job can still commit and push, but someone has to deploy, or we set up Cloudflare's git integration for `main`.
2. **Search-engine indexing.** Recommend `noindex` for v1 (people with the link can read it, search engines don't index unverified content), and flip it later once you trust the output.
3. **Audio.** Recommend leaving the podcast off the public page for now. Publishing it needs the existing `/listen/` audio pipeline and its size cap.
4. **Quiet days.** Recommend publishing them like any other, since they're part of the record.

## Implementation order

1. Website: manifest, Worker routes, disclaimer, nav, `build-dist.sh`, docs.
2. `publish-briefs.py` with sanitiser and tests (strip, forbidden-string fail-closed, idempotence, date selection).
3. Dry-run backfill, review, real backfill, deploy.
4. Timer and service units, enable, watch the first scheduled run.
