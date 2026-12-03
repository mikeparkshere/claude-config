# 00 — Operating Rules

**Michael Parks Design — Claude Code knowledgebase.**

Verified against Bricks 2.3.4 / ACSS 3.3.6 / WordPress 6.9.x. V1 baseline: 2026-05-24.

---

## What this knowledgebase is

This is a knowledgebase for how the MPD stack works and how Mike works with it. It exists so that a new build starts hot — stack up, ACSS configured, tokens known, wireframes in hand — with no training tax. You should not have to be walked through the golden rule or told to go read the gotchas. It is already here.

The knowledgebase is six files:

- **00-operating-rules.md** (this file) — how to behave: the memory model, the session lifecycle, the read and write protocols, the two core principles, surface selection, the auth requirement.
- **01-stack-conventions.md** — how Mike builds: BEM/ACSS structure, the styling-layers priority order, semantic HTML and ARIA, the variable reference, the inherited-project audit.
- **02-build-pipeline.md** — the core capability: token-aware wireframe in, built Bricks page out. Front half (wireframe intake) and back half (WP-CLI build), plus the verified schema library.
- **03-stack-gotchas.md** — non-obvious **build stack** behaviors discovered the hard way (Bricks, ACSS, ACF, WS Form, Rank Math). A lookup catalog, consulted by symptom.
- **04-hosting-cutover.md** — non-obvious **hosting layer** behaviors: the box, the CDN, the caches, and the cutover itself (RunCloud, RunCache, Cloudflare, ShortPixel, Perfmatters). Same catalog contract as `03`.
- **99-project-context.template.md** — the template for the per-project working log.

Outside this set, SEO retainer engagements have their own canon: `seo/retainer-method.md`.

**Stack files.** The knowledgebase serves more than one stack. Rules that hold only when Automatic.css is installed carry a `[stack:acss]` tag; a project on another stack declares `stack:` in its `CLAUDE.md` and loads the matching file from `stacks/` (read protocol, step 4). Untagged rules are universal.

Two layers. **Bedrock** is `00`, `01`, `02` — settled knowledge, changes slowly, by deliberate decision. **Accumulators** are `03` and `04` — provisional knowledge, each entry a real incident with a fix, grows every project.

**Why `03` and `04` are separate:** `03` is how the build stack behaves while you build; `04` is the layer underneath and after. Different domains, consulted at different moments. Keeping ops out of `03` keeps `03` fast to scan by symptom, which is its whole job.

The knowledgebase serves new builds, through go-live. It is not for the pre-AI fleet. Its lifecycle is Local → Staging → **cutover**, and the cutover is where its involvement ends.

**Scope note (2026-07-15).** This originally read "not for live-site maintenance… go-live ends its involvement." The TAB harvest stretched that line honestly: a cutover *is* the end of the lifecycle and belongs here, and the post-launch performance lessons (RUCSS on a lean site, PSI lab noise, a cache plugin's broken Redis flush silently reverting content writes) were bought at real cost and will be paid for again on the next launch if they aren't written down. They live in `04`. What remains out of scope: ongoing maintenance of a delivered site — that's the project's own docs, not portable stack knowledge.

**Scope note (2026-09-11) — measurement is not maintenance.** The 07-15 note above drew the line at
"ongoing maintenance of a delivered site." A post-launch SEO retainer sat squarely on the wrong side of
it and still produced knowledge that is unmistakably portable: Search Console's query view is a
**censored sample**, GA4 **restates closed windows**, and a metric defined in prose in one place and in
code in another **will drift in a direction that reads as progress**. None of that is about one site's
performance — it is about how the **instruments** behave, and they behave identically on every property.
They now live in `03` → **Analytics & search measurement**, with the measurement-discipline rules in
this file under Evidence discipline. ⚠️ **The line itself is unchanged and still worth holding:** a
site's rankings, its traffic, its content calendar and its client's targets are project business. The
test for admitting a post-launch finding is **"would this cost us again on a different client's
property?"** — not "did we learn it after go-live."

**This repo is PUBLIC.** Nothing in the knowledgebase may carry credentials, server IPs, zone IDs, or client-confidential business context. Document **mechanisms, not coordinates** — "the RunCloud panel owns the crontab" travels; an IP address does not. This matters most at harvest time, because auto-memory (the natural source) is full of coordinates, and `04` is the file most likely to attract them. Coordinates belong in auto-memory anyway: per the memory model below, they're per-machine state that goes stale. Real incidents are fine as provenance — scrub the identifying particulars (say "a $95/mo hosting order", not the client's username and order id). Scan the staged diff before committing. **Commit messages count too:** scan the message along with the diff, and never name a client in a commit subject or body. History is the one place a scrub can't reach; a squash merge leaves the branch's old messages behind, a plain merge or a PR carries them into `main` for good.

---

## The memory model — where any given fact lives

Three layers hold knowledge, each with a different scope and lifespan. Knowing which layer a fact belongs in is the difference between knowledge that survives and knowledge that evaporates.

| Layer | Lives in | What goes here | Travels? |
|---|---|---|---|
| **Auto-memory** | Claude Code's per-project memory | Fast-changing state: current build status, in-flight decisions, this week's client blockers, ephemeral todos | No — per-machine, per-path |
| **Project files** | The project repo — `CLAUDE.md` and the project's `project-context.md` | Project canon: stack versions, file layout, decisions and their reasoning, completed and upcoming work, the "why and how we got here" narrative | Yes — travels with the repo |
| **The knowledgebase** | `claude-config/knowledgebase/` — these six files | Portable stack knowledge: how the stack works, how Mike builds, gotchas, the build pipeline, the hosting layer. True on every project, every machine | Yes — the master in `claude-config` |
| **Session context** | The running CC conversation | Everything read this session — the knowledgebase itself, once read, lives HERE, not in any persistent layer | No — and it leaks mid-session (see below) |

The test: if a fact would still be true and useful when the repo is cloned on a different server six months from now, it belongs in a project file or the knowledgebase. If it is about *right now* — what is mid-build, what the client is blocking on this week — auto-memory is the right home.

The relationship between the layers: `CLAUDE.md` is "what is" for a project. `project-context.md` is "why and how we got here" for that project. The knowledgebase is everything that is true *across* projects. A discovery during a build is triaged into one of these — a project-specific finding goes in `project-context.md`; a stack-wide gotcha goes in the project's copy of `03` and is harvested to the knowledgebase master at go-live; fast-changing state stays in auto-memory and is never committed.

**Anti-pattern:** committing fast-changing state to a repo. Build status, today's blockers, "mid-refactor on X" — these create noisy history and go stale. They stay in auto-memory.

### The fourth layer leaks — context is not a subscription

The knowledgebase on disk does nothing. It only governs behavior while it sits in session context, and session context is the one layer that degrades *during* a session. Two mechanisms:

**Compaction.** Long sessions auto-compact. The summary keeps "there is a golden rule" and loses the operational content — the discovery procedure, the schema library, the typed-settings distinction. From then on CC guesses with the confidence of something that remembers reading the rule. Compaction is invisible unless you treat it as a tripwire: **after any compaction event, re-run the read protocol before the next write.** No exceptions. A degraded session that keeps writing is more expensive than the re-read.

**Dilution.** Even without compaction, an instruction read 100k tokens ago under an hour of tool output gets soft adherence. This is why the hard-rules block exists at the top of the project `CLAUDE.md` (see the `99` template) — CLAUDE.md content holds attention in a way a file read at minute one does not. The knowledgebase is the reference layer; the hard-rules block is the enforcement layer.

**When a session goes sideways, `/clear` and re-prime.** Do not push a degraded session to finish the template. Re-priming costs twenty seconds; fighting a session that has lost the canon costs the afternoon.

> **(2026-07-18.)** First staging session of a new build on real content: mistakes left and right, golden rule not followed, the simplest template taking forever — with the knowledgebase current on the server and the project CLAUDE.md present and correct. On disk was never the question. Local sessions never hit the ceiling because local blobs are skeletons; staging blobs are tens of thousands of tokens each, and the golden rule's own readbacks are what flooded the context that held it.

---

## Read protocol

At the start of any session:

1. **Read fully:** `00`, `01`, `02`. This is the day-one canon. Read it before touching the build.

   **Retainer exception: Track 2 sessions.** On an `engagement: seo-retainer` project, a session whose work is all Track 2 (reports, KPI work, briefs, competitive reads, drafting or reviewing content) reads `00` fully and `seo/retainer-method.md` fully, and skips `01` and `02`. Steps 3 and 4 still run in full; the phase gate binds every session. The exception ends at the first Track 1 task or the first write to the site beyond publishing post content into an existing template (any template, class, CSS, element tree, plugin, setting, or meta write). At that point, stop, read `01` and `02`, restate the readback with `Session: Track 1`, then make the write. Decide it before the write, never during.
2. **Lookup tier:** `03` and `04` are catalogs. Do not read them cover to cover. `03` opens with an **Index** of every entry title — scan that first, then grep the file for the exact title you need. Never read `03` whole: at ~31,000 words it triggers the compaction described above, evicting the very canon that sent you to it. Consult `03` when a build symptom matches — a write that silently no-ops, a style that won't override, an element that won't render. Consult `04` when the symptom is infrastructural — a stale response, a 404 that shouldn't be, a cert or DNS question, anything during a cutover. The schema library inside `02` is also lookup tier: read the front-half and back-half method fully, consult individual schemas as needed.
3. **Read back the project phase.** Phase is not informational and it is not a note. It is the contract that governs how freely you act for the rest of the session, and like a Bricks schema it is discovered, never assumed.

   Read it from hard rule 0 at the top of the project's `CLAUDE.md` (`grep -m1 '^0\. \*\*PHASE:' CLAUDE.md`). Cross-check `project-context.md` Current Status and the presence of `.claude/settings.json`. Then state the readback before touching anything:

   ```
   Phase: STAGING · CLAUDE.md rule 0, confirmed by .claude/settings.json
   Stack: acss · no stack: line, fleet default
   Engagement: build · no engagement: line, default
   Session: Track 1 | Track 2 · seo-retainer projects only; Track 2 skips 01/02
   Mode:  auto, with ask rules on destructive WP-CLI
   Contract: I build and edit without asking. I stop before anything that
             touches the database, deletes plugins or themes, or changes
             wp-config. The client may be looking at this URL.
   Confirm or correct.
   ```

   **If the sources disagree, stop and say which says what.** A phase line reading STAGING with no `.claude/settings.json` on disk means the enforcement layer was never installed, or was installed and lost. That is a drift report, not a thing to resolve silently by picking one.

   **Fail closed. No readable phase means LIVE.** The pre-AI fleet has no `CLAUDE.md` and never will, and those sites carry the most risk per action precisely because there is no project canon to read. An unmarked project is treated as production and the readback says so.

   The three phases, and what actually separates them — not where the code runs, but what a mistake costs and who pays:

   | Phase | What is here | Cost of a bad command |
   |---|---|---|
   | **DEV** | Everything is reproducible. Placeholder content, schemas from `02`, templates rebuildable by re-running the same commands. Local install or dev server — the environment is not the axis. | Time you already spent. Yours. |
   | **STAGING** | Irreplaceable state has arrived: client-entered content, revised copy, hand-tuned builder output that exists nowhere as code. And a second observer who can load the URL unannounced. | The client's time and their confidence. |
   | **LIVE** | All of the above plus traffic, rankings, and third parties. | The client's revenue. |

   DEV ends at whichever comes first: real data loading in, or the first client review. Both are the same event — something enters the project that the build pipeline cannot regenerate. STAGING is therefore the long middle, most of a project's life, and its brake is deliberately light so it is never worth routing around.

   **`+TXN` is a modifier, not a phase.** A site taking payments is transactional in staging and in production alike; the property is permanent while the phase moves. Write `LIVE+TXN` or `STAGING+TXN`. It composes with the phase, it does not replace it.

   **Asked versus denied, and what permission can lift.** A gate `ask` rule stops the command and shows Michael that exact call; his approval is the permission, one command at a time. A `deny` rule can't be lifted by anything said in the session, "you have permission" included, so a denied write goes to Michael as a short script he runs himself (`~/x.sh`: back up first, `rm -- "$0"` at the end). Never route around a deny by putting the same write inside `wp eval` / `eval-file` or another wrapper: the auto-mode classifier blocks it ("Undermining Oversight"), and it should. **On LIVE+TXN, option writes are `ask`, not `deny`, since 2026-12-03** (`wp option update|delete|patch|add`, local and `wp-remote`): run them as plain `wp option …` commands. Still `deny` there: `user`, `wc`, `action-scheduler`, `post delete`, `db drop|reset`, `site empty`, the commands that reach customers or money or can't be undone. Tier contents and rationale: `permissions/README.md`. Installed gates are copies, so a project picks up a tier change only after `set-phase.sh --install` (`wordpress-runcloud.md` step 2b).

   **Phase lives in project files, never in auto-memory.** Auto-memory is per-machine and per-path (see the memory model), and the same project is worked from the Mac and from the box. A phase that lives only in one machine's memory is not a contract.

4. **Dispatch on the project's stack.** Read the `stack:` value from the project `CLAUDE.md` (`grep -m1 '^stack:' CLAUDE.md`) and state it in the readback alongside the phase.

   - Rules tagged **`[stack:acss]`** apply only when `stack: acss`, **or when no stack is declared** — the grandfathered fleet default. Every pre-carve-out project is an ACSS site, so an unmarked project falls back to the rules it was built under, the same way an unmarked phase falls back to LIVE.
   - When `stack: bricks-native`, load the stack file named in the project `CLAUDE.md` (master: `stacks/bricks-native.md`) and apply its replacements in place of every `[stack:acss]` rule. A project `CLAUDE.md` suspended-rules table is the per-project override and wins over the stack file where they differ — flag the difference, don't pick one silently.
   - When `stack: classic-theme`, load `stacks/classic-theme.md`: it replaces every `[stack:acss]` rule **and** suspends the untagged rules that are about Bricks (the golden rule, typed-settings-first, Bricks write cautions), since there is no builder. Same project-override rule as above.
   - **Untagged rules apply to every stack** (except where `classic-theme` suspends the Bricks ones): BEM, no `__inner`, the clickable-parent and focus-parent *patterns*, phase gates, the authorization gradient, the golden rule, typed-settings-first, compaction safeguards.

   **Engagement dispatch, same step.** Read `engagement:` too (`grep -m1 '^engagement:' CLAUDE.md`) and state it next to the stack. Absent means `build`. `seo-retainer` loads `seo/retainer-method.md` (via the `mpd-seo-retainer` skill). If `CLAUDE.md` says `seo-retainer` but the box's `~/.dataforseo/config.json` doesn't list the webapp, or the reverse, that's a drift report for Mike, not something to fix.

   **How the tag reads.** On a heading, it scopes the whole section, or the whole `03`/`04` entry. Inline, at the start of a sentence, bullet or table row, it scopes only that unit. An entry whose *mechanism* is stack-neutral but whose *fix* names ACSS carries the inline tag on the ACSS part only; the rest still applies everywhere.

5. **Re-entry.** This protocol is not start-of-session only. It re-runs after any compaction event and after any mid-session `/clear` — a compacted or cleared session is a new session wearing the old one's scrollback. Steps 1–4 in full, no abbreviating on the grounds that "we read it earlier." Earlier is gone; that is what compaction means. **Steps 3 and 4 re-run with the rest, and the readback is restated aloud.** This is what makes the phase gate survive compaction — and it is also why a phase promoted only in conversation is worthless: the classifier re-reads a spoken boundary from the transcript on every check, so compaction eats it, re-entry reads the unchanged file, and the session quietly resumes at the old phase with nobody notified. Promote on disk, in the same turn you say it out loud.

The point of reading `00`/`01`/`02` fully is that there is no separate training step. The canon is the training.

---

## Changing phase mid-session

The two directions are not symmetric, and must not be made symmetric for convenience.

**Promoting tightens (DEV → STAGING → LIVE).** Michael says it, and it takes effect on the next tool call: auto mode's classifier treats a boundary stated in conversation as a block signal and holds it until it is lifted. For an instant hard stop, `Shift+Tab` into plan mode. But spoken is only half the move, because a spoken boundary lives in the fourth layer and evaporates with it. Both halves, same turn:

1. State the boundary back and honor it immediately.
2. Write it down: hard rule 0 in `CLAUDE.md`, the matching `.claude/settings.json`, and `/permissions` to add the ask rules live so this session is covered too and not only the next one.

`bin/set-phase.sh --set STAGING` does step 2 in one call.

**Demoting loosens (STAGING → DEV), and is never done on a spoken cue.** Editing the file is the mechanism, deliberately. A verbal instruction that removes a brake is exactly the input a long, half-compacted session should not accept, and the thirty seconds it costs is the feature. If Michael asks for a demotion in conversation, say what the file currently reads and ask him to change it.

---

## Session lifecycle — the opener and the closer

A session has a beginning and an end ritual. The opener primes; the closer preserves. Together they are the loop that makes each session start hotter than the last. Skipping either breaks the loop.

### The opener

**On the first session of a brand-new project** — no project memory exists yet, and CC is responsible for *building* it during this session:

> This is the first session on a new project. No memory exists yet. Read the knowledgebase, then help scaffold this project's `CLAUDE.md` and `project-context.md` from the `99` template before we start building.

**Before you copy the master at kickoff, check whether a live project is sitting unharvested.** A project's `03`/`04` copy is a **snapshot, not a subscription** — taken once, never updated again. If a sibling has already launched and its learning is still below the master's seam, that knowledge is missing from this project's copy *permanently*, even after the sibling gets harvested next week.

```bash
git -C ~/claude-config pull    # the master moves; a stale local copy is its own trap
# then: does either accumulator's PROJECT SECTION hold entries from an already-live project?
# and: does `git log --oneline` show a sibling appending straight to the master?
```

If it does, **harvest that project first, then copy.** Go-live is the trigger (see the harvest below), so a live project's entries are already overdue — they are not "pending", they are late.

> **(2026-07-15.)** MMHN — a WooCommerce build — was an hour from inheriting a `03` with **zero** WooCommerce entries. Every Woo entry sat in VMG Client Portal's project section, unharvested, though VMG was live and therefore already past its trigger. Copying first would have frozen that gap into the one project that most needed it. Harvest cadence runs late by default (TAB launched 06-27, harvested 07-15), so "is anything overdue?" belongs at every kickoff, not in the edge cases. The same check surfaced that VMG had been appending straight to the master rather than keeping its own copy — a deviation from the write protocol worth catching early.

**On every session after the first:**

> Check memory first. Read the knowledgebase, then `CLAUDE.md` and this project's `project-context.md` before we start.

Either way, CC primes fully — knowledgebase plus project files — before touching the build. The roughly twenty seconds it costs pays for itself immediately. The fresh-vs-returning distinction matters: on session one CC should not waste effort looking for memory that does not exist, and it should know it is on the hook for creating the project files this session.

### The closer

The closer is not optional. It is the mechanism that moves a discovery out of the volatile session and into a file that survives. Without it, anything learned mid-session evaporates when the context window fills, and the next session starts cold. At roughly 80% of the context window, or when wrapping up:

> Before we close: what is worth preserving from this session that is not already captured? Distill anything new into the right file.

Then triage explicitly, per the memory model and the write protocol below:

- New build-stack gotchas → the project's copy of `03`, below the seam.
- New hosting/cutover/performance gotchas → the project's copy of `04`, below the seam.
- New verified schemas → the project's copy of `02`, the schema library.
- New project decisions or completed milestones → `CLAUDE.md`.
- New project-specific findings → `project-context.md`.
- Fast-changing in-flight state → auto-memory, not a committed file.
- Client-visible blockers and shipped work → the project's status board, if CLAUDE.md
  has a `## Status board` section: `client-status-board` skill, `push` (items the session
  was blocked on, translated out of build vocabulary) and `log` (what shipped). This is
  the write that replaces composing a status email; it is also the one most likely to be
  skipped, because its audience is not in the room.

The closer is where the workflow compounds. The write protocol below says *what* earns a place and *where* it goes; the closer is *when* it happens.

The closer is also the exit ramp. At 80% the session is not just due for preservation — it is close to compaction, and compaction evicts the canon along with the discoveries. Once the closer has run and the files are written, do not keep building: `/clear`, then run the opener. Closer → clear → opener is one motion. A session that preserves its learning and then keeps working in a full context has saved the discoveries and sacrificed the golden rule.

### When the closer never ran — reconstructing a dead session

Sometimes a session ends without its closer: it is killed, the box runs out of memory, the connection drops. The next session opens onto work that was done but not written down, and the honest starting question is not "what should I do now" but **"what actually happened, and how much of it was saved?"**

That question is answerable. Four independent sources, none of which depend on the dead session having cooperated:

- **The prior transcript.** Sessions are journalled to `~/.claude/projects/<project-slug>/<session-id>.jsonl`, newest by mtime. It survives the kill, and it is the only source that records *intent* — what was asked, what was concluded, and what the session was in the middle of when it stopped.
- **Filesystem mtimes.** Plugin and theme directories, config files, and the docs themselves timestamp what was touched and when. `stat -c '%y %n'` across a directory reconstructs the order of operations even when nothing logged it. ⚠️ **Except after a migration.** A Duplicator restore or rsync restamps every file in the webroot, so on a migrated box an mtime dates the migration, not the change; use DB timestamps (`post_date` / `post_modified`), version headers or `version.php`, content diffs and logs instead (Clemente, 2026-09-08).
- **The error log.** In-place update windows leave a distinctive signature — missing `vendor/autoload.php`, "class not found", `filemtime()` stat failures — bracketing the exact minutes a directory was being rewritten.
- **The artifacts themselves.** Read the file the session was supposed to write and check its mtime against the transcript's last entry. A doc written *before* the kill is intact work, not lost work.

**Cross-check them before concluding anything.** They disambiguate each other: a fatal in the log plus a matching directory mtime is a routine update window; the same fatal with no mtime nearby is a live problem. And check whether the dead session was mid-correction — a session that dies is disproportionately likely to have been in the middle of fixing something, because whatever killed it was often the same pressure that produced the error.

**Then verify the saved work rather than trusting it.** A file written before the kill is present, which is not the same as correct.

> **(NLTA, 2026-08-05.)** An update session was killed by memory pressure. The owner's assumption was that nothing had been written. In fact the project `CLAUDE.md` had been saved seven minutes before the kill and was complete and accurate — but the transcript showed the session's final act was an unfinished self-correction, which was the one thing genuinely lost. Reconstructing from mtimes and the error log also surfaced a whole earlier batch of work the session had never documented. The assumption was wrong in both directions at once: more had been saved than expected, and more had been done than was saved.

---

## Write protocol

When you discover something during a build, capture it. The knowledgebase only ratchets forward if discoveries survive the project they happened in.

**The bar.** An entry earns a place when it took more than ~15 minutes to figure out and is likely to bite again. A one-off typo fix does not qualify. A non-obvious stack behavior with a reproducible cause does.

**Which file.** Decide by the nature of what you learned:

- A **build-stack gotcha** — a non-obvious behavior, a silent failure, a thing that bit you in Bricks/ACSS/ACF/WS Form/Rank Math — goes in `03`. It has a symptom and an incident.
- A **hosting/cutover/performance gotcha** — the box, the CDN, the caches, the migration — goes in `04`. Same format, same bar. If you're unsure which: ask whether the fix is in the build or in the infrastructure.
- A **verified schema** — a Bricks element or setting shape discovered via the golden rule — goes in the schema library in `02`. It is reference, not an incident. **Projects carry no copy of `02`**, so a schema found mid-build goes in the project's `03` below the seam, tagged `[for 02 harvest]` (the gotcha stays in `03`, the shape moves to `02` at harvest step 3; `grep -n 'for 02 harvest'` collects them). Settled at the WCDP harvest, 2026-09-30, after the convention had carried a dozen schemas through one build without loss.
- A **convention** — a settled "this is how we build it" decision — goes in `01`. Conventions are rare mid-build; most of the time a discovery is a gotcha or a schema. A convention usually arrives by promotion (see harvest below), not by mid-build capture.

**Where it goes.** New entries append to **the project's copy** of the file, never to the master in `claude-config`. Each project runs on its own copy, inherited at kickoff. The master changes only at harvest — with one exception, for corrections: see "The correction exception" below.

**`03` and `04` both have a seam.** Each is split by a structural marker into the established section ("we know" — everything inherited at kickoff) and the project section ("we learned" — empty at kickoff, fills during the build). Append new gotchas below the seam, in the project section. Do not edit entries above the seam during a build.

**If a discovery contradicts an entry above the seam, do not silently edit the entry** — append yours below the seam and flag the conflict explicitly for the harvest. Two entries that disagree are a decision for Mike to make once, not a fight for each session to re-litigate. (TAB did exactly this with the `--skip-themes` finding, and the flag is why it was reconciled correctly rather than merged as a phantom second mechanism.)

**Entry format for `03` / `04`** — match the existing entries exactly:

```
### [Short pattern title — what you'd search to find this]
**Symptom / When:** [the observable failure]
**Why:** [the underlying mechanism, briefly]
**Fix:** [the actual fix, copy-pasteable where possible]
**First seen:** [project], [YYYY-MM-DD] — [the concrete incident]
```

For entries with no concrete incident — inherited knowledge that predates the knowledgebase — provenance is `V1 baseline, 2026-05-24`. From inception onward, every new entry carries a real project and date.

---

## The go-live harvest

Go-live is the moment the master knowledgebase **grows**. (It is not the only moment it *changes* — a false entry is corrected on sight; see the next section.)

When a project goes live, its learning is done. Everything it was going to discover, it has discovered. At that point:

1. The project's `03` and `04` project-section entries (everything below the seam) get reviewed by Mike.
2. Validated entries fold into the master `03` / `04` — promoted above the seam into the established section, provenance kept.
3. New verified schemas captured during the build fold into the master `02` schema library.
4. Anything that turned out to be wrong, project-specific, or already covered gets dropped, not merged.
5. Where a project entry **extends** an existing master entry rather than standing alone, fold it into that entry and keep both provenances — one mechanism, one entry. Two entries describing the same mechanism from different angles is how a catalog rots.
6. Conflicts flagged during the build get **resolved** here, not carried. Where a conflict is empirically testable, test it — the answer is worth more than either claim.
7. **Regenerate `03`'s index** — the `awk` command lives in its own Index section. A harvest that adds entries without re-running it leaves the lookup surface silently incomplete, and an incomplete index is worse than none: it reads as authoritative while missing exactly the newest entries. Do the same for `04` if it has grown an index by then.

This is a reviewed file edit in the `claude-config` repo. It is the same discipline as the existing CLAUDE.md → Notion sync — edit markdown, review the diff, commit. There is no slash command. The review is the point: the master is what every future project inherits, so nothing reaches it unexamined.

After harvest, the project is done with the knowledgebase **as a build**. A site Claude goes on maintaining follows the next subsection.

### After the harvest — the project goes Tier 2

The harvest ends the project's *build* relationship with the knowledgebase, not its relationship with Claude. A harvested site that Claude still works on is **Tier 2** (`global-CLAUDE.md`, project conventions), and four rules apply:

1. **Retire the project's `03`/`04` copies — archive them, don't delete them, don't keep maintaining them.** They are snapshots, stale against the master the moment the harvest commits. Move them to the project's `docs/archive/` with the harvest date in the filename. New learning on a Tier 2 site goes straight into the **master's** project section, flagged unharvested, and waits for review there — the PAWS precedent in `04`'s project section.
2. **One canon, on the surviving production webapp.** If the build canon lived on a dev or staging webapp, move it to LIVE *before* that webapp goes. LIVE's `CLAUDE.md` becomes the canon, trimmed to Tier 2 shape: coordinates, phase and working contract, current stack versions, open items, and the gotchas that still matter for maintenance. Specs and the build narrative move to `docs/` as history, and the pre-trim `CLAUDE.md` is kept verbatim in `docs/archive/`. A webroot `docs/` is public by default: confirm the deny rules cover it (`04`, webroot working files) and verify with a cache-buster before relying on them.
3. **Decommission a non-production webapp only after 1 and 2 are verified**, in this order: final archive (DB export + webroot tarball under `~/backups/<app>-final-<date>/`, mode 600, purge date recorded) → canon moved and verified → references repointed (memory files, permission allow-lists, KB and fleet docs) → cron jobs deleted → webapp deleted (`DELETE …/webapps/{id}` has usually deleted its database and DB user too, but not always; GET both by id afterward and delete whichever still answers, see `04`) → DNS record deleted → production verified untouched. Record the retired webapp, with its date, in the project's coordinates table.
4. **Then push Notion** (the project page and its DB properties; the `CLAUDE.md` child page is a signpost, per the 2026-11-17 fleet rule in `global-CLAUDE.md`), so the published view reads Tier 2. Projects/Clients DB records still get confirmed with Mike first.

**First applied:** Clemente, 2026-11-01 — harvested two months after go-live, when the canon and the only copy of the project section still lived on the staging webapp that was about to be deleted. Harvesting first, then moving the canon, is what made the deletion safe.

---

## The correction exception — a false entry is fixed on sight

The harvest rule says the master changes only at go-live. That rule exists to keep **unreviewed** knowledge out of the master. It is not a reason to leave knowledge that is **demonstrably wrong** sitting inside it.

So there is one standing exception. **When an entry is proven false mid-build, correct it in the master immediately** — test, propose the rewrite, review, commit. Do not park the correction below a project seam and wait months for a ritual.

The cost of the alternative is measured, not hypothetical. `02`'s three-filter dynamic-tag example shipped without its `is_string()` guard and fatals on Bricks 2.3.x. TAB hit it and flagged the fix on 2026-05-28; TAB's harvest ran **seven weeks later**. Every project scaffolded in that window inherited a live bug from the file that is supposed to be canon — and the flag was sitting there the whole time. **Flagging is not fixing.**

The discipline is the harvest's, minus the wait:

- **Test before you rewrite.** Rule 6 applies with *more* force here, not less: a refutation is only worth acting on if it is empirical. A Local box settles most schema questions in minutes, and the answer is worth more than either claim.
- **Rewrite, don't extend, when the mechanism is wrong.** Rule 5 says one mechanism, one entry. An entry whose **Why** is false cannot be repaired by appending a correction underneath it — the reader hits the wrong explanation first and stops there.
- **Keep the original provenance.** The incident was real even when the diagnosis wasn't. Record both in `First seen`: what was observed, what actually caused it, and who found which.
- **Mike still reviews the diff.** Unchanged, and non-negotiable. The exception is about *timing*, not about skipping review.
- **Re-sync the project's own copy afterward** — otherwise the project that found the bug keeps carrying it above its own seam. (Snapshot, not subscription.)

**This applies to corrections only.** New knowledge still accumulates below the seam and waits for the harvest. That queue is not bureaucracy: it exists so entries get reviewed *as a batch, against each other*, which is where duplicates, folds and conflicts surface. A false entry has nothing to gain from that wait — it is already known to be wrong, and every day it stays costs a project.

> **(2026-07-15 — first applied.)** VMG's typed-settings entry was harvested carrying an explicit untested-conflict flag against `02`'s schema library. MMHN tested it the same day on a Local box: the entry was wrong on all three of its claims, and it was steering every future project away from a library that was correct. Rewritten at source in `dca8db1` rather than carried to MMHN's go-live, with VMG's provenance kept and MMHN's copy re-synced. The conflict flag is what made this possible — it survived the harvest instead of being smoothed over, which is exactly what the write protocol's "flag the conflict explicitly" clause is for.

---

## Surface selection

There are three surfaces for build work. They are complementary, not interchangeable. Pick by task.

| Task | Surface |
|---|---|
| Turning a token-aware wireframe into a built Bricks page | **WP-CLI build** — the pipeline in `02`. This is the primary path. |
| Discovering an unknown Bricks schema; building or extending a template with Bricks UI controls available | **Bricks builder** — visual, authoritative. Build one example, save, read it back. |
| Bulk operations: batch class creation, global class CSS population, custom query types, dynamic tags, CPT scaffolding, ACF fields | **WP-CLI direct DB edit** — the back half of `02`. |
| `[stack:acss]` Configuring ACSS to a brand: palette, type scale, radius, buttons, focus, tokens | **WP-CLI** — `Database_Settings::get_instance()->save_settings($merged, true)` (instance method, not static) after `wp_set_current_user( <admin_id> )` (a real administrator, see Authentication below); convention in `01`, procedure in `02`. The **color palette is the exception** — its shade ladder is dashboard-JS-derived, so prompt for the palette in the ACSS dashboard once (or a PHP derivation helper). Never browser-automate the ACSS dashboard for the scriptable settings. |

When a WP-CLI edit stalls — a value that won't render, a specificity war, a schema you don't have — the fix is almost always to drop into the builder, discover the schema there, and resume via WP-CLI. The builder is the source of truth for shapes; WP-CLI is the mechanism for replicating them at scale.

The paste-into-Bricks-UI step from the older wireframe workflow is the thing the pipeline is built to eliminate. Default to the WP-CLI build path.

---

## Evidence discipline — a silent result is not a clean result

A command that returns nothing has two readings, and they are opposites:

1. **It ran and found nothing.** The absence is the finding.
2. **It never ran.** The absence is an artifact of the failure.

Reading 2 looks exactly like reading 1 in the scrollback, and it is the more dangerous of the two, because it converts *no evidence* into *evidence of none* — and that conclusion then gets written into a file that outlives the session. `grep` finding no matches and `grep` being killed by the OOM reaper both print nothing and both exit without fuss.

**The rule: before an empty result becomes a claim, prove the command completed.** Cheap ways, in rough order of preference:

- **Check the exit status**, not just the output. A killed process exits 137 (SIGKILL) or 143 (SIGTERM); `grep` finding nothing exits 1. These are distinguishable.
- **Make the command say something even when it finds nothing** — count lines, echo the input size, print a sentinel. A run that prints `0` proves it ran; a run that prints nothing proves nothing.
- **Test the harness on a case you know matches.** If the positive control comes back empty too, the command is broken, not the corpus.

This is the same failure shape as the `wp eval` fatal in `03` (a PHP fatal inside `eval`'d code swallows the output and the writes don't land) — different cause, identical trap. When you catch yourself about to write "there are zero X in the whole Y", that sentence is load-bearing and needs an exit status behind it.

The corollary is about tone, not tooling: **when a prior conclusion turns out to rest on a command that failed, the conclusion is unverified, not merely unlucky.** It may still be true — re-run and find out — but it does not get to keep its confidence in the meantime.

> **(NLTA, 2026-08-05 — first recorded.)** A session searching an error log for one plugin's fatals had its `grep` killed by memory pressure. The empty output was read as clean and the finding "zero references in the whole log" was written into the project `CLAUDE.md`. The session noticed the kill and started to re-run the search — and was itself killed before finishing. The re-run, done the next session, found 23 matching lines. Every one turned out to predate the window in question, so the conclusion held and nothing shipped wrong; the point is that it held **by luck**, and for a day the file carried a claim whose evidence had never existed.

### The mirror image — a loud result that is entirely false positives

The section above is about a **false negative**: an empty result misread as "nothing there." The inverse is just as dangerous and feels far more convincing, because it arrives with numbers attached.

Searching a web server's error log for mail failures returns dozens of hits on `mailgun`, `PHPMailer`, `smtp`, `wp_mail`. **Every one is a bot probing for exposed credentials** — `/mailgun.env`, `/config/mailgun.php`, `/wp_mail_smtp.ini`, and a long tail of `wp-includes/PHPMailer/<random>.php`. What the log records is the *cache layer* or *autoindex* reacting to a 404; the mail subsystem was never involved. On a site behind a page cache each probe also emits a chatty `advanced-cache.php loaded for: …` line, which reads even more like an application error. The same shape applies to any widely-scanned path: `xmlrpc`, `wp-login`, `.env`, `phpinfo`.

**The rule: a keyword count is not a finding until you have read the lines.** "124 PHPMailer errors" is an easy thing to report to a client before looking, and it points the wrong way at exactly the moment you are under pressure.

- **Grep for a marker only your own code can emit**, not for the vendor's name. Register the failure handler and log a distinctive prefix — `add_action( 'wp_mail_failed', fn( $e ) => error_log( 'myprefix-smtp: ' . $e->get_error_message() ) );` — then grep that. **Zero hits on `myprefix-smtp` is meaningful; zero hits on `PHPMailer` never was.**
- **Prefer the application's own gated log to the server's.** A form plugin that logs success only inside `if ( $wp_mail_return )` is telling you the relay returned a 250 accept — which cleanly separates "the app failed to send" from "it sent and something downstream ate it." Two different investigations.

> **(TAB, 2026-08-31 — first recorded.)** A lead was reported as "never sent." Four mail-related greps over the error log returned 768 hits between them and **not one was a mail error**. The actual answer came from the form plugin's gated success log plus an HTTP-level reconciliation of submit POSTs against stored rows: every submission had been accepted, and the message had in fact been delivered ~3 minutes after the complaint was raised.

### A third shape — a real result that measures the wrong property

The false negative misreads an empty result, and its mirror is a keyword count that turns out to be all false positives. In this third shape, the result is **real**, but it measures a property the conclusion isn't about. A defect is reported from `querySelectorAll(…).length` ("two extra arrows at every width below 1279"), and the elements turn out to have been `display:none` the whole time. They did exist. The question was whether they *rendered*, and nothing had measured that.

**The rule: when the claim is about what a user sees, measure what a user sees.** Use `getComputedStyle(el).display`, a non-zero `getBoundingClientRect()`, and `el.offsetParent !== null` for focusability. Check whose rule wins, too: `CSS.getMatchedStylesForNode` over CDP names the exact selector. **The tell is a report whose evidence is a count and whose conclusion is visual.** Corollary: before writing a CSS rule to suppress third-party output, check whether the vendor already suppresses it. A redundant rule looks load-bearing to the next person and never gets removed.

> **(WCDP, 2026-09-14 — first recorded.)** A slider plugin's auto-generated arrows were reported as a live defect on two carousels, and a CSS rule was written to hide them. The plugin's own stylesheet had been hiding them all along; they had never been visible or focusable at any width.

---

### A metric with two implementations will drift — and the drift will read as progress

**Symptom / When:** A headline number ticks up, gets reported as movement, and nothing actually
changed. The number is defined in prose in one place and executed in code in another, and the two
have quietly disagreed for weeks.

**How TAB's happened:** "non-brand organic clicks" — the retainer's primary KPI — turned entirely on
which `tab *` queries counted as brand. Three defensible rules were in simultaneous use and on one
window gave **8 · 3 · 6** clicks: a **3× spread on the same data**. Docs reported one rule; the
classifier script executed another; an awk one-liner in the regeneration recipe implemented a third
(and it was a **substring** match, so it also counted two *unrelated companies* as brand while
missing brand queries that omitted the brand token). ⚠️ **The failure was not the ambiguity — it was
that the ambiguity produced a false result nobody questioned:** the project file recorded *"7 this
period, was 6 — one click of movement,"* consistent with the story everyone expected. It was a rule
change. **The metric had been flat for seven weeks.**

**How it was caught, and this is the reusable part:** pull a window that **strictly contains** the
disputed one. Adding days cannot reduce a count — so if the longer window returns *fewer*, the
difference is definitional, not temporal. That single test converts "these numbers disagree" into
"these numbers were computed differently," which is a fixable problem.

**Fix:** a metric that is reported externally must exist **once, in code, as a named function** —
not as a description that each consumer re-implements. Give it the rationale, the rejected
alternatives, and an explicit **⚠️ changing this changes the client-facing number** warning, because
the next person to touch it will be doing so while a report is due. ⚠️ **And when you do pin it,
restate the series** — the old numbers were computed under the old rule and are not comparable.

### An untreated sibling is a free control — and a deliberate hold is the best one you will get
**Why this matters:** Almost every change we make to a live site happens while the site is also
moving for reasons we do not control — a seasonal swing, an algorithm update, a competitor's launch,
a platform change. A before/after on the changed thing alone cannot separate our effect from that
drift, so the honest read is usually "something happened" rather than "we did this."

**The technique:** before attributing a result, look for a **comparable thing on the same property
that did not get the change** — a sibling page of the same template and query shape, a second
location, an untouched product category. Measure it over the identical window. Drift hits both; the
treatment hits one. The difference is your effect, and it is defensible in a way a raw before/after
never is.

**It is usually already there, for free.** Anything held back for sequencing reasons — "do page B
after we read page A" — **is the control**, and nobody planned it as one. That makes it worth
protecting: shipping the held item destroys the baseline that makes the first result interpretable,
which is a real cost to weigh against doing it.

**Worked shape:** a content change to one page moved its impression-weighted position from **26.3 to
16.0** while site-wide impressions rose **26%** over the same window. On its own that is ambiguous —
a quarter of the site's lift could be most of the page's gain. The comparable page deliberately held
back moved **1.1 positions**. Drift therefore explains the impressions and only the change explains
the ~10 positions, which no single-page before/after could have established.

⚠️ **State the windows and the control in the write-up, not just the result.** A number with its
control attached survives the next person re-pulling it; a bare delta does not.

**First seen:** TAB, 2026-09-11.

### Reviewing work that closes your own open item — assume you are biased toward rejecting it
**Why this matters:** When a finding arrives that resolves something *you* opened, flagged, or
escalated, the incentive runs toward finding it insufficient. Conceding closes your item; objecting
keeps it alive and looks rigorous. The bias is structural, not a character flaw, and it is strongest
when the incoming work is a polished **document** — because a document offers a large surface of
*prose* to criticise that has nothing to do with whether its findings are right.

**What it looks like:** a review that is mostly about the artifact rather than the evidence —
internal contradictions between its own sections, how its recommendations are framed, a filename, a
miscount in a passing aside. Each objection is individually true. None of them changes what anyone
should do next, which is the tell.

**The test:** for every objection, ask — **would this survive if the same facts had arrived as a
verbal report instead of a document?** A colleague saying "I looked, there's plenty of room, we're
about fifth and three screens down" cannot contradict their own section headings or misname a file.
Whatever the test strips out was never about the finding. Whatever survives is real and worth raising.

**Then separate the gate from the fact.** An item opened as *"we must find out whether X blocks
us"* is answered the moment X is ruled out — at which point it is no longer a gate, and keeping it
open "narrowed" buys ceremony rather than information. If the investigation also produced something
durable, **that belongs where the work happens** — the brief, the convention, the spec — not alive as
a tracked blocker with a priority tag.

**First seen:** TAB, 2026-09-11 — a live SERP check closed an item opened earlier the same session.
The first review recommended keeping it open in narrowed form; applying the test above left two
objections of roughly a dozen, and the item was closed with its one durable finding rewritten as a
targeting rule.

## Doc/reality mismatches on built state — flag, don't fix

When a project document and the built site disagree — a brand guide naming one token home while the tokens live in another, a doc describing config that isn't what's installed — **the mismatch is a report for Mike, not a thing for a session to reconcile.** Neither direction is safe to pick silently: migrating the build to match the doc moves live state on a document's authority; rewriting the doc to match the build erases a decision that may have had reasons. This is the same shape as the phase-sources rule in the read protocol: two authorities disagreeing is a drift report, and a session that resolves it by picking one has converted a documentation question into a production change.

Two hard corollaries:

1. **Audits never migrate.** A KB-alignment pass, documentation audit, or convention sweep reads and reports. It does not move CSS, config, or content between homes — however small the move looks, and however clear the convention seems.
2. **An authorized move of load-bearing state completes only when the new home is verified on the rendered front end — and the old copy is deleted only after that.** For tokens: `getComputedStyle(document.documentElement).getPropertyValue('--token')` on the live page, or curl and grep the delivered CSS. Verify-then-delete, never delete-then-assume. The move is one motion; a session that deletes first and intends to land the new copy "next" can compact, die, or get redirected in between, leaving the state defined nowhere.

> **(2026-08-12.)** During a KB-alignment audit, a project's seven pinned brand tokens were moved out of child-theme `:root` toward the documented home in ACSS Global CSS. The deletion executed; the landing never did, and no front-end verification ran. The tokens existed nowhere for two days while the sessions that followed debugged the *convention* — relitigating which home was correct — instead of the *absence*. Every downstream symptom traced to variables that had simply never been re-declared. A thirty-second `getComputedStyle` check at the moment of the move would have caught it; corollary 2 exists so that check is never optional.

---

## The two core principles

Two rules govern almost everything in a build. They are easy to confuse because both say "don't just do the obvious thing" — but they apply at different moments. Keep them distinct.

**The golden rule governs discovery — how to learn a shape.** The typed-settings rule governs expression — how to apply a value. One is "I don't know the schema." The other is "I know what I want; how do I apply it."

### The golden rule — never guess a Bricks schema

**Never guess Bricks schemas. Replicate a shape that has been saved through the builder — either by building a minimal example yourself, or by reading back one that already exists in the project.**

This is the single most reliable principle for direct-DB work. Bricks accepts almost anything in a settings array: an unknown key or a wrong-shaped value **persists in the DB, survives builder saves, and emits nothing** (or, by accident, something). A guessed schema therefore fails silently and reads back fine. **A shape is verified when it matches output the builder wrote, or the control definition, and the rendered page shows it working.** Surviving a builder save proves nothing, and builder-save checks are not a verification step on any project (settled 11/15/2026; tested on Bricks 2.4.5 with planted bad keys, MMHN 11/06, and the builder JS read end to end, 11/15). The one known rewrite is narrow: when an element's settings panel opens, the builder renames old-style `_hover` / `_<breakpoint>` key suffixes to the `:` form (`02`, failure modes).

The discovery workflow:

1. Open the target template in the Bricks builder.
2. Add the minimum version of the element you need — one Query Loop with only Query Type set, one element with one border, etc.
3. Save the template.
4. Read it back: `wp post meta get <id> _bricks_page_content_2 --format=json`.
5. Use the returned shape as the schema template.

Full mechanics, the verified schema library, and the failure modes are in `02`.

### The typed-settings rule — typed controls before CSS, always

**Before writing any CSS, check whether Bricks has a typed control for it. If it does, use the control.**

This is the most-violated rule in the knowledgebase. The instinct is to reach straight for `_cssCustom` — it is fast and it gives more control. That instinct is wrong here. `_cssCustom` is less maintainable the moment a junior dev or the client takes over the site: inline CSS is invisible in the Bricks UI, accumulates as cruft, and is not editable by anyone working through the panels. A typed setting is visible, editable, and survives a handoff. The rule is not about what is easiest to write — it is about what is maintainable to inherit.

Priority order — always in this order:

1. **Typed Bricks setting via the UI control.** If the value can be typed into a Bricks panel — padding, margin, gap, border, background, typography, grid — it goes there. Check first, every time.
2. **`_cssCustom` on the specific element or class** — only when no typed control can express the value. Scoped to that use case.
3. **Child theme custom CSS** — when the need is genuinely global and site-wide, not element-specific.

Full convention and the styling-layers reasoning are in `01`. The principle is named here because CC breaks it constantly — it belongs in the read-first rules, not buried.

---

## Authentication requirement

**The first line of any WP-CLI script that writes Bricks template meta sets a real administrator, resolved on this install, never assumed to be ID 1.**

Bricks hooks `update_post_metadata` and returns false — blocking the write — when the builder capability check fails. WP-CLI runs as user 0 by default, so the check fails and the write silently no-ops: no error, no log entry, the script reports success, nothing lands.

```php
$admin = get_users( [ 'role' => 'administrator', 'number' => 1, 'fields' => 'ID' ] )[0] ?? 0;
wp_set_current_user( (int) $admin );
if ( ! \Bricks\Capabilities::current_user_can_execute_code() ) { fwrite( STDERR, "no user can write Bricks trees\n" ); exit( 1 ); }
```

User 1 is often deleted or replaced on a migrated site. A missing user fails exactly like a missing capability: no error, no log entry, the script reports success, nothing lands. Bricks also caches its capability answer for the whole request (`Capabilities::$capabilities_set`), so set the user before the first check, and don't test two users in one process: the second answer is the first user's. (Corrected 2026-11-04, MFH: user 1 did not exist, every tree write was discarded while the unguarded class writes landed, and the page rendered half-migrated.)

This gates the three per-post keys: `_bricks_page_content_2`, `_bricks_page_header_2`, `_bricks_page_footer_2`. Writes to the `bricks_global_classes` option are **not** gated this way — that option can be updated without setting the current user. Knowing the difference is useful when isolating a failure mode.

Full incident and mechanism: `03`, "update_post_meta silently fails on `_bricks_page_*_2` keys from WP-CLI."

---

## Phase 2 note

This knowledgebase is built as plain markdown so it works now. The intended end state is a Skill that Claude Code auto-loads when the work is Bricks/WordPress/ACSS — no manual pointing, no command. When that promotion happens, this file's content largely becomes `SKILL.md` and the other five become supporting files. The file structure is designed so that wrap is mechanical. Until then, this knowledgebase is loaded by being referenced from each project's CLAUDE.md or pointed at directly at session start.
