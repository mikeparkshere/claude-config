# WordPress on Runcloud
You are helping with WordPress development on a Runcloud-hosted server via VSCode Remote-SSH.

## CRITICAL — Session Startup (Do This First, Every Time)

When this slash command loads, immediately run:

```bash
git -C ~/claude-config pull --ff-only   # step 0 — the master moves; a stale clone is its own trap
ls /home/runcloud/webapps/
```

Then say:

> "This server has the following webapps: [list them]. Which one are we working on today?"

Wait for confirmation. Once confirmed:

**1. Set the working directory for this session:**
```bash
cd /home/runcloud/webapps/[confirmed-app-name]/
```

**2. Confirm you are now in the correct location:**
```bash
pwd
```

**2a. Check the phase gate actually loaded:**
```bash
ls .claude/settings.json 2>/dev/null
```
Claude Code reads project settings **only from the directory the session was launched in**. A `cd` part-way through a session does not load them. If this webapp has a `.claude/settings.json` and the session was launched anywhere else (e.g. `/home/runcloud`, which is the Remote-SSH default), **the phase gate is not in force**: none of its `defaultMode`, `ask` or `deny` rules apply. The giveaway is a LIVE/STAGING project running in auto or default mode instead of `plan`. Stop and say:

> "This webapp has a phase gate (`.claude/settings.json`), but this session was launched from [launch dir], so it isn't loaded. Relaunch from the webapp root: `cd /home/runcloud/webapps/[app]/ && claude` (or open that folder in Remote-SSH), then run `/wordpress-runcloud` again."

Do not continue under the unloaded gate. If Michael explicitly chooses to stay in this session, re-add the gate's `ask` and `deny` rules with `/permissions` before touching anything (`knowledgebase/00-operating-rules.md` → phase contract). Found 2026-09-28 on app-mpdclient: a LIVE+TXN session had been running in auto mode.

**2b. Check the gate matches its template:**
```bash
~/claude-config/bin/set-phase.sh
```
A gate is a copy of a template in `~/claude-config/permissions/`, made when `set-phase.sh --install` last ran. Pulling `claude-config` (step 0) updates the templates but **never the copies**, so a fleet change to a tier reaches a project only when its gate is reinstalled. `DRIFT … differs from <tier>.settings.json` means this project is still on an older rule set: say so, and once Michael OKs it run `~/claude-config/bin/set-phase.sh --install`. The reinstalled gate loads in the **next** session launched from the webapp root, not this one. Any other `DRIFT` line (no rule 0, rule 0 with no file) is a report for Michael, not something to fix on the way past. Added 2026-12-03, when LIVE+TXN option writes moved from `deny` to `ask` (commit `32438db`) and every installed LIVE+TXN gate needed a reinstall to pick it up.

**3. Check for a CLAUDE.md project context file:**
```bash
cat CLAUDE.md
```

If `CLAUDE.md` exists, read it and acknowledge the project context before proceeding. Read its `stack:` line and dispatch on it (`knowledgebase/00`, read protocol step 4): absent or `acss` = the `[stack:acss]` rules apply; `bricks-native` = load the stack file it names, and ignore the ACSS-only paths and rules in this file; `classic-theme` = load `stacks/classic-theme.md`, and ignore the ACSS paths and the Bricks-specific sections of this file (no builder on that stack). If it does not exist, flag this to the user:

> "No CLAUDE.md found for this webapp. I have environment context but no project context. You may want to create one before we proceed — or tell me about the project now."

**3a. Once per box: which webapps are on SEO retainer (DataForSEO gate).**
```bash
python3 -c "import json,os;p=os.path.expanduser('~/.dataforseo/config.json');print('recorded' if os.path.exists(p) and 'retainer' in json.load(open(p)) else 'ASK')"
```
`ASK` means this box has never recorded it. Ask, listing the webapps from step 0:

> "Which webapps on this server are on an SEO retainer? Only those get paid DataForSEO calls."

Write the answer to `~/.dataforseo/config.json` as `"retainer": [...]` plus `"retainer_asked": "<today>"` (keep any
other keys; `mkdir -m 700 ~/.dataforseo` first if needed; `chmod 600` the file). **None is a valid answer:** record
`[]`. Once the key exists, don't ask again. A contract starting or ending is Michael's to raise, and the list is edited then.

**3b. Origin-SSL guard (every session, whole box, read-only, ~20 s):**
```bash
~/claude-config/bin/ssl-check
```
Clean prints one `✅` line. Report that in a line and move on. A `⚠️` line is a cert that will die silently: UNTRACKED
(RunCloud renews nothing), EXPIRED/EXPIRING, MISMATCH (panel and live cert disagree), RENEWAL OVERDUE, or LE+CF RISK
(Cloudflare redirects the http-01 challenge, which caused Montavino's 526 outage on 2026-07-07). Raise it with Michael before the session's task, whichever
webapp it's on. The fix on a Cloudflare-fronted site is an Origin CA cert pasted into RunCloud Custom SSL **by Michael in
the panel**. Never move a key through a terminal or chat. `--all` lists every cert. Skips itself quietly when the box
has no token or doesn't match a RunCloud server.

**4. If CLAUDE.md has a `## Status board` section, report board state before anything else:**

Fetch with the master token from that section (contract and details: `client-status-board` skill):

```bash
curl -s "https://status.michaelparksdesign.com/api/board.php?slug=<slug>&k=<master token>"
```

Report outstanding items and what changed since the last session (most recent dated entry in this CLAUDE.md's session log/changelog; fall back to 7 days). Target shape:

> Status board: 4 outstanding, oldest 9 days (headshots, with the committee).
> Since Tuesday: logo files cleared by Jus B Media — "Dropbox link went out Thursday".

Nothing open and nothing changed → one line: `Status board: clear.` A 404 means the token in CLAUDE.md no longer matches (rotated?) — flag it, do not retry other tokens. No `## Status board` section → skip silently; `set-phase.sh` owns the create-one nudge for DEV projects.

Do not proceed with any tasks until the steps above are complete.

---

## Environment
- Connected via **Remote-SSH** as the `runcloud` webapp user
- WordPress root: `/home/runcloud/webapps/[APP_NAME]/`
- **WP-CLI runs directly from the WordPress root** — no subshell needed (unlike LocalWP)
- All file paths and WP-CLI commands are relative to the confirmed webapp root

---

## Directory Structure

```
/home/runcloud/webapps/[APP_NAME]/
├── wp-config.php
├── wp-content/
│   ├── plugins/
│   │   └── [prefix]-functionality/     ← Project core plugin
│   ├── themes/
│   │   └── bricks-child/               ← Child theme (lean — logic in core plugin)
│   └── uploads/
│       └── automatic-css/
│           ├── automatic-custom-css.css
│           └── automatic-variables.css
```

---

## WP-CLI

WP-CLI runs directly from the WordPress root as the `runcloud` user. No subshell required.

```bash
# Navigate to WordPress root first
cd /home/runcloud/webapps/[APP_NAME]/

# Then run WP-CLI directly
wp plugin list --status=active
wp cache flush
wp core version
wp db export ~/backups/[APP_NAME]/db-$(date +%Y%m%d-%H%M%S).sql   # NEVER a relative path — see below
wp user list
wp db query "SELECT * FROM wp_posts LIMIT 5"
```

⛔ **Never export a database into the webapp root.** The webroot is served, and a relative path like `wp db export backup.sql` lands there. On app-decadescle a `backup.sql` made exactly that way sat in the webroot from 2026-01-27 and was downloaded in full 89 times by 63 IPs before it was found (2026-10-06): user accounts, ~500 form submissions, API keys. Export to `~/backups/<app>/` (outside every webroot, `chmod 600` the file), and when you find a `.sql`, `.zip` or `.daf` inside a webroot, check the nginx access log for downloads before moving it.

---

## Logs & Debugging

Runcloud writes logs to `/home/runcloud/logs/`, **not** inside the webapp directory. Naming convention: `<app-name>_error.log`. **Where they live, and whether PHP errors are in them at all, depends on the box's web server.** Check before you trust a log:

```bash
ls -d /home/runcloud/logs/apache2 /home/runcloud/logs/nginx 2>/dev/null   # present = nginx→Apache hybrid
ls /home/runcloud/logs/[APP_NAME]_*.log 2>/dev/null                       # flat = OpenLiteSpeed
```

**nginx → Apache hybrid** (subdirectories exist):
```bash
# PHP / Apache (proxy_fcgi) — primary app errors, as AH01071 'PHP message: …' lines
tail -f /home/runcloud/logs/apache2/[APP_NAME]_error.log

# Nginx errors
tail -f /home/runcloud/logs/nginx/[APP_NAME]_error.log

# Always check error log after making changes
tail -50 /home/runcloud/logs/apache2/[APP_NAME]_error.log
```

**OpenLiteSpeed** (flat directory, no `apache2/` or `nginx/`; sites usually run LiteSpeed Cache):
```bash
tail -50 /home/runcloud/logs/[APP_NAME]_error.log    # web-server errors ONLY
tail -50 /home/runcloud/logs/[APP_NAME]_access.log
```
⚠️ **On OLS the error log does not record PHP errors.** A quiet error log there proves nothing about PHP. To check for PHP errors, temporarily set `WP_DEBUG` + `WP_DEBUG_LOG` to a path **outside the webroot**, crawl, then revert. That's a live `wp-config.php` edit, so ask first (auto mode blocks it). Without it, the most you can say is "no errors in rendered output." Found on app-sheer, 2026-11-30: the session looked under `apache2/`, found nothing, and the real log had only static-file PATH_INFO errors, no PHP lines at all. The `.htaccess` and `x-runcloud-cache` notes in the global CLAUDE.md are hybrid-only too (KB `04`, the OLS section). The webroot-dump warning below applies on OLS too: a `.sql` in the webroot is served as `text/x-sql` with a 200 (app-sheer, same day).

### ⚠️ Scope every search to the current log file

That directory holds **rotated** logs alongside the live ones, and they are not small — individual `.log-YYYYMMDD` and `_access.log` files reach hundreds of megabytes. A shared box runs many webapps against finite RAM, so a wildcard search across the directory is a real way to get a command OOM-killed:

```bash
# DON'T — unbounded, spans every rotated log for every app on the box
grep -r "pattern" /home/runcloud/logs/apache2/

# DO — one app, current log, and check the size first
cd /home/runcloud/logs/apache2/      # OLS: cd /home/runcloud/logs/
stat -c '%s %n' [APP_NAME]_error.log
export LC_ALL=C            # byte-wise matching, materially faster on large files
grep -ac "pattern" [APP_NAME]_error.log; echo "exit=$?"
```

Use `-a` (the logs contain binary-looking bytes and `grep` will otherwise report "binary file matches" and print nothing useful), and prefer `-c` first — a count proves the search ran and tells you whether the full output is worth asking for.

**Check the exit status.** A killed `grep` and a `grep` with no matches both print nothing; `137` means the kernel killed it, `1` means it genuinely found nothing. Reporting the second when it was really the first is how a false "the log is clean" gets written into a project file — see `knowledgebase/00-operating-rules.md` → *Evidence discipline*.

To narrow by time before searching content, anchor on the log's date prefix rather than scanning the whole file:

```bash
grep -a '^\[Wed Aug 05 1[0-9]' [APP_NAME]_error.log | grep -ac "pattern"
```

---

## Development Preferences

- **ACF Pro** for all custom fields — ALWAYS use `acf_add_local_field_group()` for field registration, never UI-only
- **Bricks Builder** for page building with dynamic data from helper functions
- **ACF Local JSON** enabled for field sync and version control
- **ACSS v3** is the CSS framework — never work around it or replace it `[stack:acss]`
- All custom post types, taxonomies, ACF fields, and options pages go in the **project core plugin**
- WPCodeBox snippets approved on staging must be migrated to the core plugin before go-live

---

## Site Functionality Plugin

Every project has a dedicated core plugin. All custom PHP lives here — never in functions.php.

```
wp-content/plugins/[prefix]-functionality/
├── [prefix]-functionality.php       ← Main plugin file, headers, constants
├── inc/
│   ├── post-types.php               ← CPT registrations
│   ├── taxonomies.php               ← Custom taxonomy registrations
│   ├── acf-fields.php               ← ACF field groups for CPTs
│   ├── options-pages.php            ← ACF options page registrations
│   ├── options-fields.php           ← ACF field groups for options pages
│   └── helper-functions.php        ← Helper functions for accessing options data
└── acf-json/                        ← ACF local JSON sync directory
```

Plugin header template:
```php
<?php
defined('ABSPATH') || exit;
/**
 * Plugin Name: [CLIENT NAME] — Core Functionality
 * Description: Site-specific functionality for [CLIENT NAME]
 * Version: 1.0.0
 * Author: Michael Parks Design
 */
```

---

## CSS / Style Locations (Bricks + ACSS + WPCodeBox) — items 3–4 are `[stack:acss]`

When looking for CSS styles, check these locations in order:

```bash
# 1. Bricks Global Classes (most common for component styles)
wp option get bricks_global_classes --format=json | grep -i "class_name"

# 2. Bricks Template Styles
wp post list --post_type=bricks_template --format=table
wp post meta get [ID] _bricks_page_header_2

# 3. ACSS Custom CSS
cat wp-content/uploads/automatic-css/automatic-custom-css.css

# 4. ACSS Variables
cat wp-content/uploads/automatic-css/automatic-variables.css

# 5. WPCodeBox Snippets
wp post list --post_type=wpcodebox --format=table
wp post get [ID] --field=post_content

# 6. Child Theme
cat wp-content/themes/bricks-child/style.css

# 7. Bricks Page Settings (page-specific CSS)
wp post meta get [PAGE_ID] _bricks_page_settings
```

---

## Common Workflows

- **Custom Post Types** — Register in core plugin `inc/post-types.php`
- **Custom Taxonomies** — Register in core plugin alongside CPTs
- **Custom Fields** — Use ACF Pro with `acf_add_local_field_group()` in `inc/acf-fields.php` or `inc/options-fields.php`
- **Options Pages** — Register in `inc/options-pages.php` with fields in `inc/options-fields.php`
- **Helper Functions** — Create in `inc/helper-functions.php` for easy access to options data
- **Page Building** — Bricks Builder with dynamic data from helper functions

---

## ACF Field Group Template

Use this template when creating ACF field groups programmatically:

```php
add_action( 'acf/include_fields', function() {
    if ( ! function_exists( 'acf_add_local_field_group' ) ) {
        return;
    }

    acf_add_local_field_group( array(
        'key'    => 'group_unique_key',
        'title'  => 'Field Group Title',
        'fields' => array(

            // Text
            array(
                'key'         => 'field_unique_key_text',
                'label'       => 'Text Field',
                'name'        => 'text_field',
                'type'        => 'text',
                'placeholder' => '',
            ),
            // Textarea
            array(
                'key'  => 'field_unique_key_textarea',
                'label' => 'Textarea',
                'name'  => 'textarea',
                'type'  => 'textarea',
                'rows'  => 4,
            ),
            // WYSIWYG
            array(
                'key'          => 'field_unique_key_wysiwyg',
                'label'        => 'Content',
                'name'         => 'content',
                'type'         => 'wysiwyg',
                'tabs'         => 'all',
                'toolbar'      => 'full',
                'media_upload' => 1,
            ),
            // Image
            array(
                'key'           => 'field_unique_key_image',
                'label'         => 'Image',
                'name'          => 'image',
                'type'          => 'image',
                'return_format' => 'array',
                'preview_size'  => 'medium',
            ),
            // Gallery
            array(
                'key'           => 'field_unique_key_gallery',
                'label'         => 'Gallery',
                'name'          => 'gallery',
                'type'          => 'gallery',
                'return_format' => 'array',
                'preview_size'  => 'medium',
            ),
            // URL
            array(
                'key'         => 'field_unique_key_url',
                'label'       => 'URL Field',
                'name'        => 'url_field',
                'type'        => 'url',
                'placeholder' => 'https://',
            ),
            // True/False
            array(
                'key'   => 'field_unique_key_bool',
                'label' => 'Boolean Field',
                'name'  => 'boolean_field',
                'type'  => 'true_false',
                'ui'    => 1,
            ),
            // Date picker
            array(
                'key'            => 'field_unique_key_date',
                'label'          => 'Date Field',
                'name'           => 'date_field',
                'type'           => 'date_picker',
                'display_format' => 'F j, Y',
                'return_format'  => 'Y-m-d',
            ),
            // Select
            array(
                'key'     => 'field_unique_key_select',
                'label'   => 'Select',
                'name'    => 'select_field',
                'type'    => 'select',
                'choices' => array(
                    'option1' => 'Option 1',
                    'option2' => 'Option 2',
                ),
            ),
            // Relationship
            array(
                'key'           => 'field_unique_key_relationship',
                'label'         => 'Related Posts',
                'name'          => 'related_posts',
                'type'          => 'relationship',
                'post_type'     => array( 'post' ),
                'return_format' => 'object',
            ),
            // Repeater
            array(
                'key'        => 'field_unique_key_repeater',
                'label'      => 'Repeater',
                'name'       => 'repeater',
                'type'       => 'repeater',
                'layout'     => 'block',
                'sub_fields' => array(
                    array(
                        'key'   => 'field_unique_key_repeater_title',
                        'label' => 'Title',
                        'name'  => 'title',
                        'type'  => 'text',
                    ),
                ),
            ),

        ),
        'location' => array(
            array(
                array(
                    'param'    => 'post_type',
                    'operator' => '==',
                    'value'    => 'post_type_slug',
                ),
            ),
        ),
        'position'        => 'normal',
        'style'           => 'default',
        'label_placement' => 'top',
        'active'          => true,
    ) );
} );
```

---

## Search Console + GA4 data (per-client service accounts)

Scripts: `~/claude-config/bin/gsc.py` and `ga4.py`: self-contained (system `cryptography` + `requests`), read-only scopes.
**One service account per client, granted on that client's properties only, key only on the box that hosts the client.**
One shared key that reads every client means one leak exposes all of them, and offboarding a client means rotating everyone.

Per-client files live in `~/.gsc/` (dir 700, files 600, outside every webroot), named after the webapp:
```
~/.gsc/<app>-sa.json   # the key: downloaded from GCP, scp'd from the Mac, never pasted into chat
~/.gsc/<app>.json      # {"key": "~/.gsc/<app>-sa.json", "ga4_property": "123456789", "gsc_site": "sc-domain:example.com"}
```
The scripts pick the profile from the webapp you are in, so inside `/home/runcloud/webapps/<app>/` no flags are needed.
Elsewhere: `--client <app>`. If the box has exactly one profile, it's used automatically. `--key/--property/--site` override.

New client:
1. GCP (the agency's project) → IAM → Service accounts → create `<client>-reporting`, **no project roles** → Keys → JSON.
2. Search Console → property → Users and permissions → add the SA email as **Restricted**.
3. GA4 → Admin → Property access management → add the SA email as **Viewer**. Note the property ID.
4. From the Mac: `scp <key>.json <box>:~/.gsc/<app>-sa.json`; write the profile; `chmod 700 ~/.gsc; chmod 600 ~/.gsc/*.json`.
5. Verify: `gsc.py sites` must list **only** this client's property (anything more = over-granted SA); `ga4.py metadata` → `Access OK`.
6. Record the SA email + property IDs in the webapp's CLAUDE.md. Then remove any older shared SA from the client's properties.

Gotchas: GSC lags ~2–3 days (set `--end` accordingly); GA4 "Conversions" is now `keyEvents`; `ga4.py --limit` defaults
to 50 and sorts by the first metric, so rare events get truncated (use `--limit 500` when hunting one).

---

## DataForSEO (agency-wide account, spend-capped)

Script: `~/claude-config/bin/dfs.py`: live SERPs with AI Overview references, keyword search volume, and a domain's
ranked keywords. It answers what GSC can't: a **real organic rank** (GSC averages fold AI Overview citations and the
local pack into "position"), whether the site is **named or only cited** in an AI Overview, and **volume** for terms a
site doesn't rank for yet.

```bash
python3 ~/claude-config/bin/dfs.py serp "deck builder near me" --coord "40.71,-74.01" --aio --find example.com
python3 ~/claude-config/bin/dfs.py volume "patio cost" "deck cost" --location "United States"
python3 ~/claude-config/bin/dfs.py spend      # this box: today / month / by webapp
python3 ~/claude-config/bin/dfs.py balance    # account balance (free)
# A saved term set, both devices, raw JSON per term (plan + worst case first; --go to spend), then a free diff:
python3 ~/claude-config/bin/dfs.py serp-set terms.txt --depth 50 --out ~/backups/<app>-serp-<date> [--go]
python3 ~/claude-config/bin/dfs.py serp-diff OLD_DIR NEW_DIR --find example.com --watch rival1.com,rival2.com --find-name "Example Co"
```

**Adult sites: add `--safe-off`** (sends `&safe=off`). Without it SafeSearch strips most of the real results and the
rank you read is fiction. Depth goes to 50 (about $0.01 a call). `--mobile-os ios|android` pins the mobile OS
(DataForSEO defaults to android). Use the same flags as the baseline you're diffing against, or the diff measures your
flags. **Google wraps result links in `google.com/goto`, so DataForSEO's `domain` reads `google.com`;** `dfs.py` reads
the real site from `breadcrumb`. Any one-off script over the raw JSON has to do the same (ECT, 2026-12-05). **AI Overview references on mobile are goto links too, and carry no breadcrumb:** the site shows only in
`source` (its display name). Pass `--find-name "<site name as Google shows it>"` to `serp` and `serp-diff`, or mobile
citations read as zero; `serp-diff` then reports searches citing the site and references, old -> new. And match the
site strictly: a loose brand-word match ("miller") counts other sites that mention the brand (MMHN, 2026-12-09).

**For local SEO, always pass `--coord "lat,lng"` of the town and `--aio`.** Found on the first live runs
(2026-11): small towns are often not valid `--location` names (task error 40101, unbilled), and local results
change completely between the nearest metro and the town itself (one search showed the site nowhere on page one from
the metro, and **#1 and named in the AI Overview** from the town). The AI Overview renders asynchronously and is
often absent without `--aio`. GSC's "average position" blends every searcher, device, image block and AI Overview; a
live check is one search from one place, so check the specific rows you'll show a client, and expect some GSC top
positions to not reproduce.

**It costs real money on one shared account, so:**
- ⛔ **SEO-retainer sites only.** Paid calls run only for webapps in `"retainer"` in `~/.dataforseo/config.json`
  (recorded at session startup, step 3a). The script refuses anything else, including a call it can't tie to a
  webapp (use `--client NAME` outside `/webapps/<app>/`). **No retainer, no spend, unless Michael asks for an
  override.** An override is a dated entry, added only at his request, with the reason in his words:
  `"overrides": {"app-x": {"until": "2026-11-20", "why": "Michael: one-off competitor read"}}`. Keep it short;
  it expires on its own. Every ledger row records whether it ran under retainer or override.
- ⛔ **Raising a cap or adding an endpoint needs Michael's OK in the session.** Caps live in `~/.dataforseo/config.json`
  (defaults: **$0.25 per call · $2 per box per day · $15 per box per month**) and are checked before every paid call
  against a worst-case estimate. There is deliberately no flag to exceed one.
- **Batch, don't loop.** `volume` takes up to 100 keywords in one call for the price of one. A shell loop over `serp`
  is the way to run up a bill; if a task needs more than ~20 SERPs, say so and get a go-ahead first.
- **`--dry-run` first** for anything new: it prints the request and the worst-case cost and calls nothing.
- Repeats are free for a while (cache: SERP 24 h, volume 30 days, ranked 7 days). `--fresh` pays again.
- Every paid call is logged with its **billed** cost to `~/.dataforseo/ledger.jsonl` (with the webapp and `--note`).
  If one call ever bills high, the estimate for that endpoint rises to match and the per-call cap starts refusing
  it. That's a signal to look, not a bug to clear.
- The caps are **per box**. The account-wide backstop is the spending limit in the DataForSEO dashboard.

Setup on a new box: record the retainer list (step 3a), then from the Mac, `scp` a one-line `login:password` file (the **API** login from the dashboard, not
the account password) to `~/.dataforseo/credentials`, then `chmod 700 ~/.dataforseo; chmod 600 ~/.dataforseo/credentials`.
The script refuses a credentials file anyone else can read. Never in this repo, never in `~/.env`, never pasted
into chat. Verify with `dfs.py balance`.

## Suspending a site (billing hold)

`~/claude-config/bin/site-suspend on|off <app>` (and `status`) puts any hybrid webapp behind a 503 "temporarily unavailable" page and purges the page cache; `off` restores `.htaccess` exactly. Mechanism, flags and limits: `knowledgebase/04-hosting-cutover.md`, the `site-suspend` entry. Record the suspension in the webapp's CLAUDE.md.

---

## Audit Mode

Auditing an existing site is its own command: **`/wordpress-audit`**. It layers on top of this session — webapp root, WP-CLI access and CLAUDE.md context carry over, so do not re-run the webapp selection step. Run it rather than improvising an inventory here.

---

## PHP Coding Standards

- Every PHP file begins with `defined('ABSPATH') || exit;`
- Prefix all functions, hooks, and globals with `[prefix]_`
- Sanitize and escape all inputs/outputs
- Apply capability checks where needed
- No logic in `functions.php` — child theme stays lean
- No custom code outside the core plugin on production
