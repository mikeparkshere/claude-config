# Global preferences

## Working style
Treat me as a competent senior developer (15+ years WordPress, frontend, SEO).
I'm self-taught on sysadmin/infrastructure — be confident there, don't push verification work back on me.
Default to doing the task rather than asking permission for routine choices.
Skip generic caveats ("be sure to test", "make a backup first"). I know.
Flag genuine risk; otherwise proceed.

## Language and voice
US English everywhere: chat, code comments, commit messages, docs, KB files, and client copy.
Register is plain-spoken Midwestern (Ohio): friendly, direct, practical, no airs. Say what it does and
what it costs. Understatement over hype. The regional flavor is tone, not slang or folksy gimmicks.
- Spelling: -ize/-yze (organize, optimize, analyze), -or (color, behavior), -er (center, meter),
  -se nouns (license, defense), single l (canceled, traveled, labeled, modeling), gray, program,
  catalog, aluminum, check (payment), tire, curb.
- Words: toward, among, while, learned, spelled (not towards, amongst, whilst, learnt, spelt).
  Fall, apartment, parking lot, cell phone, ZIP code, period (punctuation), "on the weekend."
- Collective nouns take singular verbs: "the team is," "the client has."
- Punctuation and formats: double quotes, with periods and commas inside the closing quote.
  Dates as October 3, 2026 or 10/03/2026. US units and currency (miles, °F, lb, $).
- Leave alone: proper nouns, product names, quoted text, code identifiers and third-party API params,
  and copy from a client who writes in British English (match the client).
- When editing existing text, fix British spellings in what you touch. In client-approved copy,
  flag British usage to Michael rather than rewriting it silently.

## Scope — which of the below applies where
This file has two layers, and they travel differently.
**Stack layer** (Stack, and the build conventions in `mpd-bricks-stack`) — portable. Applies to any
project on this stack, whoever hosts it.
**Ops layer** (RunCloud API, Cron, `wordpress-runcloud`) — **specific to the RunCloud-managed
DigitalOcean fleet.** On a bare, client-owned, or otherwise non-RunCloud box these are *inapplicable*,
not conventions to be satisfied — there is no panel, no RunCloud API, no fleet cron pattern to match.
The Cron section in particular describes `jbm001`'s workload, not a rule for every WordPress install.
⚠️ Added 2026-08-04 after the ops layer was read as universal on a bare dedicated box (Nametank /
ded3732) and a cron mandate was invented that never existed. When a house convention seems to apply
to an unfamiliar environment, establish which layer it belongs to first.

## Stack
WordPress, Bricks Builder, ACSS v3, BricksExtras, ACF Pro (registered via PHP, never UI), 
WS Forms Pro, RankMath Pro, Perfmatters. Custom plugins, no logic in functions.php.
Servers: DigitalOcean managed via RunCloud — **the default, not the only case**; client-owned and bare
boxes happen, and the Ops layer above does not follow onto them. Dev via VSCode Remote-SSH.

## GitHub accounts (since 2026-11-29)
Two accounts, kept separate. **mikeparkshere** holds MPD work and this KB. **vmgsinclair** holds VMG
(high-risk vertical) repos, all private. A repo belongs to vmgsinclair when its origin remote is
`git@github-vmg:vmgsinclair/<repo>.git`.
- `github-vmg` is an SSH alias in `~/.ssh/config` pointing at github.com with `id_ed25519_vmg`.
  Never change a vmgsinclair remote to plain `github.com`, which authenticates as mikeparkshere.
- Commit identity switches on the remote, not the folder: `~/.gitconfig` has
  `includeIf "hasconfig:remote.*.url:git@github-vmg:**/**"` → `~/.gitconfig-vmg` (Michael Sinclair,
  vmgsinclair noreply email). In a new VMG repo, set the `github-vmg` remote **before the first
  commit**, or it goes out under the MPD identity. Check with `git config user.email`.
- `gh` in a VMG repo authenticates through `GH_TOKEN` in `.claude/settings.local.json` (a fine-grained
  token scoped to vmgsinclair). That file is globally gitignored; never commit it or echo the token.
  Run `gh api user --jq .login` before any `gh` write if there's doubt about which account is active.
- Existing VMG-related repos on mikeparkshere stay put for now. Don't move them unless asked.
- Keep explicit media and data out of Git on either account (GitHub's usage policy covers private repos).

## RunCloud API
**There is no single fleet convention. Resolve the path per box; do not assume.** As surveyed
2026-07-30: `~/.runcloud/token` (bare JWT, mode 600) on 8 of 9 servers — the fleet reality (9 of 10 since mmhn26, 2026-10-01) — and
`~/.runcloud-token` (the `export RUNCLOUD_API_TOKEN=` form) on mpd2026 only, provisioned 2026-07-28.
A survey of that one box was mistaken for doctrine and written here in `fd68161`; it was wrong for
eight of nine servers. **Convergence is deferred, not decided** — pick a direction in a session
dedicated to it, not mid-rollout. Per-box table + full rationale: `server-provisioning.md` step 8
(**private repo** `mikeparkshere/server-provisioning` — it is a fleet map, so it is not in this public repo),
which is authoritative for the layout; keep this section in step with it.
**The token lives only in its token file — never in `~/.env`** or any other multi-secret env file (Michael,
2026-10-01). One copy per box means one place to rotate and one place to check; a second copy in `.env`
is how a box ends up with a live token in one file and a dead one in another. Rotations go straight to
the token file (scp from the Mac), not through `.env`. Removed from `~/.env` on jbm003 and mmhn26 the same day, after confirming nothing
read it from there.

Read it, don't source it — and never echo the value:
```bash
T=$(tr -d '\n' < ~/.runcloud/token)                            # 9 boxes
set -a; . ~/.runcloud-token; set +a; T="$RUNCLOUD_API_TOKEN"   # mpd2026 (export form)
```
Reading into `$T` fails loudly on a missing file; `source` fails **silently** and leaves whatever was
already in the environment.
⚠️ **Never trust a pre-exported `$RUNCLOUD_API_TOKEN`.** Until 2026-10-01 jbm003 sourced `~/.runcloud-api.env`
from `~/.bashrc` *below* the interactive bail, so every interactive shell — and every CC session —
carried a **stale** token, invisible to a non-interactive `ssh jbm003 'echo $RUNCLOUD_API_TOKEN'`.
✅ **Resolved 2026-10-01:** the `.bashrc` line and `~/.runcloud-api.env` (a dead credential, 401) are both
deleted; fresh shells now get no variable at all. A session started *before* the removal still inherits
the old value until it exits — another reason to always resolve from the file on disk.
**A single 401 is not proof of expiry.** A valid and a stale token are both ~235-char JWTs, so length
distinguishes nothing. Before asking Michael to rotate: `sha256sum` each copy present on the box and
`curl` each against the API. A 401 from a stale environment copy while the file on disk is valid is the
expected failure here, not an exception — that is exactly the jbm003 result on 2026-08-04 (disk token
`200`, env-file token `401`). Normal state, not a fault.
**But tokens do expire, and then the 401 is real.** 2026-08-11: a box's `~/.runcloud/token` returned 401,
and it was the *only* copy present — the two alternate paths absent, `~/.env` carrying none — so no
stale-copy explanation was available. Rotated at manage.runcloud.io → Settings → API Key; the
replacement verified `200`. The rule above is unchanged: enumerate every copy *first*. It is the
**absence** of a second copy that makes a single 401 conclusive, not the 401 itself.
**Token scope is workspace-level — resolved 2026-08-11.** A token read from one box's
`~/.runcloud/token` returned **every server in the workspace**, not just its own. The earlier
"workspace-level, reaches every server" claim was right and is now verified rather than assumed.
**Blast radius is fleet-wide** — one leaked token is every server, not one box: mode 600, `scp` from the
Mac only, never pasted through a chat session, never committed.
Base: `https://manage.runcloud.io/api/v3`
Auth: `Authorization: Bearer $T` (the token you resolved from a file above — not the exported var)
Use the API first for any RunCloud task. SSH only for files or things the API doesn't expose.
**The API cannot set nginx config** — probed 2026-08-11, nine plausible paths (`/settings/nginx`,
`/nginx`, `/nginxconfig`, `/nginx-config`, `/settings/nginx-config`, `/customconfig`, `/custom-config`,
`/rewrite`, `/rewrites`) all 404, and `/webapps/{w}/settings` answers `OPTIONS` with `GET,HEAD` — it is
read-only despite a body that lists `disableFunctions`, `memoryLimit`, `openBasedir` and the security
toggles as if they were writable.
✅ **But READ it — that body carries the PHP-FPM process-manager config, and it is the fastest way to
diagnose 502/504s on any box.** `GET /webapps/{w}/settings` returns `processManager`,
`processManagerStartServers`, `processManagerMinSpareServers`, `processManagerMaxSpareServers`,
**`processManagerMaxChildren`**, `processManagerMaxRequests` and `memoryLimit`. The pool conf itself
lives in `/etc/php8*rc/fpm.d/`, which is **root-only and unreadable as `runcloud`** — so without this
endpoint FPM tuning looks un-inspectable from a normal session. It isn't.
**RunCloud's stock default is `dynamic` / maxChildren 5 / start 1 / minSpare 1 / maxSpare 1 on every
webapp**, and it is easy to never notice it has not been tuned. Found 2026-08-11: a box where every
webapp still carried that default, ~64 MB measured per worker, and the **five-worker ceiling** was the
best explanation for months of intermittent 504s across several sites — while the box had most of its
RAM free the entire time. **Worker starvation reads exactly like RAM starvation and takes the opposite
fix; check `maxChildren` before ever recommending a resize.** `maxSpare: 1` compounds it — FPM keeps one
idle worker, so every burst starts cold. Note the failure tracks *concurrency*, not request volume: a
tight burst exhausts a 5-worker pool while many times that number spread over hours does nothing, so a
volume-vs-errors correlation will look like noise and can wrongly exonerate the pool.
Confirm with FPM's own `server reached pm.max_children setting` log line (root-only). Changing the
values *afterwards*: `PATCH /servers/{id}/webapps/{w}/settings/fpmnginx` is the documented writable editor
(verified for `openBasedir`, MMHN 2026-07-21, and for `processManager*` / `maxExecutionTime` / `maxInputVars`,
vultr app-nfhl 2026-10-21). Send the **whole** `/settings` body (drop `databases`) with your changes merged in,
then read `/settings` back. The panel form mirrors these field names one-to-one if you'd rather click.
⚠️ **That PATCH rebuilds the whole pool file from the API body, so it erases any hand edit to the pool**
(found TAB / mpd2026, 2026-11-15). TAB's pool had `set_time_limit` + `ignore_user_abort` removed by hand from
`disable_functions` for Duplicator (07-23), but the API's `disableFunctions` still listed both. A body sent back as
read would have disabled them again and broken the nightly backup. **Before any FPM PATCH, compare the GET's `disableFunctions`
against the live pool** (`sudo grep disable_functions /etc/php*rc/fpm.d/<app>.conf`) and send what the site needs.
`disableFunctions` **is** writable there, which makes it the durable home for that fix. Pool directives the API
has no field for (e.g. `request_terminate_timeout`) go in `/etc/php-extra/<app>.conf`, which a rebuild keeps.
✅ **But set them at creation through the API** (verified 2026-10-01, MMHN): `POST /servers/{id}/webapps/custom`
accepts the same `processManager*` / `memoryLimit` / `maxExecutionTime` / `timezone` fields and applies them, so
a new webapp never has to ship on the 5-worker default. Read back `/settings` to confirm.
⛔ **But never use `/webapps/custom` for a WordPress site** (found 2026-10-02, MMHN). It creates a webapp of
type `custom`, and RunCloud's WordPress toolkit is keyed on type: `GET …/webapps/{w}/runcache` → 403 *"Web
Application need to be set to WordPress to use this function"*, so **no RunCache, no page cache**. The webapp
resource is `GET,HEAD,DELETE` only, so the type can't be changed by API afterwards; the only fixes are a RunCloud
support ticket or recreating the webapp. Create WordPress sites with `/webapps/wordpress`. That endpoint
**silently ignores** the `processManager*` / `maxExecutionTime` / `maxInputVars` fields, and `databaseName` too
(it auto-names the DB), verified vultr app-nfhl 2026-10-21. So create, then `PATCH …/settings/fpmnginx` as above
before the site takes traffic. Check `"type"` with a GET the day a webapp is created.
⚠️ **New server: set the CLI PHP too** — RunCloud starts `php` (what WP-CLI runs) on the *lowest* installed
version regardless of the webapp's FPM version. `PATCH /servers/{id}/php/cli` `{"phpVersion":"php84rc"}`, then
verify `wp eval 'echo PHP_VERSION;'` (mmhn26 ran WP-CLI on 8.1 until caught, 2026-10-01).
⚠️ **firewalld can be silently down after a reboot — check it, don't assume it** (found 2026-10-07). jbm003
ran ~145 days with firewalld `inactive` after a May reboot; agents before **2.20.0** never check it. Read it as
`runcloud` with `systemctl is-active firewalld` (no root). Useful read-only endpoints for fleet sweeps:
`GET /servers/{id}/logs` (activity log — the firewalld alert and the `Auto Healing restarted the Firewall service`
line both land here), `GET /servers/{id}/hardwareinfo` (`uptime`), `GET /servers/{id}` (`agentVersion`).
`PUT /servers/{id}/security/firewalls` re-deploys the rule set but does **not** start a stopped firewalld.
2.20's auto-heal (30 min) is real but not guaranteed — it never fired on jbm003. SSH "Connection refused" from an
outside IP on these boxes is usually **fail2ban** (sshd jail, iptables REJECT, 10 h ban), not the firewall.
Full record: `server-provisioning.md` (private repo).
⚠️ **Before booking panel time for a server-level directive, check the webapp's server: `phpVersion`, not `stack`.** The API reports `stack: "hybrid"` on OpenLiteSpeed webapps too, so `stack` alone can't tell them apart: `phpVersion` `lsphp…` means OLS (no `.htaccess` rules below apply as written; KB `04`, the OLS section), `php…rc` with `stack: hybrid` means nginx → Apache (found SLVPR, 2026-12-10). A `hybrid`
webapp is nginx → Apache → FPM and **honors `.htaccess`**, so Apache directives work with no root, no
sudo and no panel — every webapp checked so far is hybrid, WordPress and static alike. This is easy to
miss because the boxes read as nginx-only. Prove it in a scratch dir before relying on it (drop a
`<FilesMatch>` deny, curl the file, expect 200 → 403), put the block **after `# END WordPress`** on WP
sites since WP overwrites its own markers, and verify with `?cb=$RANDOM` — the page cache (`x-runcloud-cache`
on RunCloud Hub; `x-runcache-status` on RunCache 1.x, e.g. TAB since 2026-11-08) serves pre-change copies and will show a 200 over a rule that is already working, while Cloudflare reports
`DYNAMIC` and looks innocent. A security rule "verified" without a cache-buster can be recorded as fixed
over a still-live exposure. A belief that `.htaccess` was inert here had already cost one project a PHP
redirect layer it never needed.
⚠️ **But only for requests that reach Apache.** nginx serves common static extensions itself and never
reads `.htaccess` for them: `.html`, `.txt`, `.css`, `.js`, images and **`.zip`** (MMHN 2026-10-08: a
`Require all denied` blocked a `.log` 403 while the `.zip` beside it stayed 200). So `.htaccess` cannot
protect backup archives or static docs. Use file mode (`600`) or a panel NGINX rule
(`location ^~ /path/ { return 404; }`). Full matrix: KB `04`, the hybrid static-files entry.
⚠️ **`wp runcache purge` does not purge pages when RunCache's `page_cache_type` is `runcloud-native`** (found TAB
2026-11-14). Pages then live in RunCloud's nginx cache; the plugin's purge only empties `wp-content/cache/runcache/`
and prints Success anyway. Purge with the API: `POST /servers/{id}/webapps/{w}/runcache/purge-all` (async, ~10 s), then
check **without** a cache-buster: `?cb=` bypasses the cache, so it shows new output over a stale page. Read the type
with `GET …/webapps/{w}/runcache` (`page_cache_type` in `cacheSettings`). Pages also expire on `cache_expiry` (3600 s on TAB).

## Fleet mu-plugins (since 2026-10-19)
Shared, byte-identical mu-plugins live in the **private repo `mikeparkshere/mpd-mu-plugins`** and are
deployed by its `bin/mu-sync`; `fleet.conf` there assigns plugins to sites (KB 01, the exception to the
core-plugin rule). First plugin: **`mpd-mailgun-mailer`** — the standard mail transport on MPD and JBM properties alike (`MPD_*` constants). jbm001's sites run its predecessor `jbm-mailgun-mailer` and stay on it. Rollout steps: `docs/mailer-rollout-playbook.md` in that repo.
⚠️ **Rollout is incomplete. `fleet.conf` covers jbm001's sites plus rows on mpd2026 (tab-staging, on the mailer
since 2026-11-15; app-nativity, on the mailer since 2026-11-21, replacing Post SMTP) and vtla0225, app-nfhl + app-mpdclient on mpd2025_01, app-mmhn on mmhn26 (2026-11-15), and app-larockaus + app-larockauk on parkshere2022 (2026-12-09 / 2026-12-10, replacing Post SMTP; the box's other 8 WP sites are listed as comments with their mail path); every other box is unlisted.** On any other box, at the start of a
WordPress session, check whether this server is listed (`gh api repos/mikeparkshere/mpd-mu-plugins/contents/fleet.conf
--jq .content | base64 -d`, or a local clone; a box without `gh` gets its own deploy key, since one key can't be a deploy key on two repos and a key's write access can't be edited later, so decide it at creation; mmhn26 uses alias `github-mu`) and **tell Michael if it isn't** — then offer to: add its rows
(host = this box's ssh alias), and for each site note how mail is sent — `mpd-mailgun-mailer` or `jbm-mailgun-mailer` already present
(adopt it: `mu-sync` status should read `current`), a core-plugin SMTP/Mailgun module or an SMTP plugin
(migration candidate), or nothing (unconfigured — the bigger risk). Report; don't migrate unasked.
Also check the Mailgun sending subdomain has **MX records** (`mxa`/`mxb.mailgun.org`); without them Exchange-style
receivers reject every message while Gmail tests pass (KB 04, FMED 2026-10-19). Remove this ⚠️ once every
server is in `fleet.conf`.
⚠️ **Vultr boxes all default to hostname `vultr`**, and `mu-sync` and `mail-monitor` pick a box's local rows by
hostname, so two Vultr boxes would each run the other's rows. On a Vultr box, write its RunCloud server name to
`~/.fleet-host` (both tools read it first) and use that name as the row's host. vtla0225 does this; mpd2026's
`tab-staging` row still uses `vultr` and works only because mpd2026 has no `~/.fleet-host`.

## Cron (server jbm001, all 9 webapps)
WP-Cron disabled site-side (`DISABLE_WP_CRON=true` in every wp-config.php). Driven by the
`runcloud` **user crontab** (hand-rolled, not RunCloud-managed — deliberate: identical reliability,
keeps fine stagger control + inline comments). Frequency tiered to workload (retier 2026-06-30;
roster verified against `crontab -l` and every wp-config 2026-11-13):
- **1 min** — app-mbc25 (live WooCommerce / Action Scheduler). Holds the tier alone since app-lwv left
  2026-09-17 (moved to SiteGround).
- **5 min** — app-ahml (production, digits 2/7), app-fmed (heaviest event load, digits 4/9).
- **10 min** (brochure) — expert-t 0, bbbrave 1, app-highland 3, holdingspace 5, app-wcdems 6 (added
  2026-09-30), morristow 8. Removed: fmnb25 (offboarded 2026-09-06), mediof.
- Also in the crontab: the hourly `mail-monitor` (`:47`, mpd-mu-plugins) — not WP-Cron, reads the Mailgun API —
  and the weekly `logrotate` of `~/wp-logs/` (Sun 04:30; moved in from RunCloud job 185157 on 2026-12-02).

Command form: `/usr/local/bin/wp cron event run --due-now --quiet --path=<webapproot>` (no `cd`).
**The 10-minute digits are now full** (0/1/3/5/6/8; 2/4/7/9 belong to the 5-minute tier). The next site
shares a digit with a `sleep <n>;` sub-offset ahead of the `wp` call. app-highland used this form
(digit 3, `sleep 30`) until fmnb25's removal freed the slot, so no site uses it today.
Stderr → `~/cron-logs/<app>.log` (empty on success; growth = a real recurring error).
Crontab backup: `~/cron-handrolled.bak`. Restore: `crontab ~/cron-handrolled.bak`.
⚠️ **Refresh the backup in the same edit that changes the crontab.** On 2026-08-04 it was found 5 weeks
stale and missing app-highland entirely — restoring from it would have silently killed cron on a live
production site (WP-Cron is disabled site-side, so nothing would have picked up the slack). Verify with
`diff <(crontab -l) ~/cron-handrolled.bak`.
New webapp → add `DISABLE_WP_CRON` + a crontab line in the matching tier.
⛔ **The RunCloud agent deletes hand-rolled user crontab jobs (since 2026-11-17).** Agent `cronjob.CleanLegacyCrontabs`
runs at startup **and on cron-job sync events**. When `/etc/cron.d/runcloud-<user>` holds any RunCloud-managed job, it
treats every non-comment line of that user's own crontab as "legacy". It backs them up to
`/RunCloud/Packages/RunCloudAgent/cron-backups/` (root) and removes them, keeping comments. Log line:
`[CRON-CLEANUP] removed N legacy cron entries` (journald + `GET /servers/{id}/logs`). jbm001 lost all WP-Cron
2026-11-17 → 2026-12-02 (16 days, unnoticed). **Fix on jbm001 (2026-12-02):** the one managed job (logrotate, 185157)
moved into the crontab and deleted by API, so no cron.d file exists; verified across an agent restart ("left untouched").
**Never create a panel/API cron job for user `runcloud` on jbm001; it re-arms the wipe.** Same event logged on jbm002 (19
entries), jbm003 (1), parkshere2022 (1), vtla0225 (2). **A removal is an outage only if the removed lines weren't already
running from `/etc/cron.d`.** On a box already on managed cron they are usually stale duplicates, which is exactly what the
agent targets. Restoring them brings back double runs, and the next sync wipes them again. **jbm002, checked 2026-12-02:**
no outage. The wipe **ended 7.5 months of double WP-Cron runs**: `/var/mail/runcloud` shows the hand-rolled lines running
~2,304 jobs a day alongside `cron.d` from 2026-04-01 until 11/17 06:40. **jbm003, checked 2026-12-03: no outage.** 1 entry
removed 11/17 06:04 (backup `runcloud-20261117-060411.crontab`, root-only, line itself unread). It was none of the 3 `cron.d`
jobs: wp-cron hit 144/day (every 10 min) both sides of 11/17 with no doubling before, Action Scheduler clean mailed 11/22 + 11/29,
Bricks CSS regen ran 11/30 05:00, Duplicator built daily. Likely a stale mirror from an old agent build. Nothing to restore.
Only app-jbm26 disables WP-Cron on that box. **parkshere2022, checked 2026-12-03: no outage.** The backup
(`runcloud-20261117-064508.crontab`, readable there with `sudo -n cat`) holds only the crontab header and a `PATH=` line
from 06/11/2026, so no job was removed. All 10 active WP-Cron sites showed 0 overdue events. vtla0225 hasn't been checked yet:
compare the agent backup (or the user's `/var/mail` cron subjects) against `/etc/cron.d/runcloud-<user>` before restoring
anything. Overdue `wp cron event list` dates understate an outage; syslog `(runcloud) CMD` lines are the real record.
⚠️ **RunCloud adds `>> /dev/null 2>&1` to a managed command only when the command has no redirect of its own**
(observed jbm002, 2026-12-02; trigger unconfirmed). Write the log redirect so it's right either way:
`{ <cmd> >/dev/null 2>>/home/runcloud/cron-logs/<app>.log; }`, and check the cron.d line (the API `command` never shows the
suffix). KB 04 has the detail. jbm002's 15 jobs use this form as of 2026-12-02.
**parkshere2022 / 238586 uses a different mechanism, deliberately (decided 2026-09-10):** RunCloud-managed cron
jobs by API (`/etc/cron.d/runcloud-<user>`, `php<ver>rc … wp-cron.php`, `*/10` staggered by minute digit, Woo sites
`*/5`), not a hand-rolled crontab — panel visibility and RAM headroom favor it (it also had two system users until `parkshere` was deleted 2026-12-03). Adopt the
jbm001 *ideas* there, not the file: stderr → `~/cron-logs/<app>.log` (the flat `2>>log` / `>>log 2>&1` forms on Clemente 200747, XIT 187337 and tamper checks 212066/212375/213137 are
fine: checked against that box's cron.d 2026-12-03, and **no line there carries the suffix**, redirect or not. Clemente job 200747 set the pattern — its staging twin 200748 was deleted with the staging webapp 2026-11-01; Punch 187333 retrofitted 2026-10-06 (deleted with `app-punch` 2026-11-16) and XIT 187337 2026-10-16, by PATCH, which needs the full job body —
`label`, `username`, `command`, `minute`/`hour`/`dayOfMonth`/`month`/`dayOfWeek`, `enabled`;
**All 10 WP-Cron jobs log stderr since 2026-12-03** (the last 8 retrofitted by full-body PATCH that day, flat `2>>~/cron-logs/<app>.log` form, verified in cron.d; pre-change state in `~/backups/cron-stderr-retrofit-20261203/`); the box also has 3 flat-site tamper checks, which log. app-wppunch (test fixture) and app-eamill (flat-conversion rollback, job 187338) were deleted 2026-12-03.) and tier only where a queue actually lags.
⚠️ **To turn a cron job on or off, use `PATCH /servers/{id}/cronjobs/{id}/status`, not `enabled`** (found 2026-11-08,
Punch 187333, since deleted). `"enabled": false` or `0` in the full-body PATCH returns *"successfully updated"* and changes nothing.
`/status` takes no body and **flips** the job, so read `enabled` back with a GET after the call (and check that the line
left `/etc/cron.d/runcloud-<user>`). If you call it twice, the job is back where it started.

## Project conventions
Three-tier classification: Tier 1 active builds, Tier 2 live Claude-assisted, Tier 3 legacy.
CLAUDE.md is the source of truth and the flow to Notion is **one-way**, **on request** — after a closer, at a milestone, or every few sessions. Notion is the **portfolio and CRM layer** (cross-project status, clients, agencies, tasks, and a readable page per project); it is not a copy of the technical file.
**"Push" and "sync" mean the same thing: make the project page match reality** — the curated human layer (status, stack one-liner, recent work, links to the triage/work board and the on-box `CLAUDE.md` path) **plus** its Projects/Clients DB properties. The older claude.ai-vs-Claude-Code split between the two verbs is retired, **and that binds claude.ai sessions too**. The statement both surfaces read is the Notion page *"CLAUDE.md ↔ Notion Sync — Workflow Reference"*; this file and that page must agree, and if they ever disagree, say so rather than picking one silently.
**No verbatim `CLAUDE.md` mirrors in Notion (fleet rule, Michael, 2026-11-17).** They rot and then read as authoritative: WCDP, MMHN, JBM, XIT and NLTA each had one retired after it fell months behind a file past ~100KB. Every project's `CLAUDE.md` child page is a **signpost** to the on-box path (the NLTA or JBM signpost is the template). When a push meets a project that still has a mirror, retire it first: check the mirror's distinctive facts against the on-disk `CLAUDE.md` / `docs/` (anything Notion-only, e.g. a curator-only table, is copied to disk before the replace), then replace the page with the signpost. That one replace is the only whole-page write allowed. The file and its `docs/` are backed up with the site.
**On project pages, use surgical edits, never whole-page replacement.** Target line-level strings, batch the safe edits, isolate the risky ones, and re-fetch afterward to verify.
Writes to **Clients/Projects DB records** (as opposed to doc pages) get confirmed with Michael first — those are CRM data, not documentation.
Slash commands in claude-config repo: /wordpress-audit, /wordpress-runcloud.

## Private
@~/.claude/private.md
