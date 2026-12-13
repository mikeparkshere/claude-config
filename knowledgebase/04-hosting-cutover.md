# 04 — Hosting, Cutover & Performance

**How the hosting layer behaves, and what bites during a go-live. The ops accumulator.**

Established 2026-07-15 at the TAB harvest. Verified against RunCloud (hybrid Nginx+Apache, PHP 8.4) / RunCache 0.1.0 / Cloudflare / ShortPixel / Perfmatters.

---

## How this file works

Same contract as `03`: **inherited, not authored**. A lookup catalog, consulted by symptom — not read cover to cover. Same seam, same entry format, same bar (>~15 minutes to figure out, likely to bite again), same go-live harvest.

**Why this file exists separately from `03`.** `03` is the build stack — how Bricks, ACSS, ACF and WS Form behave while you build. This file is the layer underneath and after: the box, the CDN, the caches, the cutover itself. They're different domains and you consult them at different moments. Mixing them made `03` slower to scan by symptom, which is `03`'s whole job.

**Scope note.** `00` originally scoped the knowledgebase to *"Local → Staging → go-live"* and explicitly not to live-site maintenance. This file deliberately extends past that line: a cutover IS the end of the lifecycle, and the post-launch performance entries were bought at real cost on a real launch. The scope grew; that's an honest expansion, recorded here rather than left implicit. See `00`.

**Entry format** — match it exactly:

```
### [Short pattern title — what you would search to find this]
**Symptom / When:** [the observable failure]
**Why:** [the underlying mechanism, briefly]
**Fix:** [the actual fix, copy-pasteable where possible]
**First seen:** [project], [YYYY-MM-DD] — [the concrete incident]
```

---

# === ESTABLISHED — "we know" ===

## RunCloud

### RunCloud hybrid (Nginx+Apache) static files — file mode is the universal control; `.htaccess` protects only what Nginx doesn't serve itself
**Symptom / When:** Project docs left in the public web root (`docs/`, `assets/`, `notes/`, a stray `.html`/`.png`/`.csv`) stay reachable at HTTP 200 even with a per-dir `Require all denied` `.htaccess` and a root `<FilesMatch>` deny. Confusingly the protection is **partial** — most files 403, but a few static ones leak, and **not by extension** (one `.png` leaks while sibling `.png`s 403). Reads like a random misconfiguration.
**Why:** Two independent controls, and only one is universal. Full probe matrix (mode × extension, fresh never-requested filenames, JBM 2026-09-03):

| | `.md` | `.json` | `.sql` | `.html` | `.txt` | `.css` | `.js` |
|---|---|---|---|---|---|---|---|
| **file mode** `600` → 403 / `644` → 200 | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **`.htaccess` deny** (at mode `644`) | **403** | **403** | **403** | 200 | 200 | 200 | 200 |

1. **File mode is universal.** `o-r` → 403, `o+r` → 200, for every extension. This is the control to reach for first, and the one that needs no reasoning about which layer serves what.
2. **`.htaccess` is a real second control — for extensions Nginx does not serve itself.** Nginx fronts genuine web extensions (`.html`, `.txt`, `.css`, `.js`, images) directly and never consults Apache, so Apache rules are a true no-op **for those**. Everything else (`.md`, `.json`, `.sql`, `.daf`, `.bak`, `.csv`) is punted to Apache, where `.htaccess` applies normally.

⚠️ **This entry previously said "the discriminator is the permission bit, not the extension and not the `.htaccess`." That is wrong**, and it steered projects away from a working defence. The extension determines *which* control applies; both are real. Use **both**: mode for everything, plus an `.htaccess` deny in doc directories — because **new files land `644` by default**, and mode alone protects only the files you remembered to chmod.

⚠️ **Beware the cache when testing.** RunCloud Hub serves the pre-change response over a rule that is already live (`x-runcloud-cache: HIT`), so a correct fix reads as a failed one. Purge Hub (`wp runcloud-hub purgeall`) **then** Cloudflare, and cache-bust (`?cb=$RANDOM`) when curling for the status code. This is how the original wrong diagnosis was produced.
📌 **RunCache is a different plugin with a different header** — on a site running RunCache 1.x (not Hub) the header is `x-runcache-status` (`HIT`/`STORE`) + `x-runcache-type`, and the purge is `wp runcache purge`. Seen on TAB, 2026-11-08 (RunCache 0.1.0 → 1.1.0); `x-runcloud-cache` is absent there.

⚠️ **But `?cb=` verifies the RESPONSE, never the Hub cache — the two questions need opposite tools** (amended JBM, 2026-09-03). A cache-buster is right here, where the question is "does this file 403 now". It is wrong the moment the question becomes "did my purge land", because **an unrecognised query string bypasses Hub by design** (`allow_query_onn: 0`, and `cb` is not in `ignore_query_mch`) — so every URL reads `BYPASS` and a fully-caching site looks like it caches nothing. Reading Hub state through Cloudflare fails the other way: **CF caches the origin's `x-runcloud-cache` header along with the body**, so a stored `HIT` survives a real purge and the purge reads as a no-op (`cf-cache-status: HIT` is the tell). To read Hub, go origin-direct with no query string, warming twice to reach `HIT` first:
```bash
O="--resolve <domain>:443:127.0.0.1 -k"
curl -sI $O https://<domain>/ | grep -i x-runcloud-cache   # warm ×2 → HIT
wp runcloud-hub purgeall
curl -sI $O https://<domain>/ | grep -i x-runcloud-cache   # expect MISS
```
**First seen:** JBM, 2026-09-03 — verifying a Hub purge produced two confident opposite wrong conclusions in one afternoon ("`purgeall` is broken", then "Hub isn't caching at all"), both from reading the right header through the wrong instrument.
**Addendum (Decades, 2026-11-16): Duplicator Pro's build *logs* leak too, even when the archive doesn't.** `wp duplicator build --dir <outside the webroot> --delete` copies the package out and deletes it from `backups-dup-pro`, but writes the build log to `wp-content/duplicator-backups/logs/<package>_log.txt`, which nginx served **200** (older scheduled-build logs beside it too). The log names the archive, the paths and the exclusion list. Move it out with the package, and on any site that runs Duplicator add the panel rule below (`location ^~ /wp-content/duplicator-backups/`).
**Addendum (MMHN, 10/08/2026): `.zip` is nginx-served too, which matters for backup plugins.** In a scratch dir with `Require all denied`, a probe `.log` → **403** but `x_archive.zip` → **200**. So `.htaccess` cannot protect backup archives on a hybrid webapp. Duplicator 5's `wp-content/duplicator-backups/` (archives + build logs that name them) served 200 until a panel NGINX rule (`location.main-before`, its own entry, no comments): `location ^~ /wp-content/duplicator-backups/ { return 404; }`. `^~` stops nginx from evaluating the regex static-file locations. Verify with fresh probe files (`.zip`, `.daf`, `logs/*.log`) from outside, then delete them.
**Addendum (MMHN, 2026-10-01/02): tools create `664`, a filename can hide from a typed path, and the panel nginx route works.** (1) Anything a tool writes under umask 002 lands **`664`**, world-readable like `644`. A just-written cutover runbook (live IP, DNS records), a backlog and a client brief all served 200 from staging. Sweep with `find docs scripts mockups CLAUDE.md .claude -type f -perm -o=r`; `chmod o-rwx` on a scripts directory itself also stops its PHP executing over HTTP while WP-CLI as the owner is unaffected. (2) macOS screenshot names carry a **U+202F narrow no-break space** before AM/PM (`Screenshot … at 7.17.43 PM.png`). A typed `chmod`/`curl` with an ordinary space misses the file, and the false 404 "proves" it isn't exposed while the real file serves 200. Use `find . -name 'Screenshot*' -exec chmod o-rwx {} +` and test with the real bytes URL-encoded (`%E2%80%AF`). (3) **Structural fix, panel:** Web Application → NGINX Config → type `location.main-before`, content `location ~* ^/(docs|scripts|mockups|assets|\.claude)(/|$) { return 404; }` plus `location = /CLAUDE.md { return 404; }`. Verified by request: every project path 404 (including `.php` under them, mixed case) while the site, REST, favicon and manifest stayed 200. ⚠️ **Paste nginx config without comments**: a wrapped comment line lost its `#` and `nginx -t` failed with `unknown directive`. `return 404` alone is enough; `return` runs before access checks, so a `deny` beside it is dead.
**Addendum (Clemente, 2026-09-10): a wider per-extension list, and what does NOT cover working files.** (1) Probed per extension in a scratch dir carrying `Require all denied`: Apache saw, and so denied, `.md .pdf .docx .php .json .sql .tsv .py .bak .xml` and bare directory paths; nginx served `html png webp svg txt js css jpg` itself (`server: nginx-rc`, nginx `expires` headers), still 200. A `RewriteRule … - [F]` cannot reach those either: it is still Apache. (2) **Coming-soon / maintenance mode and `blog_public = 0` protect nothing here.** Both act inside WordPress, and a static file never reaches PHP. Duplicator packages carry every webroot working folder (`docs/`, `assets/`, `mockups/`, `wireframes/`) to every environment, so a staging box behind coming-soon and a live site serve them alike. (3) When appending a project block after `# END WordPress`, **add a newline first**: the stock file has none at the end, and a line reading `# END WordPress# BEGIN <yours>` matches WordPress's end marker in `insert_with_markers()` (a substring match), so the next permalink flush clobbers your block. (4) The panel `location.main-before` route closed the nginx-served half, as in the MMHN addendum, with `location ~ ^/(docs|bin|assets|mockups|wireframes)(/|$) { return 403; }` and `location ~* \.md$ { return 403; }`. Verified: every remaining file 403 with `server: nginx-rc` on the 403 (nginx answers first), while pages and `wp-content/plugins/*/assets/` stayed 200. The location regex is anchored at the webroot, so plugin `assets/` directories are untouched. A non-existent path under a denied directory now 403s at nginx instead of reaching the WordPress 404, which is expected. Keep the `.htaccess` block as the second layer. Before denying a folder, grep plugin, theme, generated CSS, `wp_postmeta` and `wp_options` for references to it.

*(Open: the mode behaviour is verified but unexplained. On JBM both `httpd` and `nginx-rc` run workers as `runcloud`, the file owner, so the "Nginx doesn't run as the owner" explanation does not hold. Recorded as observation, not mechanism.)*
**Fix:** Perms first, then a deny as the net that catches the next file:
```bash
chmod -R o-rwx docs assets notes && chmod o-rwx CLAUDE.md
printf 'Deny from all\n' > docs/.htaccess          # works for .md/.json/.csv, no-op for .html/.txt
# root: extend the deny to non-web extensions that shouldn't be reachable at all
# RedirectMatch 403 (?i)^/[^/]+\.(sql|daf|bak|orig|save|log|md)$
wp runcloud-hub purgeall && wp eval 'jbm_cloudflare_purge_all();'
curl -s -o /dev/null -w '%{http_code}\n' "https://<site>/docs/<file>.md?cb=$RANDOM"   # expect 403
```
Owner (the PHP-FPM/Apache user) keeps full access, so the site and any Remote-SSH session are unaffected. Verify by curling each file — a `200` means it's still leaking. Note `wp-config.php` returning 200 with a **0-byte body** is fine (PHP executed, no source emitted); `.htaccess` is 403 because nginx-rc blocks dotfiles natively regardless of perms.
**Also:** the per-webapp Nginx vhost (`/etc/nginx-rc/conf.d/*.conf`) is root-owned and unreadable to the webapp user, and the RunCloud API does not expose it — editing Nginx is not an available lever without panel or root access. Perms need none of them. With panel access it is a real lever: a `location.main-before` custom config (see the MMHN addendum above).
**Other stacks, and the root cause on Local:** on **pure Apache** (no nginx in front) the `.htaccess` deny covers every extension: `<FilesMatch "\.(md|log|sql|env|bak)$"> Require all denied </FilesMatch>` after `# END WordPress`. On OpenLiteSpeed it doesn't carry at all (see "Moving a hybrid build to an OpenLiteSpeed box…"). The docs get there in the first place because Local keeps the project root at `app/` but the web root one level down at `app/public/`, where `CLAUDE.md`, `docs/`, `.claude/` and `local-xdebuginfo.php` accumulate, and Duplicator packages from the web root. **Best fix is relocation, not a deny:** exclude them with Duplicator file filters, or after install move them to the parent of the docroot (the same shape as Local) and run sessions from there. Delete the Local-only residue outright.
**First seen:** TAB, 2026-06-27 — a cutover left project docs in the web root; 3 of ~100 files (two `.html` + one `.png`, all `644`) leaked at 200 while `600` favicons were already 403. `chmod -R o-rwx` flipped all to 403 with zero site impact, and superseded a planned "needs an Nginx deny rule via the panel" workaround. **Mechanism corrected JBM, 2026-09-03** — the TAB incident was real and the fix was right, but the *diagnosis* over-generalised from `.html`/`.png` (genuinely Nginx-served) to all extensions. JBM then repeated the error in reverse: a 07-30 sweep concluded `.htaccess` was a no-op for `.md`, chmod'd the files it found, and left ten `/docs/` files at `644` and publicly readable for five more weeks — a per-directory `Deny from all` would have caught every one. Probe matrix run 09-03 settled it; the original 07-30 test failed to the Hub-cache trap noted above. **Extended THT, 2026-09-14** — on a pure-Apache shared host, a Duplicator package built from Local's web root shipped `CLAUDE.md`, `docs/`, `.claude/` and `local-xdebuginfo.php`, all downloadable; two of the docs named the SSH user and the hosting account's group.

### A static file is served untyped — no `Content-Type`, or `application/octet-stream` — because its extension is missing from the server's mime map (`.webmanifest`, `.avif`)
**Symptom / When:** A file returns `200` with the right bytes, but its type is wrong while its neighbors are fine: `curl -o /dev/null -w '%{content_type}'` comes back **empty**, or reads `application/octet-stream`. Which one you see depends on the server: with a `default_type` configured (nginx's usual `default_type application/octet-stream`) the unmapped file gets that; with none set, it gets no header at all. Two confirmed cases: a `site.webmanifest` shipped as a static file, and **every `.avif` ShortPixel generates**, while the `.jpg`/`.webp` beside it are typed correctly. Easy to ship unnoticed: browsers sniff and render anyway, and no WordPress-side check sees it, because WordPress never handles the request.
⚠️ **Check `Cache-Control` too, not just the type.** On a shared Apache box the untyped `.avif` came back with **neither** header, while its siblings carried a year:
```
poster.jpg    type=image/jpeg  cache=max-age=31536000
poster.webp   type=image/webp  cache=max-age=31536000
poster.avif   type=-           cache=-
```
That fits a vhost that keys expiry off the **resolved MIME type** (`ExpiresByType`), so an unmapped extension loses its caching directive as a second-order effect. The vhost was root-only and not read, so the mechanism is inferred; the measurement is fact.
**Why:** The server types a static response purely from the extension, via its mime map. Stock maps can predate these extensions: verified on one shared Apache host, `/etc/mime.types` carried `image/webp webp` and **no** `avif` entry. (Whether a given Apache ships a `.webmanifest` mapping was not checked; look before assuming.) Spec types are `application/manifest+json` and `image/avif`. WordPress's `mime_types` filter does **not** help: it governs uploads and WP-served files, not static assets the web server hands back directly.
**Fix:** Two routes, and which one depends on who authors the file.
- **A file you author (the manifest): render it through PHP.** A rewrite endpoint that sets the header itself is correct on every environment with no server config to remember, and lets `start_url` / `scope` / icon URLs derive from `home_url()`, so it survives being cloned to staging or production:
```php
header( 'Content-Type: application/manifest+json; charset=' . get_bloginfo( 'charset' ) );
echo wp_json_encode( $manifest, JSON_UNESCAPED_SLASHES | JSON_PRETTY_PRINT );
exit;
```
**Watch for:** `redirect_canonical` runs on `template_redirect` before your handler and treats the unrecognized path as a trailing-slash candidate (a dot in the path does not exempt it), so every request first eats a `301` to `/site.webmanifest/`, and user agents that don't follow it see no manifest. Suppress it for that request only, gated on your own query var: `add_filter( 'redirect_canonical', fn( $r ) => get_query_var( 'my_var' ) ? false : $r );`.
- **A file a plugin generates (`.avif` from ShortPixel): fix the server's mime map**, since a PHP endpoint can't front every media file. Establish the actual server first (`curl -skI https://<host>/ | grep -i '^server:'`). Local is a live example of the confusion: a site can carry a `logs/apache/` directory while being served by nginx, so check the response header, not the filesystem.
  - **nginx:** `types { application/manifest+json webmanifest; image/avif avif; }` in the server config. On RunCloud that is a panel or root edit; the API can't write nginx config.
  - **Pure Apache:** `.htaccess` after `# END WordPress`. ⚠️ Expected to work, since Apache serves the file itself, but the `.avif` fix was **still pending verification** when recorded:
```apache
AddType application/manifest+json .webmanifest
AddType image/avif .avif
```
  - **RunCloud hybrid, `.webmanifest`: root `.htaccess` `AddType` WORKS (verified MMHN).** RunCloud's nginx `mime.types` ships only the obsolete `application/x-web-app-manifest+json` (mapped to `.webapp`), so nginx doesn't claim `.webmanifest` and hands it to Apache, which served it with no type until the `AddType` landed (wrap it in `<IfModule mod_mime.c>`). Verify: `curl -sI https://<site>/site.webmanifest | grep -i content-type` → `application/manifest+json`.
  - ✅ **RunCloud hybrid, `.avif`: nothing to fix (verified 2026-11-21, mpd2026).** RunCloud's nginx claims `.avif` and serves it
    itself with `content-type: image/avif` and `cache-control: max-age=2592000`, at origin and through Cloudflare. Checked on a TAB
    ShortPixel AVIF (nginx-style ETag). The `.htaccess` `AddType` question doesn't arise, since Apache never sees the file.
  - **Cutover:** a root `.htaccess` block and root-level files (a favicon package, the manifest) don't travel with a wp-content-only deploy. Keep a canonical copy in the core plugin and redeploy them to the new web root.
**Verify:** `curl -sk -o /dev/null -D - "<url>?cb=$RANDOM" | grep -iE 'content-type|cache-control'`. The cache-buster matters because a static cache serves the pre-change copy. For the PHP endpoint, the FIRST response must be `200` (following redirects hides the 301).
**Impact, which differs per case (don't generalize the "low" verdict):** `.webmanifest` is genuinely low: browsers parse it anyway, so close it at cutover, not as a blocker. `.avif` is **not** low: ShortPixel's Global `<picture>` method emits `<source type="image/avif">` for every optimized image, and the lost `Cache-Control` re-fetches the format doing the largest byte win on every view. Fix before launch.
**First seen:** WCDP, 2026-08-08 — the static manifest served as octet-stream on Local (nginx) before switching to a PHP endpoint; the canonical 301 surfaced on the endpoint the same day (WP 7.0.3). THM, 2026-08-11 — the same manifest case on Local nginx, but with **no** Content-Type rather than octet-stream, caught by checking `content_type` on each favicon file instead of only the status code. **Extended THM/THT, 2026-09-18** — every `.avif` across two sites on a shared Apache box, found incidentally while spot-checking that ShortPixel files still served after an ownership repair. **MMHN, 2026-07-18** — a static `site.webmanifest` on a RunCloud hybrid webapp served with no Content-Type; fixed by root `.htaccess` `AddType`, which settled the hybrid question for `.webmanifest`.

### RunCloud Let's Encrypt via API — `environment` is `live` (not `production`), and issuance takes minutes (poll ≥15)
**Symptom / When:** `POST /servers/{id}/webapps/{wid}/ssl` to issue LE. (1) `"environment":"production"` → 422 "selected environment is invalid." (2) After a valid request, `validUntil` stays `null` and 443 stays closed for several minutes — which reads as failure.
**Why:** RunCloud's LE env enum is `live`/`staging`. And issuance (HTTP-01 validation + nginx deploy) is an **async background job** that commonly takes ~8–10 minutes, not seconds — a 5-minute poll times out before the cert lands.
**Fix:**
```json
{"provider":"letsencrypt","authorizationMethod":"http-01","environment":"live","enableHttp":true,"enableHsts":false}
```
Required: `provider`/`enableHttp`/`enableHsts`, plus `authorizationMethod` and `environment` for LE (`provider` is `letsencrypt` or `custom`; custom takes `privateKey` + `certificate`). **Poll `validUntil` for ≥15 minutes before assuming failure.** The SSL object only flips `validUntil` from `null`; the deploy itself shows up in the server activity feed, `GET /servers/{s}/logs` ("Successfully deployed SSL/TLS"), which is the better place to watch. The webapp-level cert is a SAN over ALL attached domains, so every attached hostname must resolve to the box for HTTP-01 — or use `dns-01`.
**First seen:** TAB, 2026-06-27 — guessed `production` (422), then a 5-minute poll timed out and triggered a **premature DNS rollback and an ~8-minute https blip**. The cert had actually issued fine ~9 minutes in. The rollback was the outage, not the cert.
**Timing variance — do not shorten the poll.** A VMG issuance on 2026-07-14 saw `validUntil` populate in ~20s with DNS already resolving to the box. So the job is *sometimes* fast, which is a trap: one fast run teaches you to poll for 30s, and the next cutover takes 9 minutes and you roll back a cert that was going to land. **≥15 minutes regardless.** (Clemente, 2026-09-08: ~4 minutes, issued through a Cloudflare proxy.) (A `method` field is sometimes passed alongside `provider` — it is not required; `provider` alone is what the API validates on.)
**Custom certs are async too, and a domain holds ONE cert (MMHN, 2026-10-01).** A custom cert `POST`ed to `…/domains/{d}/ssl` returned an id and the panel showed the green shield, but `ss -ltn | grep :443` showed no listener and the server log had no SSL entry; it reached nginx ~15 minutes later. A second `POST` (e.g. switching to LE) answers `"You already have SSL installed"`, so replacing a cert means delete → re-issue, with no HTTPS in between. Verify on the box, not the panel: `ss -ltn | grep :443` and `openssl s_client -connect <ip>:443 -servername <host>`. Behind a proxied Cloudflare record, prefer a **Cloudflare Origin certificate** pasted as custom SSL over a delete-and-reissue LE swap: a straight replacement, and http-01 through Cloudflare can fail on an HTTPS redirect while the origin is down. A temporary self-signed cert is enough for `curl --resolve … -k` tests before DNS moves and is accepted by Cloudflare on *Full* (not *Full (strict)*). **Counterpoint (MMHN, 2026-10-07):** a pre-issued custom cert installed by delete → POST (next entry) was served **immediately**. Poll, but don't assume either timing.

### RunCloud — adding a domain under advanced SSL auto-creates a Let's Encrypt record; install a pre-issued cert by delete → POST custom
**Symptom / When:** You add the production domain to a webapp *before* DNS moves, planning to attach a pre-issued (DNS-01) cert. `POST …/domains/{d}/ssl` answers `"You already have SSL installed"` though you installed nothing, and `GET` shows a `letsencrypt` / `http-01` record with a placeholder `validUntil` years out.
**Why:** With `GET …/ssl/advanced` → `{"advancedSSL":true,"autoSSL":true}`, RunCloud attaches a Let's Encrypt http-01 record the instant a domain is added. It can't validate while DNS still points at the old host, and a domain holds one cert. `PATCH` on the record only accepts `enableHttp`/`enableHsts`; it can't change the method.
**Fix:** `DELETE …/domains/{d}/ssl/{sslId}`, then `POST …/domains/{d}/ssl` with `{provider:"custom", enableHttp:false, enableHsts:false, privateKey, certificate}` (certificate = the **fullchain**). Build the body with `jq -n --rawfile` so the key never hits the terminal. Verify on the box: `curl --resolve host:443:<ip> https://host/` and check `ssl_verify_result=0`. Pre-issuing needs no root: `acme.sh` cloned and installed `--nocron` as the site user, `--issue --dns` manual mode with `--server letsencrypt`, the DNS owner adds the two `_acme-challenge` TXT records, then `--renew … --yes-I-know-dns-manual-mode-enough-go-ahead-please`. ⚠️ Manual-DNS certs **don't auto-renew**: schedule the move to RunCloud LE (http-01, once DNS points here) well inside the 90 days.
**First seen:** MMHN, 2026-10-07 — T-1 for a cutover with no Cloudflare in front, so the origin cert had to be valid before the A records moved.

### RunCloud API — a webapp must always have ≥1 domain, so the last DELETE 403s
**Symptom / When:** `DELETE /servers/{s}/webapps/{w}/domains/{d}` returns `403 "Web Application must have at least one domain name."` — removing the domain you're trying to replace is exactly what you can't do.
**Fix:** POST a placeholder first (`placeholder-foo.invalid`, or `app-name.<ip>.nip.io`), then DELETE the real one, then clean up the placeholder.
**First seen:** 2026-07-14, on a migration.

### RunCloud API — the domain endpoint has NO PATCH/PUT; changing `www`/`redirection` needs a placeholder dance
**Symptom / When:** You need to fix `www` or `redirection` on a primary domain and find no update endpoint. The endpoint supports only GET/HEAD/DELETE — there is no in-place edit.
**Fix:** Three calls: add placeholder → delete the misconfigured primary → re-POST the real domain with `{"name":"…","www":true,"redirection":"non-www"}` → delete the placeholder. The recreated domain reports `type: "alias"` rather than `"primary"`; nginx serves it correctly and RunCloud doesn't appear to treat `type` semantically.
**A redirect-only domain** (e.g. `www` → apex) is its own POST, not a flag on the primary: `POST …/domains {"name":"www.example.com","type":"redirect","www":false,"redirection":"none","wildcard":false,"dnsIntegration":"none"}` (Clemente, 2026-09-08, field list learned from 422s).
**There is also no API route to make a domain primary (MMHN, 10/08/2026).** `OPTIONS` on `…/domains/{d}` answers `GET,HEAD,DELETE`; guessed `…/primary`, `…/set-primary`, `…/type` all answer `GET,HEAD` (a catch-all) and `GET` returns `{"message":"Not found"}`. Use the panel (Webapp → Domain Name). It isn't a launch blocker, which fits the "type isn't semantic" reading: nginx serves every domain on the webapp, a custom cert on the alias **survives** the swap (same cert served after the change), and the old primary 301s to `siteurl` through WordPress's canonical redirect. The panel's WordPress → General address fields are just `siteurl`/`home`; they say nothing about which domain is primary.
**First seen:** 2026-07-14. MMHN, 10/08/2026 (primary domain).

### RunCloud API — PHP runtime settings after webapp CREATE: the editor is `settings/fpmnginx`, not the routes you'd guess
**Symptom / When:** You want to change `memory_limit` / `post_max_size` / `upload_max_filesize` / `processManager` / `openBasedir` / `disableFunctions` / timezone via the API after the webapp exists, and the obvious routes refuse.
**Why:** `/webapps/{w}/settings`, `/settings/fpm`, `/settings/runtime`, `/settings/security` are all **GET-only** (verified via OPTIONS). `PATCH /settings/php` exists but changes only the PHP **version**: passing runtime values there returns the misleading "The selected PHP version is already active" (or 422 "The PHP version field is required"). The writable editor is the compound route **`PATCH /servers/{s}/webapps/{w}/settings/fpmnginx`** (see the OPTIONS-probe entry below).
**Fix:**
- **`openBasedir`: writable after creation via `fpmnginx` — verified.** MMHN sent the `GET /settings` body back whole with only `openBasedir` changed (and `databases`/`phpVersion` stripped), and confirmed the new value through an HTTP probe, not WP-CLI (see the `open_basedir` entry below).
- **`processManager*` / `memoryLimit` via `fpmnginx`: UNTESTED.** No readback has proved them either way. Until one does, set them in the create payload (verified — see the CREATE entry below) or in the panel (webapp → Settings). To settle it: `OPTIONS` the route, PATCH the current `processManagerMaxChildren` unchanged, then read `/settings` back.
⚠️ **Reads must be server-scoped**: `GET /servers/{s}/webapps/{w}/settings`. The bare `/webapps/{w}/settings` form returns `{"message":"Not found"}` — which reads like the endpoint doesn't exist at all. (Same body is the FPM-tuning diagnostic: `processManagerMaxChildren` et al.)
**First seen:** 2026-07-14; path scoping 2026-08-11. **Corrected MMHN, 2026-10-08** — this entry said runtime settings could ONLY be set at create, listing `openBasedir`; MMHN had changed `openBasedir` after creation through `fpmnginx` on 2026-07-21 and verified it over HTTP, and the OPTIONS-probe entry already documented `fpmnginx` as writable. The 2026-07-14 observation (the guessed routes are GET-only) stands; the conclusion drawn from it did not.

### RunCloud API — `user` on create takes a numeric `system_user_id`; deleting a webapp CASCADES to its database
**Symptom / When:** Two unrelated create/delete traps. (1) `"user": "runcloud"` on webapp create → `422 "Invalid system user id."` (2) `DELETE /servers/{s}/webapps/{w}` silently takes the associated MariaDB database with it — the DB 404s immediately after.
**Fix:** (1) Pull the numeric ID by listing existing webapps on the destination server — they share a `server_user_id`. (2) Know the cascade before deleting; no separate DB DELETE is needed, and there's no confirmation that it's about to happen. DB *users* may persist — check `/databaseusers` if cleanup matters.
**First seen:** 2026-07-14, verified across two migrations.

### RunCloud API — webapp CREATE is a typed endpoint (`/webapps/custom`), not the collection route
**Symptom / When:** `POST /servers/{s}/webapps` with a fully valid payload → "The POST method is not supported for this route. Supported methods: GET, HEAD."
**Why:** Creation is typed per app kind: `POST /servers/{s}/webapps/custom` and `…/webapps/wordpress` both exist (OPTIONS answers `GET,HEAD,POST,DELETE`). The collection route is list-only.
**Fix:** ⛔ **For a WordPress site, do NOT use `/webapps/custom`** (correction, MMHN 2026-10-02): it fixes the webapp's `type` as `custom`, and RunCloud gates its whole WordPress toolkit on type — `GET …/webapps/{w}/runcache` → 403 *"Web Application need to be set to WordPress to use this function"*, so no RunCache and no page cache. The webapp resource is `GET,HEAD,DELETE` only, so the type can't be changed by API afterwards; RunCloud support converted one in place on request (path, domain, FPM and files untouched). Use `/webapps/wordpress`; whether it accepts the FPM fields below is **unverified** — send them, read back `/settings`, and if they didn't apply set FPM in the panel before the site takes traffic. Check `"type"` with a GET the day a webapp is created. For a genuinely non-WordPress app, `/webapps/custom` is right. The FPM process-manager fields (`processManager`, `processManagerMaxChildren`, `processManagerStartServers`, …) belong in this payload — creation is the verified API moment to set them (later changes through `settings/fpmnginx` are untested for these fields; see the runtime-settings entry above). Verified: values apply exactly, including below-stock ones, and `ps`-visible worker counts match. Response carries `pullKey1/2`; the numeric suffix of `pullKey1` is the creation timestamp, handy for fleet-convention DB names.
**Payload facts for `/webapps/custom` (Clemente, 2026-09-08, learned by 422; recorded for non-WordPress apps, NOT a recipe for WordPress — see the ⛔ above).** Required fields are only `name` + `domainName`. It accepts every key `GET …/settings` returns (`processManager*`, `memoryLimit`, `disableFunctions`, `openBasedir`, `timezone`, …) and they read back identical, so **whatever you send is what you get**: `openBasedir: null` in the payload creates a webapp with **no** `open_basedir` jail at all (see the `open_basedir` entry). `publicPath: "/"` is rejected; omit `publicPath` for a root install.
**First seen:** 2026-08-11.

### RunCloud API — DB user grant is `POST /databases/{id}/grant` with `{"id": <dbUserId>}`
**Symptom / When:** DB and DB user create fine via API, but attaching the user fails: `/attachuser`, `/users`, `/attach` all exist and answer GET — and reject POST.
**Why:** GET-only routes here are decoys, not near-misses. The real route is `POST /servers/{s}/databases/{dbId}/grant`, and its body field is just `id` (the database-user id) — the descriptive guess `{"databaseUserId": …}` returns "The id field is required."
**Fix:** `POST /databases {"name"}` → `POST /databaseusers {"username","password","verifyPassword"}` → `POST /databases/{dbId}/grant {"id": <userId>}`. Probe unknown routes with OPTIONS before guessing payloads.
**First seen:** 2026-08-11.

### RunCloud — a new webapp ships an `index.html` that SHADOWS your `index.php`
**Symptom / When:** WordPress installed cleanly (wp-cli happy, `wp-login.php` reachable) but the front page serves RunCloud's "Welcome to RunCloud" placeholder.
**Why:** Webapp creation drops a default `index.html` in the web root and the server prefers it over `index.php`. `wp core download` doesn't remove it, and both pages return 200, so status-code checks pass.
**Fix:** Delete `index.html` after installing, then verify the rendered `<title>` over HTTP with a cache-buster — never the status code alone.
**First seen:** 2026-08-11.

### RunCloud hybrid — a staging basic-auth gate in `.htaccess`, and the two exemptions it MUST carry
**Symptom / When:** A basic-auth-gated staging vhost; weeks later the LE cert fails to renew, and/or WP's pseudo-cron never fires — both silently.
**Why:** Two *background* requests traverse the public edge and eat the 401 like any stranger: the ACME http-01 challenge (`/.well-known/acme-challenge/…`) at renewal time (~day 60), and WordPress's pseudo-cron loopback to `/wp-cron.php` — it resolves the site's public URL, so it leaves the box (through the CDN if proxied) and returns as an anonymous request.
**Fix:** htpasswd ships at `/RunCloud/Packages/apache2-rc/bin/htpasswd` (`apache2-rc`, **not** `httpd-rc`; use `-B -i` for bcrypt read from stdin). Gate with exemptions:
```apache
SetEnvIf Request_URI "^/\.well-known/acme-challenge/" auth_exempt
SetEnvIf Request_URI "^/wp-cron\.php$" auth_exempt
AuthType Basic
AuthName "Staging"
AuthUserFile /home/<user>/.htpasswd-<app>
<RequireAny>
  Require env auth_exempt
  Require valid-user
</RequireAny>
```
Verify all four states with cache-busters: bare → 401, creds → 200, an ACME probe path → **404** (the origin answering; a 401 means the exemption failed), `/wp-cron.php` → 200. The same two exemptions apply to ANY edge gate — Cloudflare Access needs them as Bypass policies.
**First seen:** 2026-08-11.

### RunCloud hybrid — suspending a site (billing hold, takedown): `site-suspend`, a 503 page in `.htaccess`
**Symptom / When:** A client's billing has failed (or a site must come down for any reason) and the public site should stop showing, with a way back that's one command and leaves no trace.
**Why:** Every hybrid webapp honors `.htaccess`, so a rewrite at the **top** of the file catches every request Apache sees, ahead of WordPress and security-plugin blocks. A rule after `# END WordPress` never fires for pages, because WP's own `[L]` catches them first. The page cache is the trap: RunCache/RunCloud Hub pages are served by **nginx** without reaching Apache, so a suspension that skips the purge "works" over a cache-buster while bare URLs still serve the cached live site.
**Fix:** `~/claude-config/bin/site-suspend`, which arrives on every box with the step-0 pull:
```bash
site-suspend on  <app>            # 503 + branded page; wp-admin/wp-login stay reachable
site-suspend on  <app> --full     # block wp-admin/wp-login too
site-suspend off <app>            # strip the block, delete the page, purge, verify 200
site-suspend status               # every webapp under ~/webapps
```
A follow-up that has to wait until a site comes back (setup deferred on a billing hold, say) goes in `~/.site-suspend/<app>.md` on the box; `off` prints it, whoever runs it.
It writes `mpd-suspended.html` to the webroot and prepends a marked `# BEGIN/END MPD Suspend` block (`R=503` + `ErrorDocument 503`, plus `Retry-After: 86400` and `no-store` on the 503 only). It backs up `.htaccess` to `~/backups/<app>/`, purges RunCache or RunCloud Hub, and verifies with a cache-buster. A 503 tells Google the outage is temporary, so short holds don't cost rankings; weeks-long ones still will. Public copy is deliberately neutral ("temporarily unavailable"). The client's billing problem isn't shown to their visitors; a "Site owner?" line points to the client portal. Contact name/URL are set at the top of the script.
Limits: static files nginx serves itself (images, CSS, JS, `.html`) still resolve by direct URL, the same blind spot as the static-files entry above. A webapp owned by another system user (e.g. `parkshere`) needs the script run as that user. On a **Cloudflare-proxied** site, purge the zone too if a cache rule caches HTML. Non-WP webapps need `--url` for the verify step; a `public/` subdir is detected.
**First seen:** etbauer (parkshere2022), 2026-11-01 — billing hold. Verified: `/`, `/feed/`, `/wp-json/` → 503; `off` restored `.htaccess` byte-identical to the backup.

### `RedirectMatch` with a literal space takes the whole site down
**Symptom / When:** Appending generated `RedirectMatch` lines to the root `.htaccess` makes every Apache request
500 at once. The error log says "RedirectMatch takes two or three arguments".
**Why:** Apache splits directive arguments on whitespace. A space inside the regex (here a character class
`[ -]` meant to match a space in an old URL) turns one regex into two arguments, and one bad line invalidates the file.
nginx's page cache keeps serving cached pages, which hides how total it is.
**Fix:** No literal spaces in a pattern: use `\s`. Check every generated line has exactly 4 fields
(`awk 'NF!=4'`). **Prove the block in a throwaway webroot directory first**: its `.htaccess` errors 500 only that folder,
so request `/probe/x.php` (404 = parses), and include a known-bad control line once to confirm the probe can fail.
Deploy with an automatic rollback: append, request the homepage, restore on anything but 200.
**First seen:** NLTA, 2026-11-17: 8 seconds of 500s (S21 redirects).

### Restoring a served file with `cp -p` from a `chmod 600` backup gives 403
**Symptom / When:** You restore `.htaccess` (or any file Apache reads) from a backup and the site turns 403.
**Why:** Backup folders here get `chmod 600`. `cp -p` carries that mode onto the live file, which Apache can't read.
**Fix:** Restore with plain `cp`, or `cp -p` then `chmod 644` in the same command. Better: keep a known-good copy in
the scratchpad at normal mode for the deploy window.
**First seen:** NLTA, 2026-11-17: 7 seconds of 403s, right after the RedirectMatch outage above.

### RunCloud hybrid — PHP `error_log()` lands in the apache2 dir; there is NO app-local logs dir
**Symptom / When:** You go looking for `webapps/<app>/logs/` and it doesn't exist. Docs (including older project notes) that reference one are simply wrong, so you conclude logging is broken.
**Why:** On **hybrid** apps (nginx → Apache → FPM), PHP `error_log()` output is captured by `proxy_fcgi` and lands in Apache's log — the same hybrid architecture behind the static-file entry above.
**Fix:**
- PHP errors → `/home/runcloud/logs/apache2/app-<name>_error.log` (as `AH01071: Got error 'PHP message: …'` lines)
- nginx front end → `/home/runcloud/logs/nginx/app-<name>_{access,error}.log`
- **After a site moves to a new webapp, re-derive both paths and the PHP binary** (`wp --info | grep -E 'PHP binary|PHP version'`, `ls` the log dirs) and correct the project docs in the same pass. The serving stack belongs to the webapp, not the server, so a move (e.g. off an OpenLiteSpeed-served webapp) changes the binary and the log layout while `wp` keeps working and nothing errors. Fallback wrappers pinned to the old binary (`~/bin/wp84` and the like) live outside the webroot, so they **don't travel in a Duplicator package**: `ls ~/bin/` before deciding whether to re-point, retire or rewrite one.
**First seen:** 2026-07-14. · **Clemente, 2026-09-08** — three project docs and a CLAUDE.md section still named the previous webapp's PHP binary and log path after a move, and named a `~/bin` wrapper that never arrived on the new box.

### RunCloud — Apache logs rotate only past 100 MB, never monthly (`size` vs `maxsize`); nginx logs rotate monthly
**Symptom / When:** A webapp's `apache2/<app>_error.log` has run unbroken for a year or more (first line dated at the site's launch) while the nginx logs beside it rotate on the 1st of every month. The Apache access log rotates on odd dates.
**Why:** `/etc/logrotate.d/apache2-rc` (covers `/home/*/logs/apache2/*.log`) says `monthly` + **`size 100M`**. In logrotate `size` **replaces** the time trigger, so the file rotates only when it passes 100 MB. `nginx-rc` uses **`maxsize 100M`** (monthly *or* 100 MB). A quiet site's Apache error log may never reach 100 MB, and its irregular access-log rotation dates are the size trigger firing.
**Fix:** None from the webapp user. The files and the config are `root:root` (no truncate, no edit), and the change (`size` → `maxsize`) is fleet-wide on a file RunCloud's agent may own, so it's a RunCloud support question, not a local edit. In practice it costs nothing on disk; the cost is signal-to-noise. Search it **time-anchored and counted** (`grep -a '^\[Wed Aug 05' … | grep -ac …`, check the exit status) rather than wishing it shorter. `LogLevel` is vhost-only, so `.htaccess` can't quiet it either.
**First seen:** VMG, 2026-10-18 — a 25 MB / 70k-line error log unbroken for 19 months; 78% of it was Apache refusing scanner directory listings (`autoindex` "Cannot serve directory"), which cost no PHP at all.

### RunCloud nginx access logs are BUFFERED — a vhost log that goes silent after a config redeploy is a flush, not a fault
**Symptom / When:** Right after an nginx config change in the panel (a custom config, the Cloudflare real-IP template), a webapp's `logs/nginx/<webapp>_access.log` stops growing for many minutes, while `logs/apache2/<webapp>_access.log` keeps logging every request. It reads as "the redeploy broke logging for this vhost."
**Why:** nginx-rc writes access logs through a buffer with no flush interval, so lines land when the buffer fills or a worker exits. A panel redeploy reloads nginx **server-wide**: every old worker flushes on exit (so every vhost's log shows the same last-write minute), then the new workers buffer from zero. A low-traffic vhost can take a long time to fill the buffer again; busy vhosts resume within minutes, which is the tell.
**Fix:** Nothing to fix. Prove it by comparing mtimes across several webapps' nginx access logs: a shared last-write time equal to the reload time is the flush. For real-time checks on a hybrid webapp read the **Apache** access log, which is unbuffered and is the layer PHP sees, so it is also the right place to confirm real-IP restoration (see the Cloudflare `REMOTE_ADDR` entry). Don't open a panel ticket or "fix" the config.
**First seen:** Clemente, 2026-09-08 — after applying the Cloudflare real-IP template, three webapps' nginx access logs froze at the reload minute while Apache logged 153 requests; a busier webapp's nginx log resumed seven minutes later.

### RunCloud — writing outside the webroot: `webapps/` is root-owned, and `open_basedir` blocks `~` under PHP-FPM (but not under WP-CLI)
**Symptom / When:** Code that writes outside the document root (backups, snapshots, export dumps, log shippers) works perfectly from WP-CLI and never writes a file from a web request. First attempt beside the webroot: `wp_mkdir_p()` returns false, no PHP error. Second attempt in the home dir: fine from the shell, while web requests log `open_basedir restriction in effect` and the writer disables itself. A log containing only `wp-cli` entries and zero web-path entries is the signature.
**Why:** Two layers. (1) The webapp directory is owned by the site user, but its **parent** `/home/runcloud/webapps/` is **root-owned 0755**, so the site user can't create a sibling of the webroot, the most natural "just outside" spot. (2) RunCloud sets a per-webapp `open_basedir` of `/home/runcloud/webapps/<app>:/var/lib/php/session:/tmp`; the home directory isn't on it. WP-CLI runs with `open_basedir` **empty**, so it is blind to this. Also, `$HOME` is often **unset under PHP-FPM**, so env-only path resolution works from the shell and fails on the web path.
**Fix:**
1. Write under the site user's home (`~/<tool>/<app>/`), resolved from the webroot's owner rather than `$HOME`:
```php
$owner = posix_getpwuid( fileowner( ABSPATH ) );
$home  = $owner['dir'] ?? getenv( 'HOME' );
```
**Never fall back into the webroot**: nginx serves statics there directly (see the static-file entry). Refuse a resolved path inside `ABSPATH`; log once and disable rather than writing somewhere exposed.
2. Widen `open_basedir` for that webapp through `PATCH /servers/{s}/webapps/{w}/settings/fpmnginx`, sending the `GET …/settings` body back with only `openBasedir` changed and `databases`/`phpVersion` stripped:
```bash
BASE=https://manage.runcloud.io/api/v3/servers/<sid>/webapps/<aid>
curl -s -H "Authorization: Bearer $T" "$BASE/settings" > s.json   # append :/home/<user>/<tool> to openBasedir
curl -s -X PATCH -H "Authorization: Bearer $T" -H 'Content-Type: application/json' -d @s.json "$BASE/settings/fpmnginx"
```
3. **Verify from the web path, never from WP-CLI.** A one-line probe in the webroot, curled then deleted: `<?php echo ini_get('open_basedir'), ' writable=', is_writable('/home/<user>/<tool>/<app>') ? 'yes' : 'no';`
**Generalizes:** any PHP tool that writes outside the webroot must be smoke-tested through an HTTP request; a WP-CLI check proves nothing about the path it will actually run on.
**Choosing where a per-environment secret lives (Clemente, 2026-09-08).** Read the jail first, from the web context or from `GET …/settings` (`openBasedir`), never from WP-CLI. Probe: `<?php echo ini_get('open_basedir') ?: '(unset)'; var_export( @is_readable( '/home/<user>/.secrets/<file>' ) );`, curled, then deleted.
- **No jail → `~/.secrets/<file>` (dir 700, file 600).** It travels in neither a Duplicator package nor a DB copy, which is the point for credentials that differ per environment.
- **Jailed → widen the jail** through `fpmnginx` as in step 2, so the file can still live outside the webroot. A leading-dot directory inside the webroot is the fallback (nginx-rc refuses `/.`-prefixed paths natively), but it rides along in every Duplicator package, so it defeats per-environment keys.
- Either way the code must **fail closed and say so in wp-admin** when the file is unreadable.
⚠️ **The default jail is the default.** A webapp with `openBasedir: null` got that way because its create payload sent `null` (`/webapps/custom` applies what it's given, see the CREATE entry), not because RunCloud varies the default per webapp (API-verified 2026-11-01). Don't generalize one unjailed webapp to the fleet, or one jailed webapp either.
**First seen:** MMHN, 2026-07-21 — automated global-class snapshots. The sibling-of-webroot target never wrote a file; moving to the home dir fixed WP-CLI and left the web path dead for another day, caught only when a builder save logged the `open_basedir` warning after running unprotected. `openBasedir` widened via `fpmnginx` and verified over HTTP. · **Clemente, 2026-09-08** — mail and Cloudflare credentials placed in `~/.secrets/` on an unjailed webapp; auto-memory had generalized another site's jail to the whole fleet and was corrected the same day.

### RunCloud — every webapp on a PHP version shares ONE OPcache, and the 192 MB default filled on a single Woo site
**Symptom / When:** Uncached TTFB of several seconds on every route, even `/wp-json/`, while static files return in ~0.15 s. No blocking outbound HTTP, small autoload, and the time is spread evenly across every bootstrap stage (`muplugins_loaded` → `plugins_loaded` → `init`), so no plugin is to blame.
**Why:** RunCloud runs one php-fpm master per PHP version, and OPcache memory belongs to the master, so every webapp on that version shares it. RunCloud's default is **`opcache.memory_consumption=192` / `max_accelerated_files=7963`**. A box with **one** Woo + Bricks + ACF + SEO-plugin webapp filled it (0 MB free at ~4,100 scripts, ~47 KB per script); a 2 GB box with five WordPress webapps (~47k PHP files) had it full too. With `free_memory` = 0, scripts are evicted and recompiled on most requests. CPU steal on a small shared droplet makes it worse (`vmstat 1 5` → `st`).
**Fix:**
- **Check through a web request** (the CLI has its own OPcache): a throwaway PHP file echoing `opcache_get_status(false)` (`memory_usage`, `num_cached_scripts`, `oom_restarts`) and `ini_get('opcache.max_accelerated_files')`; delete it immediately.
- **Size it as root, not in the panel.** The setting is in neither the RunCloud panel nor the API (`/servers/{id}/php*` paths 404). It lives in root-owned `/etc/php<ver>rc/conf.d/opcache.ini`. Add a second file that loads after it and survives RunCloud's regeneration, e.g. `/etc/php<ver>rc/conf.d/zz-<site>-opcache.ini` with `opcache.memory_consumption=384` and `opcache.max_accelerated_files=32531`, then `systemctl restart php<ver>rc-fpm`. Verify with the web probe.
- Size from the per-script average × script count, not from source size on disk. Do it at provisioning, on the same checklist as `maxChildren` and the CLI PHP version (next entry).
**First seen:** MMHN, 2026-10-01 — a 2 GB, five-webapp staging box had a full 185 MB cache, 5–16% steal and 6–7 s uncached pages. 2026-10-02: the new one-webapp production box had the 192 MB default full; a `zz-*.ini` at 384/32531 left 209 MB free after warming 18 routes.

### RunCloud — WP-CLI runs the box's CLI PHP, which defaults to the LOWEST installed version; a plugin's Composer platform check then takes out every `wp` command
**Symptom / When:** Every `wp` command for a webapp dies with a Composer `platform_check.php` fatal ("dependencies require PHP >= 8.1.0, you are running 8.0.x") and "There has been a critical error", while the site itself is healthy and returns 200. Commands that have nothing to do with the offending plugin die too.
**Why:** A plugin whose vendor bundle ships `platform_check.php` fatals at **load**, so it takes down WP-CLI's whole bootstrap. That only happens when the PHP running WP-CLI is older than the PHP the site's FPM pool runs. On RunCloud that split is the default on a new server: the CLI `php` (what `/usr/local/bin/wp` runs on) starts on the **lowest installed** PHP version, whatever version the webapps use, until someone sets it.
**Fix:**
1. **Diagnose with `wp --info`, not `php -v`:** `wp --info | grep -E 'PHP binary|PHP version'` names the binary WP-CLI actually runs. `php -v` answers for whatever `php` is on the PATH, which need not be the same thing.
2. Set the server's CLI PHP to match the webapps: `PATCH /servers/{id}/php/cli` with `{"phpVersion":"php84rc"}` (the `php<ver>rc` form), then confirm with `wp eval 'echo PHP_VERSION;'`. Put it on the new-server checklist beside `maxChildren` and OPcache.
3. One-off workaround while the versions differ: run WP-CLI under the webapp's own binary, `/RunCloud/Packages/php<ver>rc/bin/php /usr/local/bin/wp <command>`. Check the server's cron jobs too: a `wp`-based job fails the same way, silently.
**First seen:** Clemente, 2026-07-29 — the fatal named 8.0.x on the first `wp` call of a session and never recurred (`wp --info` steady on 8.4 afterward), so the cause of that one incident was **never confirmed**. An older PHP was installed on the box, which fits the CLI-default explanation; treat it as the likely cause, not a proven one. An early draft claimed `wp` on that box ran 8.0 permanently; that was wrong. The CLI-default behavior itself: MMHN, 2026-10-01 (WP-CLI on 8.1 on a new server until the `php/cli` PATCH).

### Cross-server — test `runcloud@<other-box>` key auth first; if refused, grant a dedicated dated key through the API and revoke it at handoff
**Symptom / When:** You're about to set up a GitHub mirror, SFTP-via-local, or a RunCloud Git Pull integration purely to move files between two servers in the same account — or a direct `rsync`/`ssh` to the other box fails with `Permission denied (publickey)`.
**Why:** Inter-box trust exists **only where someone installed it**. It is not an account-wide RunCloud default: one pair of boxes had working `runcloud`→`runcloud` key auth (2026-07-14), but another destination's `authorized_keys` held a single entry — the developer's laptop. ⚠️ This entry previously said `runcloud` "already has SSH key auth configured between RunCloud-managed servers in the account"; that generalised one observed pair into a default and was wrong. Separately, the **v3 API does manage SSH keys** (it is not panel-only): `POST /servers/{id}/ssh/credentials` with `{"label","username":"runcloud","publicKey"}` returns an `id`; `DELETE /servers/{id}/ssh/credentials/{credId}` revokes it.
**Fix:**
```bash
ssh -o BatchMode=yes runcloud@<dest-ip> true && echo trusted   # test first — BatchMode fails fast instead of prompting
```
If trusted: `rsync -az source/ runcloud@<dest>:dest/`. If refused: generate a **dedicated** key (`~/.ssh/<project>_migrate`, an `~/.ssh/config` alias with `IdentitiesOnly yes`), register it via `POST …/ssh/credentials` with a **dated** label, use it, and `DELETE` it at handoff — then confirm a refused login. The key logs in as `runcloud`, which owns **every** webapp on the destination box, so it **cannot be scoped technically**: write the scope ("this webapp only, not even read-only elsewhere") into the project `CLAUDE.md` as a hard rule, and delete any staging dir of dumps on the destination *before* revoking. Destination addresses come from the `/servers` API listing; the current box's own is `curl -s ifconfig.me`.
**First seen:** 2026-07-14, on a cross-server migration (a pair that happened to be trusted). **Corrected WCDP, 2026-09-30** — staging → production push refused with `Permission denied (publickey)`; a dedicated key was registered via the API, used for the migration and revoked the same day (API 200, then a refused login confirmed it).

### A `GET` 404 on a RunCloud v3 route does not mean the route is absent — OPTIONS-probe before concluding
**Symptom / When:** `GET /webapps/{id}/settings/<thing>` returns 404, and the obvious reading is that the API doesn't expose the feature. Reporting that sends the work to the panel unnecessarily.
**Why:** Several v3 routes are **write-only** — `PATCH`/`POST`/`DELETE` with no `GET` handler wired up. The route exists and accepts mutations while `GET` 404s. Route names are also not always guessable: the FPM tuner lives at a **compound** name (`settings/fpmnginx`), not the `settings/fpm` you would try first.
**Fix:** Probe before declaring anything missing. Anything whose `Allow:` header carries more than `GET,HEAD` is a real route:
```bash
curl -s -X OPTIONS -i "$URL" | grep -i '^allow:'
```
Write-only routes confirmed this way: `PATCH /webapps/{id}/settings/php` (PHP version), `PATCH /webapps/{id}/settings/fpmnginx` (FPM process manager, PHP-INI, per-app security headers — partial PATCH is fine and idempotent on no-change), `PATCH /servers/{id}/services` (`start|stop|restart|reload` only), `GET/POST /servers/{id}/ssh/credentials` (OPTIONS `GET,HEAD,POST`; body `{"label","username","publicKey"}`) and `DELETE /servers/{id}/ssh/credentials/{credId}` — SSH keys are **not** panel-only (see the cross-server entry above).
**The inverse also holds:** `GET /webapps/{id}/settings` answers `OPTIONS` with `GET,HEAD` — genuinely read-only, despite returning a body that lists writable-looking fields.
**Once a route is real, an EMPTY `POST` discovers its payload.** It answers 422 with the required-field list and creates nothing, which is safer than guessing a full body. Each corrected 422 then names the next missing or invalid field. (Clemente, 2026-09-08 — webapp, domain, database and SSL create bodies all found this way; the results are in the CREATE, domain, DB-grant and Let's Encrypt entries above.)
**Which `fpmnginx` fields are proven:** `openBasedir` (MMHN, 2026-07-21, sent as the full `/settings` body with `databases`/`phpVersion` stripped, verified over HTTP). The JBM PATCH above didn't record which fields it changed, so `processManager*` / `memoryLimit` through this route stay untested until a readback proves them (see the runtime-settings entry).
**First seen:** JBM, 2026-05-01 — `settings/fpmnginx` was dismissed as missing after a `GET` 404 and the work was pivoted to a manual panel checklist. Mike pushed back ("I've seen RunCloud's own example code use this endpoint"); the OPTIONS probe returned `allow: GET,HEAD,PATCH` and the PATCH worked first try.

## Split-user boxes (non-RunCloud)

*Applies only where the SSH/CLI user and the PHP-FPM user are different accounts. On RunCloud both are `runcloud`, so nothing here can happen there.*

### SSH/CLI user ≠ PHP-FPM user — whoever creates a file locks the other out (Bricks save 500, rsync denied, ShortPixel stuck, silent `debug.log`)
**Symptom / When:** A shared/reseller Apache box (non-RunCloud) where PHP-FPM runs as `apache` and the SSH user is a separate account in the site's group, while the FPM user is *not* in that group. The fault shows up as unrelated-looking incidents:
- **Bricks builder saves return HTTP 500** on every page that already has a `post-<id>.min.css`. The front end and the builder load fine; only saving fails. Tells: the post's `post_modified` **does** update (the save half-lands), and `uploads/bricks/css/` has a directory mtime frozen at the last CLI regen. It surfaces days after the cause, so whatever happened most recently looks guilty (here, an overnight WordPress auto-update).
- **`debug.log` stays empty while the site 500s.** `WP_DEBUG_LOG` is on and the file exists, but every entry in it came from WP-CLI.
- **ShortPixel items stick in error** (`FILE_STATUS_PREVENT`, -10) and bulk runs enqueue nothing.
- **`rsync` gets `Permission denied`** on a plugin/theme file, or exits **23** with `failed to set times … Operation not permitted` while the file actually transferred.
**Why:** The owner of a file is whoever created it. A file the SSH user creates (`<ssh-user>:<site-group>`, `664`) falls through to *other* = `r--` for the FPM user. A file FPM creates (`apache:apache`, or in a directory missing the site group / SGID bit) locks out the SSH user, and only root or the owner can `chown`/`chmod` it. Which direction bites depends only on who created the file:
- **CLI → FPM (Bricks):** a server-side `wp eval-file` running `\Bricks\Assets_Files::regenerate_css_files()` deletes and recreates every CSS file as the SSH user. The directory is FPM-owned, so FPM can still **create** files, which hides the fault until a page whose file already exists is saved. With `cssLoading = 'file'`, the save rewrites it through `bricks/includes/assets/files.php` (~line 649) with no error handling: `fopen($path,'w')` returns `false` on EACCES, and on PHP 8 `fwrite(false, …)` is an uncaught `TypeError`, so 500. (PHP 7 only warned.)
- **CLI → FPM (logging):** a `debug.log` first created by WP-CLI is SSH-user-owned, so FPM's writes fail silently. If PHP's `error_log` is unset and Apache's error log is root-only, **nothing records PHP errors for web requests.** An empty log means no instrument, not no errors (`00` → evidence discipline).
- **FPM → SSH (ShortPixel, rsync):** a directory created by FPM (an installer, a plugin) without the SGID bit takes group `apache`, so the SSH user can't write into it; on one box `uploads/` was also left `755` by WordPress, so `is_writable()` failed for every CLI ShortPixel run. Plugin files saved by FPM block an rsync push, and **rsync without `--inplace` needs the containing directory writable** too, because it stages a temp file there before renaming.
- **`rsync --inplace` exit 23:** group-write lets the SSH user write the contents, but `utime()` needs ownership, so only the final timestamp set fails. `--inplace` is the *right* trade: it writes through the existing inode and keeps owner, group and mode. A default rsync creates a new inode owned by the SSH user, which plants exactly the files that break FPM.
**Fix:**
- **Repair (root):** an idempotent script with a read-only `--check` mode that runs `chown -R <fpm-user>:<site-group> wp-content/uploads` and sets directories `2775` (SGID, so files created later inherit the site group) and files `664`. Do the whole uploads tree, not just `bricks/css`; ShortPixel's files have the same fault. For plugin/theme dirs: `chown <fpm-user>:<site-group>` plus `chmod 775` on the directory and `664` on the files **in the same pass**, since fixing only one half reproduces the failure from the other. List paths explicitly: brace expansion over `ssh -t '…'` is unreliable when the remote shell isn't bash, and one dropped argument silently breaks an `&&` chain. Clear stuck ShortPixel items with the plugin's own `resetPrevent()`, not a DB edit.
- ⚠️ **The chown is a repair, not a prevention.** SGID fixes the FPM → SSH direction only; a file the CLI creates still has a group FPM isn't in. The CLI → FPM direction comes back on the next CLI write.
- **Prevention:** never regenerate Bricks CSS from server WP-CLI. Use **Bricks → Settings → Performance → Regenerate CSS files** in wp-admin (runs as the web user), or let a builder save do it. More generally, no WP-CLI writes into `wp-content/uploads` from the SSH user. Always push with `rsync --inplace`, treat exit 23 **with that exact message** as success, and verify by checksum (`shasum -a 256` locally vs `sha256sum` on the box). Don't "fix" 23 by dropping `--inplace` (re-owns the file) or adding `-O`/`--no-times` (hides a real failure class). *(Adding the FPM user to the site group would close the CLI → FPM direction structurally; not tried.)*
- **Verify on the write, not on the absence of an error.** After a Bricks repair: the CSS file's mtime is current, its owner is the FPM user, and the CSS URL curls `200` with a non-zero body. The directory mtime will still look stale (`fopen(…,'w')` truncates in place), so don't read that as failure.
- **Logging:** don't report "log clean" from such a box. Get the real log from someone with root, or `chmod 666` the debug log, reproduce, read and revert, or use a control case (same operation on a working page or a sibling site).
**First seen:** THM, 2026-08-29 — ShortPixel bulk run enqueued 0 items (`uploads/` at `755`), then 21 items stuck in error because the backups folder was created by the installer as `apache` with no SGID. THM, 2026-08-30 — rsync push of plugin files denied; the first fix chowned only the files, not the directory, and a brace-expanded chain silently dropped its chmod steps. THT, 2026-09-15 — every `--inplace` push exited 23 with correct checksums. THM, 2026-09-16 — a live 500 left no trace: the WP-CLI-created `debug.log` was unwritable by FPM and Apache's log was root-only. THT, 2026-09-18 — builder 500s on two pages; 19 of 20 CSS files were SSH-user-owned from a CLI regen two days earlier, and the only FPM-owned file predated it, proving no builder save had ever completed on that copy. A sibling site on the same box carried the same fault on 18 of 22 files and was repaired in the same command. **Recurred on the sibling the same day:** a fresh CLI regen undid the morning's repair (file count 22 → 19, the delete-and-recreate signature); 269 uploads paths re-repaired. The diagnosis was built from ownership, mtimes and a reproduction of `fwrite(false, …)` on the box's PHP, because the FPM log was root-only.

## Cron

### The RunCloud panel OWNS its own cron jobs — fix those through the API, not `crontab -e`
**Symptom / When:** A hand-edited cron entry reverts, or a cron fix "doesn't stick."
**Why:** RunCloud stores its cron jobs in its own DB and writes them out from there. ~~It rewrites the user crontab from it.~~ **Corrected 2026-12-02:** current agents write managed jobs to `/etc/cron.d/runcloud-<user>`, not to the user crontab (observed: deleting the last managed job removed that file within seconds). Treat that file as RunCloud's: change its jobs through the API. The user crontab is a separate mechanism, and the agent now *deletes* its job lines under one condition (next entry).
**Fix:** Change a RunCloud-managed job through the API or the panel. A PATCH syncs within seconds. A box that deliberately runs a hand-rolled user crontab instead must follow the next entry, or it loses that crontab.
**First seen:** 2026-07-14.

### The RunCloud agent deletes a hand-rolled user crontab whenever that user also has a RunCloud-managed job
**Symptom / When:** WP-Cron silently stops on **every site on the box at once**. `crontab -l` still shows its comments, but no job lines and no `PATH=` line. Pages stay 200, and per-site cron stderr logs stay quiet (empty on success *and* when nothing runs). It went unnoticed for 16 days, including on a live WooCommerce shop, and turned up only during an unrelated post-update check.
**Why:** RunCloud agent 2.21.x (rolled out 2026-11-17) added `cronjob.CleanLegacyCrontabs`. It assumes any line in a user's own crontab is a leftover from RunCloud's old crontab-based job storage. If `/etc/cron.d/runcloud-<user>` holds **any** managed job (a weekly logrotate created in the panel was enough), it backs up and removes every non-comment line of that user's crontab and keeps the comments. It runs **at agent startup and on cron-job sync events**: a `DELETE /servers/{id}/cronjobs/{job}` call triggered it on the spot. The agent restarts every few days (~06:xx UTC on the boxes seen), so a plain restore doesn't last.
**Diagnose:**
- `journalctl` (root) for `[CRON-CLEANUP] removed N legacy cron entries for user X (backup: …)`, or the same text in the RunCloud activity log, `GET /servers/{id}/logs` (no root needed; the workspace token can sweep every server in one loop). `legacy crontab left untouched at startup (no live /etc/cron.d state)` is the healthy line.
- The agent's backup of what it removed is under `/RunCloud/Packages/RunCloudAgent/cron-backups/<user>-<YYYYMMDD-HHMMSS>.crontab` (root-only). Diff it against your own crontab backup before restoring.
- **A removal log line isn't proof of an outage.** If the box was already running its jobs from `/etc/cron.d/runcloud-<user>`, the removed lines are usually stale duplicates from before a move to managed cron, and the agent did what it was built for. Compare the removed lines against the cron.d file, then check that every `DISABLE_WP_CRON` site has a managed job and nothing is overdue. Restoring duplicates means double runs, then another wipe at the next sync. jbm002, 2026-12-02: 19 lines removed, 19 managed lines live, nothing overdue, so no outage.
- Date the outage from syslog `(<user>) CMD` lines, not from `wp cron event list`. On the box seen, the most-overdue event showed only 3 days for a 16-day outage. Why it understated isn't established, so don't trust it to date an outage.
**Fix:** One mechanism per **user**, not per site. On a box that runs a hand-rolled crontab:
1. Move every RunCloud-managed job for that user into the crontab, with a comment saying why. Refresh the crontab backup in the same edit.
2. Delete the managed jobs by API. RunCloud removes `/etc/cron.d/runcloud-<user>` once it's empty. **The delete re-triggers the wipe**, so restore from the backup right after the call.
3. Prove it: restart the agent (`systemctl restart runcloud-agent`, root) and look for the `left untouched` line plus an unchanged `crontab -l`, then a fresh `CMD` line in syslog.
4. Never create a panel or API cron job for that user again (including the panel's WP-Cron toggle; see the `rc-wpcron-*` entry below). One job brings the wipe back.
The other direction also works: move every job into RunCloud-managed cron. That's RunCloud's apparent direction and survives future agent changes, at the cost of inline comments.
**Detection gap:** nothing alerts on a crontab that loses its jobs. A watchdog that counts `crontab -l` job lines, or alerts on overdue `wp cron event list` items, must run from somewhere the agent can't remove: a root crontab, a systemd timer, or another box.
**First seen:** JBM fleet, 2026-12-02 — the agent removed 11 lines (all WP-Cron plus a mail monitor) on 2026-11-17, triggered by a single panel-created logrotate job. The same day's rollout removed lines on four other servers (19, 2, 1 and 1 entries). jbm002's 19 turned out to be duplicates of its managed jobs, with no outage. `/var/mail/runcloud` shows both copies running until the wipe (see the mailbox entry below). The others still need checking.

### RunCloud adds `>> /dev/null 2>&1` to *some* managed cron commands. Write a form that's correct either way
**Symptom / When:** You add a stderr log to a RunCloud cron job and can't tell whether it works. Or the job's stdout starts landing in `/var/mail/<user>`.
**Why:** In `/etc/cron.d/runcloud-<user>`, RunCloud adds `>> /dev/null 2>&1` after a command that has **no redirect of its own**. On jbm002 (2026-12-02), the same 15 jobs PATCHed to include `2>>log` were written out with **no** suffix, so the suffix is conditional. The exact trigger (any `>` in the command?) is unconfirmed. Either way can go wrong. With the suffix, a flat `cmd 2>>log` ends as `cmd 2>>log >> /dev/null 2>&1`, and the last `2>&1` sends stderr to `/dev/null` (tested: 0 bytes). Without it, stdout has nowhere to go, and cron mails it every run.
**Fix:** Make the command handle both streams itself, inside a group, so it's right whether or not the suffix is added: `{ /usr/local/bin/wp --path=/home/runcloud/webapps/<app>/ cron event run --due-now >/dev/null 2>>/home/runcloud/cron-logs/<app>.log; }`. For `cd X && wp …` jobs, use `wp --path=X`: a failed `cd` sits outside any redirect and gets mailed. **Verify against the cron.d line, not the API `command`.** The API never shows the suffix.
**First seen:** jbm002, 2026-12-02, during the stderr retrofit. parkshere2022's flat-form jobs (Clemente 200747, XIT 187337, tamper checks 212066/212375/213137) are probably fine for the same reason: their commands already contain a redirect. Confirm against that box's cron.d.

### `/var/mail/<user>` shows what cron has actually been running
**Symptom / When:** You need to know whether a cron line ran on a given day, but syslog and journald are root-only.
**Why:** Cron mails any output a job doesn't redirect to the user's local mailbox (`/var/mail/<user>`, readable by that user). Subjects read `Cron <user@host> <command>`, and the envelope `From ` line carries the timestamp. It's an unplanned run log.
**Use:** `awk '/^From /{d=$4" "$5} /^Subject: Cron/{print d}' /var/mail/<user> | uniq -c` gives runs per day. Set `LC_ALL=C` and check the file's size first.
**First seen:** jbm002, 2026-12-02. It showed the hand-rolled crontab running ~2,304 jobs a day (8 sites × 288) from 2026-04-01 until the agent wipe at 06:40 UTC on 11/17, while `/etc/cron.d` ran the same jobs. **Seven and a half months of double WP-Cron runs on every site**, ended by the wipe. The mailbox had grown to 346 MB.

### RunCloud cron POST/PATCH takes SPLIT schedule fields, not the `time` string GET returns
**Symptom / When:** You send `"time": "*/5 * * * *"` — because that's exactly what GET returned — and it fails.
**Why:** An asymmetry that reads like a bug: GET returns a single `"time"` string, but the write endpoints take the fields separately.
**Fix:** Send `minute`, `hour`, `dayOfMonth`, `month`, `dayOfWeek` as separate fields. `POST /servers/{s}/cronjobs`; `PATCH /servers/{s}/cronjobs/{id}` **also** requires `label`, `username`, and `command`.
**First seen:** 2026-07-14.

### WP pseudo-cron is not good enough for billing — give renewals a real heartbeat
**Symptom / When:** A site with subscription renewals relies on visitor traffic to fire `wp-cron.php`. On a low-traffic site, scheduled payments fire late or not at all — and nothing alerts you.
**Fix:** A RunCloud cron job (`*/5 * * * *`, `php<ver>rc wp-cron.php`) plus `DISABLE_WP_CRON = true` in `wp-config.php`. **Reset the FPM opcache after the wp-config edit** so running workers pick it up. Verify: the due-event backlog drains to 0 and the expected scheduled action row still exists.
**First seen:** VMG, 2026-07-14 — renewal billing on a live subscription had no guaranteed heartbeat.
**Addendum (MMHN, 10/08/2026): a full-page cache makes this every WooCommerce site's problem, not just billing.** With RunCache (or any page cache) serving anonymous views without PHP, almost nothing triggers WP-Cron overnight. That starves Woo's Action Scheduler, scheduled emails and **Duplicator schedules** (its runner also starts from a PHP request). Same fix, on every cached Woo site. Body for `POST /servers/{id}/cronjobs`: `label, username, command, minute, hour, dayOfMonth, month, dayOfWeek` (see the split-fields entry); log stderr to `~/cron-logs/<app>.log` with `{ cmd >/dev/null 2>>log; }` (see the conditional-suffix entry above). **Clean proof:** set `DISABLE_WP_CRON` first, so visits can't confound it, then watch a recurring hook's next timestamp (e.g. `action_scheduler_run_queue`) advance across the job's run.

### The RunCloud panel's WP-Cron toggle creates a second cron job beside a hand-rolled crontab line
**Symptom / When:** A new webapp gets its crontab line per the fleet tier. Cron works, but events run more often than the tier intends.
**Why:** Enabling WP-Cron handling in the panel creates a RunCloud-managed job (`rc-wpcron-<app>-<id>`, every 5 min, output to `/dev/null`) in `/etc/cron.d/runcloud-<user>`, independent of the user crontab. RunCloud jobs discard output, so dead ones (for since-removed webapps) fail silently for months.
**Fix:** One mechanism per site. Where the box uses a hand-rolled crontab, delete the `rc-wpcron-*` job (panel, or `DELETE /servers/{id}/cronjobs/{job}`). On any add or remove of a webapp, read `/etc/cron.d/runcloud-<user>` too.
⛔ **Since 2026-11-17 this matters far more than double runs:** any managed job for the user makes the agent delete the whole hand-rolled crontab (entry above), and the delete call itself triggers that once more. Restore from the crontab backup straight after removing it.
**First seen:** WCDP, 2026-09-30 (the same check found two dead jobs for removed webapps).


## Cloudflare

### A DNS record flipped to proxied needs Universal SSL **active** first — and a zone-scoped token can't read cert status
**Symptom / When:** You flip apex/www to proxied (orange) and visitors get a cert error. Or you want to confirm the edge cert is ready but `GET /zones/{id}/ssl/certificate_packs` returns 9109 "Unauthorized."
**Why:** Cloudflare's Universal SSL edge cert provisions **asynchronously** after a zone goes active (minutes to hours). Proxying before it's active serves no valid edge cert. A token scoped to DNS + ZoneSettings + ZoneRead lacks the SSL/cert read scope, so you cannot check status via API — you need the dashboard.
**Fix:** Confirm Universal SSL is **Active** (dashboard → SSL/TLS → Edge Certificates) before flipping to proxied, or canary on `www` first. **Correct sequence with origin-cert-via-LE:** point apex **grey** → issue LE at the origin → confirm origin https → *only then* flip to orange + SSL Full (strict). Verify the proxied result with `--resolve` to a CF anycast IP (`server: cloudflare` + `cf-ray` present).
**First seen:** TAB, 2026-06-27 — held the orange flip until Universal SSL was dashboard-confirmed; the scoped token couldn't read cert_packs.

### Cloudflare injects a managed `robots.txt` that blocks every AI crawler — default-ON for new zones
**Symptom / When:** Post-migration, `robots.txt` contains a `# BEGIN Cloudflare Managed content` block with `Content-Signal: search=yes,ai-train=no,use=reference` and a flat `Disallow: /` for `ClaudeBot`, `GPTBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Bytespider`, `Amazonbot` and `meta-externalagent` — none of which anyone configured. It is prepended **above** the SEO plugin's own rules.
**Why:** It is a Cloudflare zone-level default on newly created zones, injected at the edge. Nothing in WordPress produces it and nothing in WordPress can remove it. **Ordinary search is unaffected** — `Googlebot` is a separate agent and stays allowed, and `Google-Extended` governs only AI training/grounding — so this is not an SEO regression. It matters when the site deliberately publishes structured data (`FAQPage`, `Service`, `LocalBusiness`) *for* answer engines, which is now the main reason to publish FAQ schema at all since FAQ rich results were restricted to government/health sites in 2023.
**Fix:** Confirm it is edge-side, not origin-side, with a byte diff — this takes one command and rules out the whole WordPress layer:
```bash
curl -s --resolve dom:443:<ORIGIN_IP>     https://dom/robots.txt | wc -c   # e.g. 133
curl -s --resolve dom:443:<CF_ANYCAST_IP> https://dom/robots.txt | wc -c   # e.g. 1969
```
Then disable it in the **Cloudflare dashboard** (it has shipped under both *Security → Settings* and *AI Crawl Control*; the label moves). ⚠️ **A DNS+ZoneSettings-scoped token cannot reach the control** — `/bot_management`, `/managed_headers` and `/rulesets` all return **403**, while `/managed_robots_txt`, `/ai_crawl_control` and `/content_signals` return **400 "could not route"** (they do not exist under those names), and it is absent from all 56 zone settings. Do not burn time probing for an endpoint; it is a dashboard toggle or a broader token. Verify after: the edge byte count should drop to match origin exactly, with no `BEGIN Cloudflare Managed content` marker.
**First seen:** Highland, 2026-08-04 — found during the post-cutover verification sweep. Directly contradicted the documented reason for publishing `FAQPage` on that build. Disabled; edge went 1969 → 133 bytes, byte-identical to origin.

### Cloudflare Email Address Obfuscation silently rewrites every `mailto:` and visible address
**Symptom / When:** A page that should show `office@example.org` as a link renders `[email protected]` instead, and `grep 'href="mailto:'` on the delivered HTML returns **zero matches** even though the element and its data are correct. The markup that arrives is:
```html
<a href="/cdn-cgi/l/email-protection#01626e6c6c68..."><span class="__cf_email__" data-cfemail="fa999597…">[email&#160;protected]</span></a>
```
It reads as a broken dynamic tag or a failed conditional, and the origin is innocent — the rewrite happens at the edge, so nothing on the box or in the CMS explains it.
**Why:** Cloudflare's **Scrape Shield → Email Address Obfuscation** (on by default on many zones) rewrites both `mailto:` hrefs and email addresses appearing in HTML text, then restores them client-side with an injected `/cdn-cgi/scripts/…/email-decode.min.js`. It is per-zone, not per-page.
**Fix / decide:** Confirm it is the cause, then choose deliberately — it is a real trade-off, not a bug to squash reflexively.
```bash
curl -skI "https://<site>/<page>/?cb=$RANDOM" | grep -i '^server'
H=$(curl -sk "https://<site>/<page>/?cb=$RANDOM")
echo "obfuscated: $(echo "$H" | grep -oc '__cf_email__')  real mailto: $(echo "$H" | grep -oc 'href=\"mailto:')"
echo "decoder js: $(echo "$H" | grep -oc 'email-decode')"
```
- **Keep it** where the addresses are the organisation's own and scraping is the bigger worry. Accept that the address is not readable or copyable on the page — give the link its own text (`Email this office`) rather than printing the address, or the visible label is the placeholder.
- **Turn it off** where the addresses are **already-published third-party contacts** and the whole point of listing them is that a visitor can read, copy or click them. Obfuscating a public office address protects nobody and costs the page its usefulness.

⚠️ **It introduces a JS dependency on a page that otherwise needs none.** With a delay-JS optimiser (Perfmatters et al.) the decoder is deferred, so every address on the site reads `[email protected]` until the visitor interacts — and if the script is mishandled by the optimiser, the href resolves to a Cloudflare interstitial instead of the mail client. **Add `email-decode` to the delay-JS exclusions at launch, or turn the feature off.** Same failure family as the delay-JS entries under Performance.

⚠️ **Check the zone before you change the setting — a dev subdomain does not have its own zone.** A dev site on a subdomain of a shared dev parent zone lives in that zone alongside every other dev subdomain, so switching Email Obfuscation off there changes behaviour on other clients' sites. Two ways out: a **Configuration Rule** scoped to the single hostname (Email Obfuscation is one of the settings a Configuration Rule can override), or defer to cutover, when the production domain is its own zone and the setting is genuinely site-specific. Deferring is usually right on a noindexed dev site — and record it as a launch task, not an open question.
⚠️ **As scraper protection it has two blind spots.** (1) It rewrites `mailto:` hrefs and page text only, never attribute values, so an address in `<meta name="description">` or `og:description` is served in the clear on every request. (2) It runs at the edge, so anything fetched straight from the origin IP (spam bots do this, with the right `Host` header) gets the raw HTML. Keep addresses out of meta tags. Close the origin bypass only by locking the origin to Cloudflare's ranges, which is a box-level change that hits every webapp on the server.
**First seen:** WCDP, 2026-08-18 — a block was converted from hardcoded markup to an ACF repeater with per-entry `mailto:` links, and the read-back showed every email missing. The data was correct and the conditions were firing; the addresses were being rewritten at the edge. It had never surfaced before because this was the first `mailto:` on the site to actually render. Blind spots: Nametank, 2026-10-20. Asked to hide `hello@` from scrapers, the zone already had obfuscation on, and every page was clean through Cloudflare except the contact page's two meta descriptions. The origin served six plain copies.

### A Cloudflare API token with a future start date passes `/tokens/verify` and fails every zone call as "Invalid access token"
**Symptom / When:** A freshly created, zone-scoped token: `GET /user/tokens/verify` → `success: true, status: active`, but `GET /zones` and every zone route → `9109 Invalid access token`. It looks like a wrong zone scope or IP filter.
**Why:** The token's TTL **start date** (`not_before`) is in the future (here start = end = the same day two months out). `/verify` reports the token as structurally active and puts the real reason only in `messages`: `10002 This API Token can not be used before <date>`.
**Fix:** Always print the `/verify` `messages` and `not_before`/`expires_on`, not just `success`. Editing the token's TTL in the dashboard keeps the same secret, so nothing needs re-sending. (Ruled out first: the IP filter, via `curl -4` and the box's egress IP.) See also the Secrets entry — this is a second cause of "fails while it verifies as active", besides narrow scope.
**First seen:** WCDP, 2026-09-30.


### Bursts of FPM timeouts / 504s on a TUNED pool are single-IP scanner floods — rate-limit at Cloudflare
**Symptom / When:** The Apache error log shows hundreds of `AH01075: Error dispatching request to : (polling)` / "The timeout specified has expired" lines **clustered in a few minutes** on a handful of days, with nothing between. `maxChildren` is already tuned (not the stock 5), and the box has free RAM.
**Why:** A vulnerability scanner (typically one cloud-provider IP) fires its probe list (`/www.bak`, `/ws_ftp.ini`, `/webpack.config.js`, `/.env`…) for a few minutes. The rate is **modest**, ~5 requests/s (peak ~49 per 10 s), but every miss that nginx doesn't serve falls through to WordPress to render a themed 404 **in PHP**, and a few seconds of render time per probe is enough to fill the whole pool. Everything else 504s until it stops. It's the cost per request, not the rate. Raising `maxChildren` on a small box just moves the ceiling.
**Diagnose:** bucket the timeouts by minute (`awk '{print $2,$3,substr($4,1,5)}' | uniq -c`), then read the nginx access log for the peak minutes: one client IP (the real one is the last quoted field behind Cloudflare) with 240+ requests. **Then check who actually received the 504s** before calling it an outage: on the first site measured, every 504 in two months went to the scanners or to login/xmlrpc brute-forcers. That makes it low severity on a low-traffic site, higher as real concurrency grows.
**Fix:** A Cloudflare rate-limiting rule (per IP) that stops the flood before origin whatever the path. ⚠️ **Size it from the access log, not instinct, and exclude static assets.** A real logged-in visitor on the same site made ~50 requests per 10 s at origin (JS/CSS for My Account and a form plugin), the **same rate as the flood**. So scope the rule's expression to non-asset paths (exclude `/wp-content/`, `/wp-includes/` and static extensions) before setting a threshold of roughly 30 per 10 s. A ">60 per 10 s" rule never fires on a ~49 peak. Check the plan's rate-limit options (period and mitigation timeout are plan-limited). An `.htaccess` extension denylist (`.bak|.sql|.log|.ini|.env…` → 403 before WP) caught only **~28%** of a real probe set; the rest were `.json`, `.js`, `.sh` and extensionless paths, so it's whack-a-mole. Billing is not exposed meanwhile: renewal cron runs under CLI, and Stripe retries webhooks for days.
**First seen:** VMG, 2026-10-18 — 6,007 timeouts over 19 months, all in bursts (571 / 601 / 621 per day on the worst days) on an 8-worker pool on 2 vCPU.

### WordPress XML-RPC is open by default and draws `system.multicall` brute force — block it at the web server unless something needs it
**Symptom / When:** The access log shows tens of thousands of `POST /xmlrpc.php` (often `//xmlrpc.php`, double slash) answered **200**, at 401–403 bytes each (the "Incorrect username or password" fault), from a handful of IPs, many claiming to be `Jetpack by WordPress.com` or `WordPress.com` on a site with no Jetpack. The admin login page shows nothing, because XML-RPC auth never touches `wp-login.php` and creates **no session**, so a cracked password leaves no `session_tokens` trace either.
**Why:** Core enables XML-RPC with authenticated methods (`wp.getUsersBlogs`, and `system.multicall`, which batches hundreds of guesses per request). Nothing in the stack turns it off: removing pingback methods (a comment guard) leaves the auth methods live. `add_filter( 'xmlrpc_enabled', '__return_false' )` does stop **every** authenticated method (despite its name it doesn't disable XML-RPC itself, only auth-requiring methods), but each request still boots WordPress in PHP, so under a flood it still costs FPM workers.
**Fix:** On a hybrid (nginx → Apache) webapp, deny it before PHP runs, after `# END WordPress`:
```apache
<Files "xmlrpc.php">
  Require all denied
</Files>
```
The double-slash form maps to the same file, so one rule covers both. Verify with a POST and a cache-buster, at origin and through Cloudflare (expect 403). **Exempt it if WooCommerce Shipping or Jetpack is installed** (see `03` → "WooCommerce Shipping label printing needs `xmlrpc.php` reachable"), and say so at the rule. Check for compromise from what *does* leave a trace: response sizes that aren't the fault size, unknown `session_tokens` IPs, application passwords, and unexpected admin users.
**First seen:** VMG, 2026-10-18 — ~240k attempts from 2026-09-01 to 10-18 (26.6k on the worst day, still running at discovery) against a two-account live-billing site. Found while sizing a rate-limit rule; blocked the same day.

### Behind Cloudflare, PHP's `REMOTE_ADDR` is the edge, so per-IP rate limits and logs key on Cloudflare
**Symptom / When:** A hand-written PHP handler (contact form, portal login) rate-limits, logs, or passes `remoteip` to a CAPTCHA using `$_SERVER['REMOTE_ADDR']`, on a RunCloud hybrid webapp whose zone is proxied. Logged and stored IPs are all `172.64–71.x`, `104.16–23.x`, `162.158.x` and so on. A per-IP limit counts Cloudflare data centers, not visitors, so real people sharing an edge get 429s and a bot spread over many edges is barely slowed.
**Why:** RunCloud's nginx doesn't trust Cloudflare's ranges, so the client IP it hands Apache, which is what `mod_remoteip` restores into `REMOTE_ADDR`, is the edge's. The visitor's IP arrives only in the `CF-Connecting-IP` header. The nginx access log does record it, as the last quoted field (see the scanner-flood entry above), which makes the PHP side easy to miss. **Trusting `CF-Connecting-IP` outright is the opposite bug:** the origin IP stays reachable directly, so anyone can post to it with a forged header, and spam bots already skip Cloudflare this way.
**Fix:** Use `CF-Connecting-IP` only when `REMOTE_ADDR` falls inside Cloudflare's published ranges (cloudflare.com/ips-v4 and ips-v6, about 22 CIDRs, hardcoded with the date checked). Match with `inet_pton` and a byte-wise prefix compare, which handles IPv4 and IPv6 alike. Otherwise fall back to `REMOTE_ADDR`. Reference implementation: `nt_client_ip()` / `nt_ip_in()` in Nametank's `contact/send.php`. Verify both directions. A post through Cloudflare should log the sender's real IP, and a post to the origin with `--resolve dom:443:<origin>` and a forged `CF-Connecting-IP: 6.6.6.6` should log the poster's own IP. Check `inet_pton` at the range edges too (e.g. `104.23.255.1` in, `104.24.0.1` out of `104.16.0.0/13`).
**Server-side fix: restore the IP in nginx, once per webapp.** RunCloud's nginx-rc ships no `set_real_ip_from` / `real_ip_header` for a webapp, `/etc/nginx-rc/` is root-only, and the API can't write nginx config (see the static-files entry). So it's a panel job: Web Application → NGINX Config, either RunCloud's Cloudflare real-IP template or a custom config with one `set_real_ip_from <cidr>;` per Cloudflare range plus `real_ip_header CF-Connecting-IP;`. Because the trust is limited to Cloudflare's ranges, a forged header sent straight to the origin is ignored, the same guarantee the PHP-side check gives. Do it in the same hour as the proxy flip: every log line before it is unattributable. **Verify in the Apache access log** (unbuffered, and the layer PHP sees); the nginx access log may sit silent after the redeploy (see "RunCloud nginx access logs are BUFFERED"). Keep the PHP-side check in hand-written handlers anyway: it costs nothing and survives a webapp whose nginx config was never touched.
**First seen:** Nametank, 2026-10-20. · **Clemente, 2026-09-08** — first request after the proxy flip logged a Cloudflare edge address; the panel real-IP template was applied the same evening, and a later sample of 300 Apache access-log lines held no Cloudflare addresses. `REMOTE_ADDR` inside PHP was not probed separately. The project notes said "no Cloudflare in front," but DNS had moved to Cloudflare after kickoff, and the form's rate limit was keyed on edge IPs. The same pass found another webapp on the same box with both bugs: `REMOTE_ADDR` in its contact handler, and an unchecked `CF-Connecting-IP` in its portal.

### Distributed login brute force beats per-IP limiters — challenge `wp-login.php` at Cloudflare, and match with `ends_with`
**Symptom / When:** The login limiter (ASE, Limit Login Attempts, Wordfence) logs hundreds of failures a day and never locks anyone
out. Every attempt comes from a different IP (Nativity: 349 failures from 349 IPs in one day), so a "5 per IP" rule never trips.
The usernames tried are telling: whatever the site leaks (hashed author slugs ASE publishes, the real login from oEmbed `author_name`).
**Fix:** a zone custom rule (dashboard: Security → **Security rules** → Create rule → Custom rules; the old "Security → WAF" path is gone),
action **Managed Challenge**:
`(ends_with(http.request.uri.path, "/wp-login.php") and not ip.src eq <office IP>)`, plus a **Block** rule on
`ends_with(http.request.uri.path, "/xmlrpc.php")`. Use `ends_with`, not `eq "/wp-login.php"`: **319 of 832 bot POSTs used `//wp-login.php`**,
which an exact match misses. Close the leaks too (`mp-user-enumeration-hardening`, `01`). The zone DNS/SSL token can't write rules, so add
them in the dashboard. "Zone lockdown request failed" on that page is a paid feature failing to load on a free zone. Ignore it.
**Verify:** `curl -sI <site>/wp-login.php` → 403 with `cf-mitigated: challenge` (and the `//` form). XML-RPC's 403 body should be
Cloudflare's "you have been blocked", not WordPress's. A real browser login passes the challenge on its own.
**First seen:** Nativity, 2026-11-21, on cutover day. Compare the limiter's daily failure count the next day to decide whether it can go.

### Cloudflare's "Redirect from WWW to root" template only matches https
**Symptom / When:** `https://www.<domain>/…` 301s to the apex correctly, but `http://www.<domain>/` returns a **404 from the origin**, served through Cloudflare (`cf-cache-status: DYNAMIC`, no `location`).
**Why:** The template's request-URL wildcard is `https://www.*`, so plain-http requests never match. They fall through to the origin, and RunCloud's nginx has no vhost for `www` (only the apex is attached to the webapp), so the default server answers 404.
**Fix:** Edit the one rule. There's no need for a second one. Match `*://www.<domain>/*` and target `https://<domain>/${2}`, 301, with **Preserve query string** on. Or use a custom filter (`http.host eq "www.<domain>"`) with a dynamic target `concat("https://<domain>", http.request.uri.path)`. Either way it's one hop from http or https. Verify with `curl -sL -w '%{num_redirects} %{url_effective}' http://www.<domain>/about/`, which should show `1` and the https apex. No RunCloud domain or extra certificate is needed: the edge answers, and Universal SSL already covers `www`.
**First seen:** Nametank, 2026-10-20.

### A Cloudflare zone left pending is purged — re-add it, and check delegation at the right registry
**Symptom / When:** Weeks after adding a domain to Cloudflare (nameservers never switched because the registrar was locked), you go to create a zone-scoped API token and the zone isn't selectable; the old zone-scoped token returns 9109.
**Why:** Cloudflare deletes zones that stay pending. The re-added zone may or may not get the same nameserver pair. A zone-scoped token can't exist before its zone does, and a token without Zone Edit can't call `PUT /zones/{id}/activation_check` (9109); the dashboard's "Check nameservers now" button can.
**Fix:** Re-add the domain in the dashboard (Free, **Bot Preference Sync off**, since it copies account-level AI-bot and managed-robots.txt preferences into the zone), then mint the token. Compare the imported records with `dig @8.8.8.8` before anything else. Imports come back **proxied** for A/CNAME, so set them DNS-only for the switch, and keep mail hosts and Mailgun's `email.<sub>` CNAME DNS-only for good. To see whether a registrar change has reached the registry, ask the TLD's own server, not `a.gtld-servers.net` (which only serves `.com`/`.net`): `dig +norec NS <domain> @$(dig +short NS org. | head -1)`. Also run a redirect verifier against the **canonical** host; against the apex every row "fails" because the first hop is apex → www.
**First seen:** WCDP, 2026-11-16 (the zone created at go-live was gone; the registry delegated ~25 minutes after the registrar save).


## Cutover

### Verifying a cutover *from ANY box that resolved the domain before the flip* — its DNS cache still points at the OLD origin
**Symptom / When:** Post-cutover, `curl https://thedomain/` returns the OLD site (stale content, old headers), while real users and `dig @8.8.8.8` show the new origin. Leads to hours chasing a phantom "stale cache" (FastCGI? Cloudflare?) that does not exist. **This fires from any box that resolved the domain before the flip — not only the migrated origin box.** That includes the staging/admin box you are running the cutover *from*, which is not the new origin at all.
**Why:** During cutover the box queried the apex while it still pointed at the old IP, and cached that (systemd-resolved / the record's TTL). Bare `curl` from that box keeps hitting the old origin until the cache expires. **Nothing to do with any page cache** — which is exactly why it burns so much time. ⚠️ Do not read this as "I'm not on the origin box, so bare curl is safe here" — the mechanism is the resolver, and it is indifferent to which box you are on.
**Fix:** Never trust bare `curl` from the box during a cutover.
```bash
curl --resolve domain:443:<NEW_ORIGIN_IP> https://domain/   # the new origin directly
curl --resolve domain:443:<CF_ANYCAST_IP> https://domain/   # the public/edge path
getent hosts domain                                          # what the box actually resolves
```
`resolvectl flush-caches` clears it, but `--resolve` is the reliable habit — use it for **every** cutover verification regardless of which box you are on. Note the inverse also matters post-launch: once the cache clears, bare curl becomes trustworthy again — re-verify rather than carrying the workaround forever. **Read the `server:` header to tell which origin answered** — `server: Squarespace` or `server: Pepyaka` (= Wix) means you are looking at the departing host, not a broken launch.
**First seen:** TAB, 2026-06-27 — a long false-alarm "RunCloud/Cloudflare is serving a stale homepage" investigation; the box's resolver simply still pointed the apex at the old box. **Highland, 2026-08-04** — same trap from a *third* box: immediately after the flip, a bare `curl` from the staging box (neither old nor new origin) returned `server: Squarespace` with the departing host's July LE cert while the edge was already serving the new site correctly. Believing it would have triggered a rollback of a cutover that had already succeeded. Folded at the Highland harvest with the framing broadened from "the origin box" to "any box". **WCDP, 2026-09-30** — same again after a Wix DNS edit (TTL 3600): a plain curl showed `server: Pepyaka` and failed every check until pinned with `--resolve`. **MMHN, 10/08/2026** — on the new origin box itself, minutes after the flip, results **flipped mid-run** rather than staying stale: a redirect verifier reported 32 legacy URLs whose targets "404" or "301 again" (they were hitting the old site), and a headless GA4 check logged a `page_view` on an old-site URL. Public resolvers and the authoritative NS already showed the new IP. **Chromium keeps its own DNS cache**, separate from the box's stub resolver, so pin it too: `--host-resolver-rules="MAP <domain> <new-ip>"`. Re-run any failure pinned before believing it (all 32 then passed). And if the old box still loads the same GTM container, its hits land in the same GA4 property during the TTL window.

### Verify a served static asset via its `?ver=` URL — the BARE file URL is served from a stale static cache
**Symptom / When:** You edit the child theme `style.css`, `curl` the plain file URL to verify, and get the OLD content — even though the on-disk file is correct and the page itself shows the new styling.
**Why:** Nginx/RunCloud static-file caching serves a cached copy for the bare URL. WordPress enqueues the stylesheet with `?ver=filemtime(...)`, so the *page* always requests a fresh build when the file changes — but a bare `curl …/style.css` can hit the stale cache and mislead verification.
**Fix:** Verify against the exact URL the page references (grep the page for `style.css?ver=…` and curl that), or append a cache-buster (`?cb=$RANDOM`). Trust the on-disk file and the versioned URL, not the bare URL.
**First seen:** TAB, 2026-06-25 — chased a "CSS not applying" ghost for several steps; the versioned URL had served the correct CSS all along.
**The inverse, behind Cloudflare (MMHN, 2026-09-06): a versioned URL is stale when `ver` doesn't change.** A plugin script enqueued with the plugin's version constant (`?ver=1.0.0`) keeps the same URL across every edit, and Cloudflare (which caches `.js`/`.css` by default) keeps serving the old copy while every origin-side check passes. Version enqueues with the file's mtime, e.g. `PLUGIN_VERSION . '.' . filemtime( $path )`, so any edit changes the URL. A CF purge also works, but per incident; the mtime version removes the class of problem. Found when a JS dedupe fix "didn't work" for one test cycle.

### Migrating a site that carries WooCommerce Subscriptions — reset the staging-site lock or renewals silently stop
**Symptom / When:** Post-migration, automatic subscription renewals are created but never charged; the gateway is never called.
**Why / Fix:** WCS's duplicate-site guard still points at the pre-migration URL, so production is treated as a clone. Full mechanism, the CLI fix and the verification step: `03` → **WooCommerce** → "the staging-site lock silently SKIPS all automatic renewals after a Local→production migration". **Belongs on the deploy checklist for any migration carrying subscriptions.**
**First seen:** VMG, 2026-06-07 — cross-referenced here at the 2026-07-15 harvest because the trigger is the cutover, while the mechanism is WCS's.

### Premium plugin licences stay bound to the OLD domain after a migration — version checks still work, so "no update available" is not proof of health
**Symptom / When:** Post-migration, a licensed plugin reports an available update and then fails it with `Download failed. "Unauthorized"` (HTTP 401). Meanwhile the plugin's own `*_license_status` option still reads `valid`, and every *other* premium plugin reports no update at all — which reads as "everything is current."
**Why:** Two independent mechanisms. The **version check** is licence-agnostic, so the store answers it from any domain — that is why updates appear to be detected normally. The **download** is a signed URL carrying the requesting site's domain (visible base64 in the EDD package URL), and the store rejects it because the activation is still registered against the pre-migration hostname. The stored `license_status` is cached state copied over in the database; it reflects the *old* domain's activation and is never re-validated by the version check.
**Fix:** Re-activate every premium licence against the new domain as a migration step, before concluding anything about update state. Until then, treat "no update available" on the other premium plugins as unverified: the check is genuinely working, but the moment any of them *does* have an update it will 401 the same way. A `valid` status option is not evidence — decode the download URL or attempt one update to find out.
**First seen:** WCDP, 2026-08-11 — ACSS 3.3.6 → 3.3.7 failed 401 while its status option read `valid`; the signed URL decoded to the new dev hostname.

### `google-site-verification` TXT records must be carried into the new DNS zone — and they may not be Search Console at all
**Symptom / When:** Planning a platform migration (Squarespace/Wix/Shopify → WordPress) where DNS moves to a new provider. The apex carries one or more `google-site-verification=…` TXT records, often several, and often nobody at the client remembers creating them. The temptation is to drop them and "start fresh".
**Why:** Two separate things get conflated. (1) `google-site-verification` is **not Search Console-exclusive** — the same record type backs Google Workspace, Google Ads, Merchant Center, and can back a Business Profile. A client who "doesn't know what Search Console is" may still have a record that is load-bearing for their email or their GBP. (2) The *history* argument for keeping them is **false**: Google collects Search Console data whether or not anyone has verified, and verifying a property surfaces up to **16 months** of backfilled performance data. Un-verifying revokes a *person's access*; it does not delete Google's data.
**Fix:** Copy every existing TXT record into the new zone verbatim at cutover — three strings cost nothing, and a blind deletion during the riskiest hour of a migration is expensive to diagnose. Then verify your **own** new `sc-domain:` Domain property (covers http/https and www/non-www in one), add the client as an owner so it is their asset, and only then identify the legacy records from *inside* Search Console (Settings → Users and permissions) before pruning. A DNS record alone tells you nothing about what it belongs to or who holds it.
```bash
dig +short TXT example.com | grep google-site-verification
```
**First seen:** Highland, 2026-08-04 — three verification records on the apex, client unfamiliar with Search Console, and no way to attribute them from DNS. An earlier note in this project's docs claimed dropping them would destroy the site's search history; that was wrong and was corrected on the spot.


### A crawl only finds what is still linked — platform sitemaps under-report, and legacy URLs need analytics
**Symptom / When:** Building the 301 map for a migration. You pull the old site's `sitemap.xml`, get a handful of URLs, and assume that is the site. Post-launch, 404s appear for pages nobody knew existed.
**Why:** Hosted-platform sitemaps list current, published, navigation-reachable pages. They omit orphaned pages, old campaign landing pages, and anything unlinked but still indexed — precisely the URLs that carry inbound links and still receive traffic. A crawl inherits the same blind spot: it can only follow links that exist today.
**Fix:** Three sources, not one. (1) The platform sitemap. (2) A depth-limited crawl from the homepage to catch what the sitemap omits. (3) **Search Console / analytics top-pages export**, which is the only source that surfaces URLs nothing links to any more. Do (3) *before* DNS moves, while access still exists. Also check which paths the new CMS already canonicalises — WordPress 301s a missing trailing slash natively, so `/about` → `/about/` needs no rule, and writing one only masks a future slug change.
**First seen:** Highland, 2026-08-04 — the Squarespace `sitemap.xml` listed 4 URLs; a crawl found 6; only 3 needed rules, because WordPress already handled the slash-only differences. Analytics-sourced legacy URLs were flagged as the remaining gap.

### A child page's slug makes the old flat URL resolvable — map legacy redirects ungated, and switch off WP's guess redirect
**Symptom / When:** A legacy redirect map for a move to a new IA that nests pages (`/volunteer` → `/get-involved/volunteer/`) is gated on `is_404()`. Some legacy URLs never reach the map, and typos never reach the 404 log.
**Why:** The new child page's slug is `volunteer`, so WordPress can match or *guess* `/volunteer` itself. `redirect_guess_404_permalink` (inside `redirect_canonical`, priority 10) sends slug-prefix matches to whatever page it finds. The 404 gate then never fires, or fires after WP has already redirected somewhere of its own choosing. The guess redirect also turns every typo into a 301 to a plausible page, so genuine misses never show up in a 404 log.
**Fix:** When none of the legacy paths is a live URL on the new site, match the exact path **without** an `is_404()` gate at `template_redirect` priority 1: case-insensitive, trailing slash optional, query string carried over. Add `add_filter( 'do_redirect_guess_404_permalink', '__return_false' );`. Check collisions first: `SELECT post_name, post_type FROM wp_posts WHERE post_name IN (<legacy slugs>)`. Verify every row by request, including trailing-slash, case and UTM variants. This is a different `redirect_canonical` branch from 03's "`redirect_canonical` 301s requests you meant to serve — a term archive to a same-slug CPT single, and a custom rewrite endpoint to a trailing slash".
**First seen:** WCDP, 2026-09-30 — Wix → WordPress legacy map. ⚠️ When MMHN is harvested, fold in its attachment-slug entry (same family, different collider).

### A Wix-registered domain cannot change nameservers — moving DNS means a registrar transfer, and Cloudflare Registrar can't be the first hop
**Symptom / When:** Wix → WordPress migration where the domain was bought through Wix. The plan is "add the zone to Cloudflare, paste its two nameservers at the registrar". Wix's domain screen no longer offers a nameserver change at all.
**Why:** Wix only lets you edit records inside Wix DNS for domains it registers. The only way out is a registrar transfer, and **Cloudflare Registrar only accepts transfers of zones already active on Cloudflare nameservers**, which is exactly what Wix blocks.
**Fix:** Surface it at **kickoff**, not at cutover. If DNS must move: (1) create the Cloudflare zone first so the records wait there; (2) transfer to a registrar that accepts **custom nameservers during the transfer**, and set Cloudflare's there so the domain arrives already on CF; (3) check the registrant email is an inbox someone reads, because the approval mail goes there. A .org/.com transfer takes up to 5–7 days and adds a year. If launch can't wait, launch on the existing Wix DNS by editing the A/`www` records there (see the fallback path in the HSTS entry below) and treat the transfer as the client's decision.
**First seen:** WCDP, 2026-09-30 — the Cloudflare zone was built and audited, then Wix refused the nameserver change on launch day.


### The departing host's HSTS header dictates your cutover order — check it BEFORE planning one
**Symptom / When:** Planning a platform migration where the new origin has no TLS certificate yet. The obvious order is: flip DNS → run Let's Encrypt HTTP-01 → done, accepting "a few minutes of 404s". In practice returning visitors get a **full-page certificate interstitial** for the whole window, and there is no http fallback to soften it.
**Why:** Three facts compound. (1) **LE HTTP-01 cannot validate until DNS already points at the new box**, so the cert can never be pre-issued on that method — DNS genuinely must move first. (2) The new origin has no **trusted** cert. As of 2026-08 a RunCloud webapp with no SSL had **no HTTPS vhost**, so every `https://` request fell through to the catch-all (which answers **200** with "Website Unavailable" under a mismatched cert). ⚠️ **Corrected 2026-09:** a webapp created in 2026-09 **ships a self-signed placeholder** (`CN = RunCloud Web Certificate`, issuer `RunCloud WebSSL Root CA`), so HTTPS answers for the right site before DNS moves — test it pre-DNS with `curl -k --resolve <host>:443:<origin-ip>`. The conclusion is unchanged: HSTS browsers reject a self-signed cert exactly as they reject a mismatched one. ⚠️ **OPEN — a third behavior, probably create-path-dependent (Clemente, 2026-09-08).** A webapp created through `/webapps/custom` in 2026-09 had **no** placeholder: in the window before its LE cert landed, `https://<new-host>/` hit nginx's `default_server` for :443 (another webapp with SSL), whose own canonical redirect **301'd visitors to that other client's domain**. Behind Cloudflare on Full the edge cert was valid, so there was no warning at all, just someone else's homepage, for about six minutes. So "Website Unavailable", the self-signed placeholder and a cross-site 301 have all been observed. Which one a new webapp gets likely depends on how it was created (`/webapps/custom` vs `/webapps/wordpress` vs the panel), and that is **untested**. Settle it with one scratch webapp per create path, before DNS points at any of them: `openssl s_client -connect <origin-ip>:443 -servername <host> </dev/null | openssl x509 -noout -subject -issuer`, then `curl -skI --resolve <host>:443:<origin-ip> https://<host>/`. Until then, run that same pair against the real hostname before any cutover, so the catch-all is a known quantity; pre-issuing the cert (DNS-01, or a Cloudflare Origin cert as `custom`) avoids the window entirely. (3) The departing host is very likely sending **HSTS**: Squarespace sends `max-age=15552000` (180 days), so every browser that visited in the last six months is pinned to HTTPS-only and **will refuse to fall back to http**. Every indexed URL is an https URL too. So the "soft" window is actually a hard failure for exactly the people most likely to visit.
**Fix:** Check first, then choose the order:
```bash
curl -sI https://the-old-domain.com/ | grep -i strict-transport-security
```
If HSTS is present (assume it is), go **proxy-first** and the gap disappears entirely:
1. Zone SSL → **Flexible** *first*, while records are still grey — it is a no-op until something proxies, and setting it after you proxy means a window where CF speaks HTTPS to a certless origin and serves the catch-all. ⚠️ **Only when `home`/`siteurl` are still `http://`.** If they are already `https://` (a site built and migrated on https), **stay at Full and skip Flexible**: under Flexible CF fetches the origin over http, WordPress 301s the non-SSL request to its https home, and CF fetches that over http again, an instant redirect loop the moment the proxy is on (WordPress ignores `X-Forwarded-Proto` unless wp-config maps it to `$_SERVER['HTTPS']`). On Full, the http-01 challenge still reaches origin :80, so LE issues through the proxy; https requests meet the origin catch-all (fact 2) until the cert lands, then go straight to step 4's Full (strict). (Clemente, 2026-09-08 — zone left at Full deliberately; LE issued through the proxy in ~4 minutes.)
2. Flip the A record **and enable the proxy in the same change**. Visitors ride the CDN's own edge cert, which satisfies HSTS; the CDN reaches the origin over plain HTTP, which works from the start.
3. Issue LE at the origin — **the ACME challenge still validates through the proxy**, provided `always_use_https` is OFF so the http challenge is not redirected.
4. Origin cert live and verified → zone SSL → **Full (strict)** → *then* `siteurl`/`home` → `https://`. Flipping those while still on Flexible is the classic redirect loop.
5. `always_use_https` → on, so the http→https hop terminates at the edge.
**Reduce the apex to ONE record before flipping**, then PATCH that record in place — an atomic switch, rather than deleting three records and creating a fourth while resolvers round-robin across a mixed old/new set. The old host keeps serving on its remaining IP throughout.
**Set both records to TTL 60 well ahead of the cutover.** It makes propagation ~1 minute and, more importantly, makes rollback ~1 minute — which is what actually bounds your worst case.
**When proxy-first is impossible** (DNS can't reach a CDN — e.g. a registrar-locked domain, see the Wix entry above), a plain flip is unavoidable, so **bound the window to minutes** instead of avoiding it:
1. Build and verify fully pre-DNS against the origin with `--resolve` (pages, 301 map, robots, sitemap) — the placeholder cert in fact (2) makes this possible with `-k`.
2. **Reduce the apex to ONE A record** at the registrar (delete every old-host IP, or resolvers round-robin into the old site) and point `www` at the apex (CNAME) or the same IP. Leave MX and TXT alone.
3. Watch the **authoritative** nameservers (`dig @<registrar-ns> <domain> A`), not a resolver. The moment they answer the new IP, issue LE — HTTP-01 validates against the authoritative answer, not cached resolvers. It took about a minute.
4. Keep testing with `--resolve` afterwards — the box's own resolver holds the old answer for the record's TTL (see "Verifying a cutover *from ANY box*…" above).
**First seen:** Highland, 2026-08-04 — Squarespace → RunCloud (an OpenLiteSpeed production box). Proxy-first was chosen after finding the 180-day HSTS; the cert then issued in **30 seconds**, but the decision was correct regardless, because the downside was a cert interstitial and not a 404. Zero user-visible interruption; verified at every step. **WCDP, 2026-09-30** — the fallback path: Wix DNS (registrar-locked), Wix HSTS `max-age=31556952` (one year); apex reduced to one A record, LE issued in the panel within about a minute of the authoritative answer flipping. Same launch corrected fact (2): the new webapp served RunCloud's self-signed placeholder, not the catch-all.


### An incremental deploy to a production copy with no Git/CI can't assume a full DB sync is safe — production drifts independently
**Symptom / When:** Pushing a session's local work to a production copy that has no deploy pipeline (Duplicator-style local → server moves). The obvious route, `wp db export` locally and `wp db import` on production, looks safe because an earlier check found "no drift": same post counts, same users.
**Why:** "No drift" at the **content** level says nothing about the **config** level. Plugins get installed and configured straight against production's DB by an earlier SSH session, entirely outside the local → production flow, and a blind full-DB overwrite silently reverts all of it. Separately, a create-only deploy script correctly skips anything whose ID already exists, which is exactly why it misses an **edit** to an item that existed on both sides before the session started.
**Fix:**
1. Before any deploy, diff the options and plugins that could plausibly have been touched on either side (`wp option get <key>` and `wp plugin list` at both ends). Don't lean on a prior "no drift" finding from a different check.
2. If anything differs, deploy surgically, not by full DB replace. Rsync changed files individually (no whole-dir `--delete`), and move DB-resident items (posts, terms, templates, global classes) with a small idempotent `wp eval-file` export/import pair: `serialize()` to a file, `scp` it, import via `wp_insert_post` / `update_field` / `wp_insert_term`, **matched by slug or title, never by numeric ID** (post IDs and even table prefixes can differ for identical content).
3. After the deploy, hash-diff every artifact of each kind you touched (md5 of each item's serialized content, keyed by stable ID, every Bricks template and every global class) across both sides. Don't trust the script's "created N" output or your memory of what changed.
**Comparing Bricks trees across installs gives false differences.** A byte or hash comparison flags trees even after domain normalizing, because PHP's serialized string lengths change with the domain and code signatures differ per install. Unserialize, drop `signature`, `time` and `user_id`, then normalize and hash. And a regex over a SQL dump silently drops large rows (backtrack limit): use a real tokenizer or restore the dump, and check the parsed count before believing a diff.
**First seen:** THM, 2026-08-30 — planning caught that an image-optimizer plugin's API key and settings existed **only** on production, and a maintenance gate was ON there but deliberately OFF locally; a full import would have wiped the key and re-exposed a gated pre-launch site. The first create-only content pass still missed edits to 3 pre-existing Bricks templates and 2 global classes. Only the per-ID hash diff found them, and it also surfaced ~475 ACSS utility classes missing on production from an earlier pass that was never followed by a regen there. · **Extended:** MFH, 2026-11-04 — 11 "changed" trees went to 0 once compared properly, and a regex parser had read 160 of 419 options.

### A migration search-replace rewrites URLs INSIDE Bricks element settings — diff domain-normalized, or every image reads as a change
**Symptom / When:** After moving a site to a new domain, a diff of the live Bricks tree against a pre-migration backup reports **every image and every icon-set SVG as modified**, beside the few elements that genuinely changed. The real edits are buried, and the obvious reading ("someone touched all the images") is wrong.
**Why:** Bricks stores **absolute URLs inside element settings**, not just attachment IDs: `settings.image.url`, `settings.image.full` and `settings.iconSet.svg.url` all carry the full origin. The migration's domain search-replace rewrites them in place. The attachment `id` is unchanged, so nothing is broken, but a byte comparison of the settings blob flags each one.
**Fix:** Normalize the origin before comparing; whatever still differs is a real edit.
```python
import re, json
def norm(o):  # domain-agnostic settings compare
    return re.sub(r'https://[a-z0-9.-]+/wp-content', 'https://X/wp-content',
                  json.dumps(o, sort_keys=True))
```
**Don't order events by file mtime on a migrated box either.** A Duplicator restore or rsync restamps the webroot to the restore time; use `post_date` / `post_modified` and content diffs. This qualifies `00`'s "reconstructing a dead session" list, which offers filesystem mtimes as evidence (see the caveat there).
**First seen:** Clemente, 2026-09-08 — reconstructing an unrecorded session after a dev → staging domain move. One page showed 12 "changed" elements; 9 were the domain rewrite and 3 were real copy edits.

### Old image URLs can't be redirected from WordPress — on a hybrid stack nginx 404s a missing upload before PHP or `.htaccess` runs
**Symptom / When:** Planning redirects for a migration whose media moved (`uploads/2021/01/x.png` → `uploads/2026/07/x.png`). A `template_redirect` rule works for every page URL and never fires for an image URL.
**Why:** On the RunCloud hybrid stack nginx serves static extensions itself (see the static-file entry under RunCloud), so a missing file under `/wp-content/uploads/` is a 404 straight from nginx: no `x-powered-by`, no WordPress. `.htaccess` is equally blind, since Apache never sees the request.
**Fix:** Image redirects need a RunCloud nginx custom config (panel-only; the API can't write nginx) or CDN-level bulk redirects (Cloudflare Bulk Redirects). Size the reward first: Search Console reports image-search traffic by *landing page*, and those pages are usually already in the redirect map, so Google re-finds the new image URLs when it recrawls them. Skipping it for launch and revisiting with Images data a few weeks later is usually right. To see which layer answered, `curl -sI <missing-upload-url>` and look for `x-powered-by`.
**First seen:** MMHN, 2026-09-29 — Google Images was a large share of search impressions and every upload path changed at import; deferred to post-launch.

### GoDaddy DNS — the TTL floor is 30 minutes, and the host field appends the zone
**Symptom / When:** (1) A runbook plans "TTL → 600" before a cutover, then the authoritative answer reads `1800`. (2) A record typed as `_dmarc.<domain>` "never goes green".
**Why:** (1) GoDaddy's TTL picker bottoms out at "1/2 hour", so a planned 10-minute switch/rollback window is really 30. (2) The host field is relative to the zone, so a fully qualified name typed in becomes `_dmarc.<domain>.<domain>`.
**Fix:** Plan cutover and rollback timing around 1800 on GoDaddy-hosted zones and lower it at least an hour ahead (the old TTL has to expire first). Type host names relative (`_dmarc`, `_acme-challenge`). Read every change back from the **authoritative** nameserver, not the UI or a resolver: `dig @nsXX.domaincontrol.com <name> <type>`.
**First seen:** MMHN, 2026-10-02 (host-field append, while checking DMARC) and 2026-10-07 (TTL floor, at T-1).

### Stripe "Configure webhooks" can be run from WP-CLI — and it deletes every other endpoint at the same URL
**Symptom / When:** After a cutover that keeps the same domain, the new site should own its own live webhook endpoint (fresh secret, current API version) rather than reuse the old site's.
**Why:** `wp eval 'woocommerce_gateway_stripe()->account->configure_webhooks("live");'` is exactly what the settings button calls (`WC_Stripe_Account::configure_webhooks`, plugin 11.0.0). It POSTs a new endpoint on the plugin's API version with its current event list, saves `webhook_secret` + `webhook_data`, clears the webhook state, and then **deletes every other endpoint pointing at the same URL**. The UI doesn't say so.
**Fix:** Back up `woocommerce_stripe_settings` (mode 600) first, and list `GET /v1/webhook_endpoints` before and after. The cap of 3 API versions per mode applies to the POST. Live mode has no test-send, so "received" appears only with the first real event: put it on the post-launch checklist.
**First seen:** MMHN, 10/08/2026 — the old site's live endpoint (2024-06-20 API, 19 events) was replaced by a new one (2026-03-25.dahlia, 23 events) at launch.

### A cutover that doesn't migrate orders must still hand over the OLD site's open orders
**Symptom / When:** "Orders start fresh" is decided and the order archive planned, but nothing checks for unfulfilled orders. At launch the old site had 8 Processing + 1 On-hold, six from the previous four weeks. Staff move to the new admin and never see them.
**Why:** An archive export answers "what happened"; it doesn't put live work in front of anyone. Orders placed on the old box between the final package and DNS settling are missed the same way.
**Fix:** In the launch-morning order, from the final DB-only package, export every order in `processing`/`on-hold`/`pending` as its own CSV and hand it to the client on launch day, with "check the new-order inbox for anything placed on the old box between the package and DNS settle." Belongs in the cutover runbook template.
**First seen:** MMHN, 10/08/2026.

### Maintenance page: Bricks maintenance mode does not cover WordPress's own update window
**Symptom / When:** A branded Bricks maintenance template exists "for plugin updates," but mid-update visitors still get *"Briefly unavailable for scheduled maintenance."*
**Why:** Core writes `ABSPATH/.maintenance` while updating and `wp_maintenance()` dies before the theme loads, showing `WP_CONTENT_DIR/maintenance.php` if present. Bricks maintenance mode (`maintenanceMode` + `maintenanceTemplate`) only covers a window you open manually; its picker lists `content` templates only, so the template must carry no conditions.
**Fix:** Build both from one design: the Bricks template for planned windows, plus a self-contained `maintenance.php` drop-in (no WP functions; send `503` + `Retry-After` + `no-store` yourself; `if (!defined('ABSPATH'))` → 404 so a direct hit can't render it). Keep the canonical copy in the core plugin and deploy by copy. With a page cache, purge after turning Bricks maintenance on **and** off.
⚠️ **Neither covers a plugin directory mid-rewrite.** A bulk in-place update replaces each plugin's files while live traffic is still bootstrapping WordPress; a plugin whose main file `require_once`s unconditionally (Duplicator Pro, Bricks Advanced Themer, WooCommerce Subscriptions were all seen) fatals the **bootstrap**, before Bricks or `.maintenance` can do anything, and real visitors get 500s for the seconds it takes. Bricks maintenance mode shrinks the exposure (visitors stop generating PHP page renders); it doesn't eliminate it. Run update passes behind it, off-peak, then scan the error log for the window. Payment webhooks and cron are unaffected by Bricks maintenance (see `03`).
**When the window itself swaps the CSS framework**, the template can't depend on either one: literal sizes, `var(--token, #fallback)` colors, and its own `@font-face` with root-relative URLs. Put phone numbers or other self-service on the page if members may need it mid-window.
**First seen:** MMHN, 10/08/2026. · **Extended:** VMG, 2026-08-01 / 2026-10-18 — two in-place update passes each left `require_once` fatals served to Cloudflare-proxied visitors (6 in the second), on a live-billing site. · **Extended:** MFH, 2026-11-04 — rendered correctly on ACSS before the swap and on mpd-core after.

### `auto_update_core_major` can be ON — a site can take WordPress *feature* releases unattended, not just security patches
**Symptom / When:** `wp core version` reports a version nobody applied, and no session recorded the jump. Sessions keep working on the new version without anyone noticing.
**Why:** `wp option get auto_update_core_major` → `enabled`. "WordPress auto-updates are minor/security only" is a default, not a guarantee. With the option on, a feature release lands on its own. (How it came to be on was not traced.) On staging that's cheap (re-package and move on). On a live client site a major release can move editor behavior and page-builder assumptions between two visits, with nobody watching.
**Fix:** Check at cutover and **set the policy deliberately** rather than inheriting whatever the staging install had:
```bash
wp option get auto_update_core_major     # enabled | disabled
wp option get auto_update_core_minor
stat -c '%y' wp-includes/version.php     # when core actually last moved
```
Belongs on the go-live checklist. Related habit: a version written in a doc is a claim, so re-derive it from the install (plugin header, `version.php`) at each maintenance pass; a wrong version string propagates and is never re-checked.
**First seen:** Clemente, 2026-09-08 — staging core read 7.1 against a recorded 7.0.2, with `version.php` dated almost three weeks earlier; four working sessions had run on it unnoticed. The same pass found a plugin version recorded wrong in the docs for two weeks.

## RunCache (RunCloud Hub successor)

### RunCache flushes rewrite rules on activation → every CPT page 404s
**Symptom / When:** After activating/installing RunCache (or possibly a later cache op), **every custom-post-type URL 404s** — through the CDN AND at origin — while regular pages still 200. `wp rewrite list --format=count` shows a truncated set (e.g. **95**, missing the CPT rules) although `permalink_structure` is correct and the posts exist.
**Why:** The plugin calls `flush_rewrite_rules()` on a request where the core plugin's CPTs aren't registered yet, regenerating `rewrite_rules` WITHOUT them. **The SEO spine silently goes down** — and a cache plugin is the last thing you'd suspect.
**Fix:** `wp rewrite flush` (restores the full set — e.g. 95→194).
> **Standing rule: after ANY RunCache settings or cache operation, spot-check that a CPT URL returns 200.** The rewrite count is the canary.
**First seen:** TAB, 2026-06-28 — RunCache activation between sessions 404'd every service/location/project page; caught during routine cache verification, not by monitoring.

### RunCache native page-cache exclusions are enforced at NGINX and synced via the RunCloud API — editing the WP option alone doesn't reach nginx
**Symptom / When:** You add a URL/cookie exclusion but the page still serves cached (`x-runcache-status: HIT`); or you can't find where the rules live (there's no `/page-cache` endpoint on the RunCloud v3 API for a hybrid webapp).
**Why:** `runcloud-native` caching is FastCGI/nginx-level (config `runcache-nginx.conf`). Rules compile into nginx and are pushed via the RunCloud API using `rcapi_key/secret` stored in the `runcache_runcloud_settings` option. A plain `update_option` never regenerates nginx.
**Fix:** Edit via the plugin API, then push:
```php
( new \RunCache\Core\Rules() )->save_settings( $s );  // exclude_url_mch = regex array, e.g. '/request-a-quote.*'
```
```bash
wp runcache-native send-settings   # pushes to nginx — without this, nothing changes
```
Defaults already exclude `/wp-admin/`, `/login.*`, `wp-json`, `feed`, `sitemap`, cart/checkout/account + bypass the logged-in cookie. **Verify origin-direct** (`curl --resolve …:<origin-ip>`): form/auth pages should return `x-runcache-status: BYPASS`.
**Why it matters:** cached HTML on a form page serves **stale form nonces** — the form silently fails for real users.
**First seen:** TAB, 2026-06-28 — excluding the quote/thank-you/contact/auth pages.

### RunCache v0.1.0 — BOTH the object-cache flush and `wp cache flush` are broken (`array_merge()` error), and stale reads will silently clobber your work
**Symptom / When:** Three escalating faces of one bug. (1) `wp cache flush` prints `[RunCache][error] Redis flush error: array_merge(): Argument #2 must be of type array, string given`. (2) After a bulk `wp search-replace` on posts, `get_post()` / rendered pages read **stale** while `wp db query` shows the DB is correct. (3) Worst: a later `wp_update_post()` on a search-replaced post **writes the stale object back**, silently reverting the fix.
**Why:** RunCache 0.1.0's Redis dropin has a broken group/full flush. Per-key get/set/delete work fine, so normal site operation is unaffected — which is why it hides. But `wp search-replace` writes **direct SQL** and its cache invalidation no-ops, so Redis keeps the OLD post object. `get_post()` then returns that stale object, and `wp_update_post()` persists it over your SQL fix. **Reads diverge by path:** `wp db query`/`LOCATE()` hit MySQL (fresh); `get_post`/`get_posts`/page renders hit Redis (stale).
**Fix:**
```bash
# force-flush Redis BEFORE any get_post-based edit or verification
PW=$(grep -oP "RUNCACHE_REDIS_PASSWORD',\s*'\K[^']+" wp-config.php)
redis-cli -a "$PW" -n 0 FLUSHDB     # single-app box — all keys are runcache*
wp runcache purge
# then re-check a CPT URL returns 200 (rewrite canary)
```
**Verify content writes with `wp db query` + `LOCATE()` (MySQL-direct), NOT `get_post` or rendered HTML**, until caches are flushed. Sequence edits so any `wp_update_post` on a post runs *before* a search-replace on that same post — or flush between them. For page-cache clears use `wp runcache purge`, not `wp cache flush`.
**First seen:** TAB, 2026-06-28 (the flush error, thought benign) → **TAB, 2026-07-15** (the real cost): an internal-link cleanup where search-replace fixed a URL, then a later `eval-file` did `get_post` → `wp_update_post` and restored the broken one. `LOCATE()` proved only that post was dirty. Re-running the replace + `FLUSHDB` (10,632 stale keys) + `runcache purge` resolved it.

### RunCache Redis object cache: config lives in `provider.redis` → `RUNCACHE_REDIS_*` consts; the legacy `RCWP_*` fallback won't pick up a plain host+password
**Symptom / When:** `wp runcache enable-object-cache` reports success but no dropin installs, no `RUNCACHE_REDIS_*` consts appear, Redis stays at 0 keys and `wp_using_ext_object_cache()` is none — even with `RCWP_REDIS_HOST`/`RCWP_REDIS_PASSWORD` in wp-config.
**Why:** `enable` uses the existing (empty) `provider.redis`. The `RCWP_*` fallback needs BOTH `RCWP_REDIS_PASSWORD` **and** `RCWP_REDIS_DOMAIN`, and treats the password as a `[username,password]` array — a plain string plus a missing DOMAIN makes it bail silently.
**Fix:** Set the provider explicitly:
```php
( new \RunCache\Core\ObjectCache() )->save_settings([
  'enable' => true, 'object_cache_type' => 'redis',
  'provider' => [ 'redis' => [ 'host'=>'127.0.0.1','port'=>'6379','password'=>$pw,'key'=>'runcache:tab:' ] ],
]);
```
Writes the consts and installs `object-cache.php`. Redis password = `/etc/redis/redis.conf` `requirepass` (sudo). Verify `wp_using_ext_object_cache()` and a climbing `dbsize`.
**⚠️ Before a second app shares Redis:** set a `maxmemory` cap and an eviction policy — a default install is uncapped `noeviction`.
**First seen:** TAB, 2026-06-28 — bare `enable-object-cache` no-op'd until `provider.redis` was set.

### RunCache on a hybrid webapp proxy-caches large static files WHOLE — exclude them before enabling, or it fills the disk
**Symptom / When:** Minutes after enabling RunCache native on a hybrid (nginx → Apache) webapp: load average 12–19 on 2 vCPU with low CPU% (60–85% iowait), 200–400 MB/s disk writes, swap climbing, `df` dropping ~1.7 GB per 10 s. A range request for a big file answers `206` with **`x-runcache-status: HIT`**. Nothing in any error log. Seen with a 4.66 GB PMTiles map file; applies to any large file Apache serves — video, archives, PDFs, tile sets, `.zip` downloads.
**Why:** On hybrid, RunCache caches through an nginx **proxy_cache** in front of Apache (not just FastCGI). Any file nginx doesn't serve itself as a static (an extension outside its static list, e.g. `.pmtiles`) goes to Apache **through that cache**. On a cacheable miss nginx drops the client's `Range` header and fetches the **whole** file upstream to store it — so every small range request becomes a full-file write, several in parallel (a map page's tile requests, or a PageSpeed run on it, is enough). The fills land in nginx's temp dir **`/RunCloud/Packages/nginx-rc/nginx/proxy_temp/`**, not the cache dir, so `max_size` (`cacheFolderSize`, default 50 GB) doesn't bound them, and in-flight fills keep writing after the client disconnects and after the RunCache config is deleted.
**Fix:**
- **Prevent:** before (or the moment after) enabling, add every large-file path to the URL exclusions and push — e.g. `/tiles` — via `( new \RunCache\Core\Rules() )->save_settings($s)` + `wp runcache-native send-settings` (see the exclusions entry above). Verify with `curl -r 0-100 <big file>`: expect `206` and **`x-runcache-status: BYPASS`**. Hammer it (40 parallel range requests) and confirm `df` doesn't move. Inventory candidates first: `find <webroot> -type f -size +50M`.
- **Stop a live fill (no root needed):** `DELETE /servers/{s}/webapps/{w}/runcache` (removes the nginx config — note it also **uninstalls the plugin**), then restart nginx through the API to kill the in-flight fills: `PATCH /servers/{s}/services` `{"action":"restart","realName":"nginx-rc"}`.
- **Reclaim (root):** `find /RunCloud/Packages/nginx-rc/nginx/proxy_temp/ -mindepth 1 -delete`. The `runcloud` user can read neither that dir nor `/var/cache/nginx-rc/runcache-*` (which may well be empty); find the space with `du -xh / --max-depth=3 | sort -h | tail` as root.
- Install/uninstall each flush rewrites again — `wp rewrite flush` afterwards (canary entry above).
**First seen:** MMHN, 2026-10-02 — 61 GB of `proxy_temp` in ~4 minutes, disk down to 4 GB free before the nginx restart stopped it; the database never hit full. Reinstalled with `/tiles` excluded: bypass verified, 40 parallel range requests = +1 MB.

### RunCache 1.3.0 — a URL exclusion with `?` or `*` is treated as a glob and escaped, so a regex quantifier kills it
**Symptom / When:** A regex exclusion saves fine and `send-settings` reports success, but the matching URLs still go `MISS` → `HIT`.
**Why:** `Runcloud::glob_to_regex_if_needed()` checks `strpbrk($pattern, '*?')`. Any hit runs the whole pattern through `preg_quote()`
and maps `\*`→`.*`, `\?`→`.`. So `\.(pdf|docx?)$` ships as `\\\.\(pdf\|docx.\)\$`, a literal string that matches nothing.
Patterns without `*`/`?` are sent as PCRE untouched.
**Fix:** spell alternatives out instead of `?`: `\.(pdf|docx|doc|xlsx|xls|pptx|ppt|csv|zip)$`. Or use a plain glob (`*.pdf`).
Test a pattern by calling the private method through Reflection before saving. Verify with two requests at origin: expect `BYPASS` both times.
Also new in 1.3.0: `Rules::save_settings()` fires `runcache_rules_updated`, which syncs to nginx by itself (0.1.0 needed `send-settings`).
**Install by API:** `POST /servers/{s}/webapps/{w}/runcache` `{"cacheType":"native","redisObjectCache":false,"cacheFolderSize":50,"cacheValidMinute":480}`
→ "Installation will begin shortly", `status: Completed` ~15 s later. The rewrite-flush canary above fired on this install too (372 → 95).
**Find what Apache serves before enabling:** an Apache ETag looks like `"22266-64b9214f01149"` (size-mtime in µs, no cache-control). nginx's
looks like `"673a0c0c-a83c"` and comes with `cache-control: max-age=2592000`. On a hybrid webapp, **PDFs went through Apache, so through the cache.**
**First seen:** Nativity, 2026-11-21 — `docx?` regex dead on arrival; a 2026 PDF went MISS → HIT before the fix. Annual-report PDFs here run to 58 MB.

## LiteSpeed Cache / OpenLiteSpeed

*New section at the MBC harvest, 2026-08-25. OpenLiteSpeed boxes run LiteSpeed Cache rather than RunCache, and its optimisation features fail in ways that look like application bugs. All three LSCache entries below cost real debugging time before the cache was suspected.*

### LSCache ESI never works on OpenLiteSpeed — every `<esi:include>` ships raw to the browser
**Symptom / When:** Any ESI-dependent LSCache feature breaks, each wearing a different disguise. Observed: cart Update / remove-item forms silently no-op with no error anywhere (the nonce in the form input was an unresolved ESI tag); a ~32px empty strip above the header **for logged-in users only** (LSCache replaces the admin bar with an ESI block, so WP's `html{margin-top:32px}` bump CSS renders with no bar under it — reads convincingly as a body/root layout bug); a raw `wp_rest` nonce placeholder leaking into guest-cacheable HTML.
**Why:** ESI is a LiteSpeed **Enterprise** feature. OpenLiteSpeed does not process it *at all* — not in attributes, not in tag position. The LSCache plugin does not gate the setting on OLS, so it looks configurable, happily emits placeholders, and sends `X-LiteSpeed-Cache-Control: …,esi=on` that the server simply ignores. The `/?lsesi=…` endpoints work when requested directly, which misleads: it is the server-side *substitution* that never happens.
**Fix:** Turn it off. Nothing on OLS can use it, and the features that appear to need it don't — a mini-cart updates via WC's cart-fragments JS, which never involved ESI.
```bash
wp litespeed-option set esi false
wp litespeed-purge all
```
**Verification:** `curl -s <url> | grep -c 'esi:include'` on a served page; nonzero means leaking. **Check logged-in as well** — the admin-bar ESI only appears there. Gotcha inside the gotcha: `wp option get litespeed.conf.esi` prints **empty** for `false`, so use `wp eval 'var_export(get_option("litespeed.conf.esi","MISSING"));'` to tell "off" from "absent".
**First seen:** MBC, 2026-05-22 — a cart breakage cost ~90 minutes and was symptom-patched by editing the `esi-nonce` list, which fixed that one case by accident of scope and left a false mechanism on record ("OLS doesn't substitute ESI inside attributes, only element content" — it does neither). Root cause found 2026-08-07 while chasing the admin-bar gap; ESI disabled outright and the fleet swept.

### LSCache UCSS strips state-only selectors — anything that only renders after a user action
**Symptom / When:** On cacheable pages, a notice or state that appears only in response to a click renders **unstyled** — no background, no padding. The same markup on an uncached page (cart, checkout, account) is fine, which makes it look like a template problem rather than a cache one.
**Why:** UCSS crawls each cacheable page at regeneration time, walks the rendered DOM, and prunes every selector it cannot find. Selectors that exist only in a post-interaction state — success/error notices, `:hover`, `:focus`, markup injected after an action — are never present during a steady-state crawl, so they are pruned as "unused". Pages excluded from caching never get pruned, hence the split behaviour.
**Fix:** Allowlist the selector roots. Patterns are fine and cost nothing at runtime — the list is applied once at regeneration:
```bash
wp litespeed-option set optm-ucss_whitelist '.woocommerce*
.brxe-woocommerce*'
wp litespeed-purge all
```
**Design around it too:** where a JS-applied state can be expressed as an inline style rather than a class, do that — an inline `style.display` cannot be pruned, a `.is-hidden` class can. Any new component with hover/focus styling or a JS-toggled class needs its own allowlist entry; this is a recurring tax, not a one-time fix.
**Verify UCSS is even running before trusting the allowlist.** On one site `optm-ucss` was `1` while `wp-content/litespeed/ucss/` did not exist and zero UCSS files had ever been generated (CCSS generated normally, ~20 URLs sat queued) — so the allowlist was protecting nothing and the real CSS delivery was per-file minification. `ls wp-content/litespeed/ucss/ | wc -l` answers it in one command.
**First seen:** MBC, 2026-05-22 — a WooCommerce add-to-cart notice rendered stripped on `/shop/` but correct on `/cart/`.

### `optm-js_defer` defers **inline** scripts too — it rewrites them into base64 `data:` URIs
**Symptom / When:** An inline script whose entire purpose is to run *before paint* runs after it instead. Every pre-paint pattern breaks the same way: a no-flash theme switch, a "hide what this user already dismissed" guard, a layout-shift preventer. The user sees the element render and then vanish — a visible flash plus a CLS regression on a site that may otherwise measure 0. **The PHP source looks entirely correct**, which is what makes it expensive: the damage exists only in the served HTML.
**Why:** LiteSpeed's "Load JS Deferred" is not limited to external `<script src>`. It rewrites inline blocks into `<script src="data:text/javascript;base64,…" defer>`. `defer` means "after HTML parsing", so a script deliberately placed immediately after the element it manipulates no longer runs before that element paints.
**Fix:** Opt the script out. Add `data-cfasync="false"` alongside on any site on — or heading to — Cloudflare, since Rocket Loader does the same thing.
```html
<script data-no-optimize="1" data-cfasync="false"> /* stays inline and synchronous */ </script>
```
**Verification — never trust the source, curl the rendered page.** Decode to confirm *which* script you have; a page carries several and `grep -o … | head -1` will hand you the wrong one (the loadCSS polyfill is usually first):
```bash
curl -s "https://example.com/?cb=$RANDOM" | grep -c 'src="data:text/javascript;base64,'
```
Sibling to the Perfmatters entry below — Delay JS and Defer JS each independently break things. Two different plugins, same class of failure: **a JS optimisation silently relocating correct code.**
**First seen:** MBC, 2026-08-25 — a dismissable homepage announcement bar shipped with its dismissal script deferred, so anyone who had dismissed it would have watched it render and disappear on every subsequent visit. Caught only because the served HTML was checked rather than the PHP.

### Moving a hybrid build to an OpenLiteSpeed box — `.htaccess` access controls don't carry; file mode is the control, and `setfacl` silently re-widens it
**Symptom / When:** A site developed on an nginx→Apache hybrid box goes live on an **OpenLiteSpeed** box — even though the RunCloud API reports "hybrid" for both. The build's protections include Apache `.htaccess` directives: a Cloudflare-only origin lock (`<RequireAny>` + `Require ip <CF ranges>`, which only Apache enforces on the hybrid stack) and deny blocks on `/docs/`, `CLAUDE.md` and the like.
**Why:** OLS reads `.htaccess` for rewrites. ⚠️ **UNVERIFIED:** that it does **not** enforce Apache `Require` authorization there was stated during cutover planning but never canary-tested. If true, both controls silently stop protecting anything, and copying the dev `.htaccess` over wholesale carries dead rules that look live. Test it with a `.php` canary behind a `Require all denied` (a static canary can mislead — see the static-file entry under RunCloud) before relying on, or writing off, any `.htaccess` access rule on OLS. What **is** proven: file mode locks project files on OLS.
**Fix:** Treat access controls as re-implementation work on the OLS box, not a copy. For project docs, **file mode is the control** — dirs `700`, files `600` — then curl every sensitive path cache-busted and expect 403/404. ⚠️ **`setfacl -m g:users-rc:---` after a `chmod 600` re-widens the ACL mask** (`getfacl` showed `group::r-x`; mode read back as 650/750), so order matters:
```bash
setfacl …                        # any ACL change first
chmod -R go-rwx CLAUDE.md docs assets .claude
getfacl -R docs | grep effective # expect #effective:---
```
Any file added later must be locked the same way; the mode is the only proven control. An origin lock needs an OLS-native or Cloudflare-side mechanism, proved with a `.php` canary direct to the origin IP. **Also: don't carry the dev `.claude/settings.local.json` to production** — a dev allowlist (it held `Bash(cd *)`) outlives the move and pre-approves commands that the live-site gate exists to stop.
**First seen:** WCDP, 2026-09-30 — project docs (`CLAUDE.md`, `docs/`, `assets/`, `mockups/`, `.claude/`) copied into the OLS web root at 700/600 → `/CLAUDE.md` 403, every other path 404 (cache-busted); the ACL mask re-widening was caught by `getfacl` after the `users-rc` `setfacl`.

### LiteSpeed Cache needs a daily purge when page content is computed from today's date
**Symptom / When:** A page cache with a long TTL (LSCache's default is 7 days) in front of anything that changes at midnight with no post save: "upcoming" event lists, a "this event has passed" note, an election cycle flipping from live to concluded. The cached page keeps showing yesterday until something else purges it.
**Why:** LSCache purges on post saves (plus the ACF options-page gap in `03`). A date rollover fires no hook.
**Fix:** A daily cron in the core plugin calling `do_action( 'litespeed_purge_all' )` just after midnight site time (`new DateTimeImmutable( 'tomorrow 00:05', wp_timezone() )`). On a site with `DISABLE_WP_CRON` it fires on the next crontab tick. Verify the event reschedules (`wp cron event list --hook=<hook>`: next run tomorrow, not overdue). On 7.9.3 the fresh-install defaults were already safe for OLS (ESI, guest mode, crawler, every `optm-*`, image optimization and CDN all off); only form/login exclusions, `cache-rest` off and `purge-upgrade` on were changed.
**First seen:** WCDP, 2026-11-16.


## Performance

### ShortPixel on Bricks behind Cloudflare: use `deliverWebp=1` (Global `<picture>`) and leave SPIO's own CDN off
**Symptom / When:** WebP/AVIF generate but aren't delivered to Bricks-rendered images, or images get mis-cached at the CF edge.
**Why:** Three interacting facts. The `.htaccess`/Accept-header delivery mode relies on `Vary`, which Cloudflare mis-caches. Bricks renders images **outside `the_content`**, so the WP-hooks mode misses them entirely. And SPIO's own CDN (`useCDN`) rewrites image URLs off the CF zone — redundant, and it loses edge caching + WAF.
**Fix:** `spio_settings`: `deliverWebp=1` (Altered/**Global** output-buffer → rewrites the whole page to `<picture>`), `createWebp/createAvif=1`, `useCDN=false`. Verify: the page emits `<picture>` with `image/avif` + `image/webp` sources, and image URLs stay on-domain (CF edge-caches them, MISS→HIT).
**First seen:** TAB, 2026-06-28 — Global picture-rewrite was the only mode that both caught Bricks images and stayed CF-safe.
⚠️ **Side effect of that mode on Bricks: cover-fill images shrink inside flex frames (MMHN, 2026-10-01).** Right after switching to `deliverWebp=1`, card media show a thin strip of image in a tall box, split-section photos stop short, a hero `<picture>` measures 0px. Page heights barely change (the frames keep their aspect-ratio/height), so a full-page screenshot diff misses it. Two layers: (1) SPIO wraps each `<img>` in an inline `<picture>`; every Bricks image is the flex/grid item of its frame (ACSS makes `.brxe-block` a flex column), so the wrapper becomes the item and the img's `height:100%`/stretch stops resolving against the frame. (2) `picture{display:contents}` alone is half the fix: on this stack `<source>` computes to `display:block` (cause unidentified), so with the wrapper transparent each `<source>` becomes a flex item and takes one `--content-gap`. The tell is exact arithmetic: the img is short by one gap per `<source>`. **Fix, site-wide in the child theme** (filemtime-versioned so Cloudflare picks it up): `picture { display: contents; } picture > source { display: none; }`. Source selection doesn't depend on display, so delivery is unaffected. Never scope it to a component (SPIO wraps every image), and grep child CSS, `bricks_global_classes` and `_bricks_*` meta for `> img` child-combinator selectors first. **Verify** against a no-`<picture>` baseline in the same browser: Playwright `page.route()` strips `<source>`/`<picture>` from the HTML, then diff each img's height against its frame; any shortfall that isn't a sibling (caption, label) is the bug.

### Perfmatters RUCSS (Remove Unused CSS, async) regresses LCP on an already-lean Bricks site
**Symptom / When:** Enabling "Remove Unused CSS" (async) makes mobile LCP **worse** on most templates, even though TTFB and CLS are fine. **Second, distinct symptom:** freshly-built sections whose classes are present in the HTML render **unstyled**, or the page paints and then visibly reflows (FOUC / layout jump) on load.
**Why:** Async inlines the used-CSS then loads full stylesheets asynchronously. On a lean site (small render-blocking CSS, fast TTFB) the async full-CSS lands **after** first paint and pushes the LCP element's final styling later — you're paying async's cost without having the problem it solves. It also **strips classes injected at runtime by JS**.
**Why (the stale-snapshot variant):** Separately from the async timing cost, Perfmatters stores **template-level** Used-CSS snapshots (`wp-content/cache/perfmatters/<site>/css/{front,service,…}.used.css`), inlines one per template, and strips `href` off the real sheets in favour of `data-pmdelayedstyle`. **Those snapshots are not invalidated when Bricks regenerates its CSS**, so after any build they drift behind the markup. With Stylesheet Behavior on *Delay*, the foundational sheets then don't load until user interaction — a stale snapshot paints first and the real CSS arrives late, which is the FOUC.
**Fix:** On a lean Bricks+ACSS site RUCSS usually isn't worth it — measure per template and revert if net-negative. Keep `minify_css/js` regardless (safe win). If you do keep RUCSS, exclude: **any CSS whose classes are added at runtime** (scroll-reveal/animation stylesheets — otherwise elements stay permanently hidden), form CSS, and the conversion pages. On a Bricks site specifically, also clear the snapshots after **every** build (`rm -f wp-content/cache/perfmatters/<site>/css/*.css` — the file delete is the reliable clear; a missing file falls back to full render-blocking CSS, which is correct-but-slower rather than broken), set Stylesheet Behavior to **async** rather than Delay, and purge the HTML caches, since the snapshot is baked into cached pages.
**Diagnostic note:** `data-pmdelayedstyle` still appears ~2× in the HTML with RUCSS **off** — that is the Perfmatters loader JS referencing the attribute, not real delayed sheets. Count elements (`grep -oiE "<link[^>]*data-pmdelayedstyle[^>]*>"`), not raw string occurrences, or you will "find" a problem that isn't there.
**Addendum (ETS, 2026-11-10) — clear by CLI, and always after a framework swap.** `wp perfmatters clear-used-css` and `wp perfmatters clear-minified-css` exist (Perfmatters 2.6.x; `wp help perfmatters` lists the rest), then purge the page cache. Removing or replacing a CSS framework (ACSS → bricks-native) is the worst case for stale snapshots: the inlined used-CSS still carries the old framework's rules while its sheets are gone. Clear after **every** CSS-affecting write in the session, not once at the end; each regenerated snapshot is built from whatever CSS was live at the first request.
**First seen:** TAB, 2026-06-28 — RUCSS regressed LCP on 3 of 4 templates (1.8→3.4s, 2.9→4.8s); reverted, kept minify. · **JBM, 2026-06-08 → 2026-06-19** — the stale-snapshot variant: missing CSS on a newly built template, then FOUC from snapshots nine days behind the Bricks builds. Disabled rather than managed; PSI afterwards 98 mobile / 100 desktop, CLS 0.

### PSI lab (mobile) is unreliable under load — confirm with desktop + objective metrics + an A/B before "fixing" a regression
**Symptom / When:** PSI mobile shows a large perf/LCP regression (88→69, LCP 5–6s) with "Something went wrong" errors and big run-to-run swings — while objective signals say the site is fast (TTFB ~40ms, LCP images 0ms, all assets 200, CLS ~0).
**Why:** PSI's 4× mobile CPU throttle plus transient infra issues produce inflated, noisy LCP that resource timing doesn't corroborate. Easy to misdiagnose and then "fix" something that was never broken — the fix is the risk here, not the symptom.
**Fix:** Cross-check with **desktop** PSI (low throttle) + objective metrics, and run an **A/B** (toggle the suspected cause) before acting. Desktop green + A/B doesn't move LCP ⇒ lab noise → trust **CrUX field data** (GSC, ~28 days).
**First seen:** TAB, 2026-06-28 — a post-cache mobile read tanked to ~70/LCP 5–6s; desktop was 96/99 (LCP <1.5s) and an animations on/off A/B left LCP unchanged, confirming a lab artifact.
⚠️ **Addendum (MMHN, 2026-10-02) — a page cache will NOT move PSI mobile, and two PSI habits make A/Bs lie.** (1) Mobile PSI is *simulated* throttling: Lighthouse loads the page fast, then models a slow phone. Its `server-response-time` read 30–50 ms both cached and uncached, while the real document request took 1.36–1.46 s uncached vs 0.23–0.46 s cached — the model simply doesn't charge most origin wait. So a ~1 s real TTFB win showed **zero** score change (3-sample medians within ±3 on 7 pages). Judge a page cache by TTFB and worker capacity, not PSI; the PSI levers are render-blocking CSS and LCP *element render delay* (read `lcp-breakdown-insight` / `server-response-time` in the JSON to see which phase dominates). (2) **PSI reuses its result for an identical URL for a while** — back-to-back runs returned byte-identical numbers, so "n=3" of the same URL is n=1. Give every sample a unique URL. (3) To A/B a page cache, use a parameter the cache **ignores** for the cached arm (`?utm_source=<unique>` → still HIT on RunCache) and one it **doesn't** for the bypass arm (`?cb=<unique>` → BYPASS).
**Addendum (MMHN, 2026-10-03/05) — PSI is too noisy to score a small change; measure locally and know the floor.** The same product URL scored 72–93 within minutes on the PSI API. A local Lighthouse meter (full Chromium, 5-run medians; see the next entry) had a measured noise floor of about **±7 score and ±0.5 s FCP** on a page the change didn't touch. Anything smaller than that needs a same-session on/off A/B at 8+ runs. Example: a 10.5 KB inlined extract replacing a 111 KB render-blocking Woo layer sheet on non-store pages was pixel-identical and functionally clean, and measured +4 / +0 with overlapping ranges, so it was reverted rather than kept for a gain nobody could show.

### Lighthouse under `chrome-headless-shell` delays first paint ~1.7 s — measure with full Chromium `--headless=new`
**Symptom / When:** Local Lighthouse runs show LCP ~7 s with "render delay" at ~80%, and render-blocking savings of 0 ms. The observed (unthrottled) trace has `observedLoad` ≈ 0.8 s but `observedFirstContentfulPaint` ≈ 2.5 s, a paint gap no real browser shows.
**Why:** Playwright's `chrome-headless-shell` is the old headless mode and schedules frames lazily. Lantern models the late paint as real render delay, which hides the actual bottleneck (render-blocking CSS) behind a fake one.
**Fix:** Run Playwright's full Chromium build (`<pw-browsers>/chromium-<rev>/chrome-linux64/chrome`) with `--headless=new`. On a rootless RunCloud box it needs a few more libs than the shell; see the next entry. Keep Lighthouse and the browsers outside the webroot. Result: observed FCP 0.55 s, simulated LCP about 1.6 s lower, and 25 render-blocking sheets reported at 0.2–1.1 s each. Score with medians (see the noise-floor addendum above).
**First seen:** MMHN, 2026-10-05 — building a local meter to replace PSI.

### Headless Chrome on a RunCloud box without root — extract the missing libs from `.deb`s
**Symptom / When:** Playwright's Chromium or `chrome-headless-shell` dies at launch with `error while loading shared libraries: libatk-1.0.so.0`, and `playwright install-deps` needs root. RunCloud sessions run as `runcloud`, with no sudo.
**Why:** A fresh RunCloud Ubuntu box has no desktop/X libs. `chrome-headless-shell` needs about ten; full Chromium needs a few more.
**Fix:** `apt-get download` works without root. `ldd <browser binary> | grep 'not found'` lists what's missing. On Ubuntu 24.04, for `chrome-headless-shell`: `libatk1.0-0t64 libatk-bridge2.0-0t64 libxcomposite1 libxdamage1 libxfixes3 libxrandr2 libasound2t64 libatspi2.0-0t64 libxrender1 libxi6`; full Chromium also needs `libcups2t64 libcairo2 libpango-1.0-0` plus their deps. `dpkg-deb -x` each into `<tooldir>/pw-libs/root`, then launch with `executablePath: <browser binary>` and `env: {LD_LIBRARY_PATH: '<tooldir>/pw-libs/root/usr/lib/x86_64-linux-gnu'}`. Re-run `ldd` until it reports 0 missing. Keep `pw-libs/` (like `node_modules`) out of migration packages and out of the webroot. **The same browser drives the Bricks builder** for golden-rule checks with no person at the keyboard (ETS, 2026-11-10: Chromium 1148, 13 debs plus 8 transitive libs over three `ldd` rounds); method and the session-cookie recipe in `02` → "Verifying a CLI-written tree".
**First seen:** MMHN, 2026-10-01 — the PageSpeed Insights API was unusable that day (keyless daily quota exhausted, and the service account's GCP project didn't have the API enabled), so local headless was the only before/after instrument. Full-Chromium libs added 2026-10-05.

### Perfmatters — a list option written as a STRING via CLI = sitewide 500s, with the full page body
**Symptom / When:** Pages return HTTP 500 but render the **complete** page body (right down to `</html>`). Only *some* pages 500 — those where Remove Unused CSS needs to regenerate — so pages with a warm RUCSS cache still return 200 and the breakage **spreads gradually** as caches expire. Nothing in the nginx error log.
**Why:** Perfmatters processes the page in an **output-buffer callback at `shutdown`** (`Buffer::process` → `CSS::optimize`). Its list-type options (`rucss_excluded_selectors`, `rucss_excluded_stylesheets`, …) are **arrays** — the settings UI explodes textarea input into arrays on save. Setting one to a plain string via `wp option patch` / `wp eval` makes `array_merge($defaults, $string)` throw a TypeError *inside the ob callback*: the buffered HTML has already been generated (so the full page ships) but headers haven't been sent (so PHP sets 500). **Wrong status + right body = the fatal-in-ob-callback signature.**
**Fix:** Re-save the option as an array, then opcache reset + cache purge:
```php
$o = get_option( 'perfmatters_options' );
$o['assets']['rucss_excluded_selectors'] = [ '.brx-a11y-hidden' ];
update_option( 'perfmatters_options', $o );
```
**Diagnosis playbook — full body + 500 (generalizes to ANY ob-callback fatal):**
1. Hook the `status_header` filter — if it never fires, the 500 isn't being set via WP.
2. Log `http_response_code()` at hooks through `shutdown` (priority `PHP_INT_MIN` and `PHP_INT_MAX`) — if the `PHP_INT_MAX` checkpoint never logs, a fatal occurred during `shutdown`.
3. `ini_set('log_errors','1'); ini_set('error_log', WP_CONTENT_DIR.'/trace.log');` in a temporary mu-plugin gated by a query arg — captures the fatal FPM otherwise swallows.
4. Remember opcache (`validate_timestamps=0`) — reset it before each retest, or you're testing stale code. See `04`.
**General rule:** when writing any plugin option from CLI, **read it first and preserve its shape.** A string where an array is expected is a silent, delayed, sitewide outage.
**First seen:** NLTA, 2026-07-06 — `rucss_excluded_selectors` saved as a bare string; every single-post page 500'd for ~35 min (Googlebot included) while cached pages masked it.

### Perfmatters — Delay JS *and* Defer JS EACH independently kill the WP media modal
**Symptom / When:** On any front-end page with a WP uploader (an `acf_form()` image/gallery field), "Add Image" buttons and drag-drop do nothing. Console shows two distinct failure modes: `media-views` crashing on a missing `wp.i18n`, and `acf is not defined` / `tinymce is not defined` from inline scripts.
**Why:** Two separate ordering breaks in one dependency chain — **fixing one is not enough:**
1. **Delay JS** with `/wp-includes/js/dist/` in its inclusions holds `wp-i18n`/`wp-hooks` until user interaction, but deferred `media-views.js` needs `wp.i18n` at DOM-ready → throws, and `wp.media` never initializes.
2. **Defer JS** defers the external `acf-input.min.js` / `editor.min.js` / TinyMCE files while their **inline companion scripts** (`acf.data = …`, `*-js-after` bootstraps) still run immediately → `acf`/`tinymce` undefined; the modal later dies in `acf.getMimeType` because `acf.data`'s mime map never loaded.
**Diagnosis:** grep the page HTML for `pmdelayedscript` vs `defer` on `dist/i18n`, `acf-input`, `media-views`.
**Fix — disable both, per page, from the site plugin (keeps the optimizations sitewide):**
```php
$off = fn( $on ) => is_page( 'submit-form-slug' ) ? false : $on;
add_filter( 'perfmatters_delay_js', $off );
add_filter( 'perfmatters_defer_js', $off );
```
**First seen:** NLTA, 2026-07-06 — a front-end submission form's Add Image was dead; the same config already carried a `ws-form` delay exclusion for the same failure class.
**Extended (MMHN, 2026-10-02) — mechanism 2 hits any page that loads `@wordpress` packages, not just the media modal.** Product pages threw `wp is not defined`, `_ is not defined`, `Cannot read properties of undefined (reading 'debounce')` (10 errors per page) once Stripe's product-page express buttons were on; cart/checkout were clean. Defer had been added to `lodash`, `wp-hooks`, `wp-i18n`, `wp-api-fetch`, `wp-data`, `underscore`, while their inline companions (`lodash-js-after`, `wp-i18n-js-after`, `wp-api-fetch-js-after`, `wp-data-js-after`) ran at parse time. **Prefer not loading the packages there**: Stripe express buttons on cart + checkout only (`express_checkout_button_locations` = `[cart, checkout]`). If a page genuinely needs them, add those handles' files to the Perfmatters defer exclusions and accept the render-blocking cost on those pages only. Trace with a Playwright `pageerror` listener per page; the stack names the consumer.

### ShortPixel — settings set from CLI are reverted by a settings tab opened earlier, and a bulk run then uses the stale values
**Symptom / When:** You set `spio_settings` from WP-CLI and verify them, then someone saves the ShortPixel settings page (or the save
fires on the way to the bulk screen) from a tab loaded **before** your change. Every field on that form goes back to what the tab held.
On Nativity that was ShortPixel's defaults: `deliverWebp` 0 (no `<picture>`, so no AVIF delivered), `resizeImages` off, `resizeType` outer,
and **`optimizePdfs` on**. The bulk run that followed compressed all 46 PDFs (342 → 96 MB) when PDF optimization was meant to be off.
**Fix:** reload the settings page before saving it, and re-read `spio_settings` right before starting a bulk run. Set values through the model:
`$s = wpSPIO()->settings(); $s->deliverWebp = 1;` (magic setters persist on shutdown; `save()` is protected and fatals from `wp eval`).
**Values:** `deliverWebp` 1 = Global `<picture>` (output buffer), 2 = WP-hooks `<picture>`, 3 = `.htaccess`. `resizeType` `inner` = Contain
(both sides within the box, the usual "max 1920"), `outer` = Cover. Heartbeat-style `max` values aren't involved here.
**First seen:** Nativity, 2026-11-21 (6.6.2). The PDFs turned out fine on review, and Michael kept PDF optimization on by choice.
**Extended (WCDP, 2026-11-16, 6.5.6) — two more silent no-ops from WP-CLI, switching `deliverWebp` 3 → 2.** (1) Changing `deliverWebp` away from 3 does **not** remove the `.htaccess` rewrite rules by itself; until they're gone, images still vary by `Accept` with no `Vary` header, which a CDN must not cache. (2) `\ShortPixel\Helper\UtilHelper::alterHtaccess( false, false )`, the call that removes them, **returns silently under WP-CLI** when `insert_with_markers()` isn't loaded (it logs a warning to SPIO's own log and exits). `require_once ABSPATH . 'wp-admin/includes/misc.php';` and `file.php` first, then grep the three `.htaccess` files (root, `wp-content/`, `uploads/`) for the emptied `ShortPixelWebp` block. Because settings persist on shutdown, read `spio_settings` back in a second command, not the same `wp eval`.

### ShortPixel — WebP/AVIF images don't render in Outlook desktop, and there's no JPEG to fall back to
**Symptom / When:** Images are blank or broken boxes in Outlook desktop (Windows) email, but fine in Gmail and Apple Mail. Site media is served as `.webp` / `.avif`.
**Why:** Outlook desktop uses the Word rendering engine, which can't display WebP/AVIF. Worse, ShortPixel's CDN delivery (`spcdn.shortpixel.ai/spio/…,to_auto,s_webp:avif/…`) serves WebP **even to clients that never send `Accept: image/webp`** when the origin file is itself `.webp` + `to_auto` — there is no JPEG fallback. ShortPixel only optimizes *toward* next-gen formats; `to_jpg` against a webp origin just 307-redirects back to the webp. **So no JPEG exists anywhere to link to.**
**Fix:** Transcode to JPEG server-side and serve it directly:
1. GD (`imagecreatefromwebp()` → flatten onto white → `imagejpeg()`), cached under `uploads/<prefix>-email/`, regenerated only when the source is newer. (Check `function_exists('imagecreatefromwebp')` — Imagick was absent on this box; GD had WebP read support.)
2. **Exclude that cache path from ShortPixel** so it can't re-optimize and flip it back: append to `wpSPIO()->settings()->excludePatterns` → `['type'=>'path','value'=>'<prefix>-email','apply'=>'all','validated'=>true]`.
3. Safety net: filter the campaign content late (priority 999) to strip any `spcdn.shortpixel.ai/spio/<dir>/` wrapper off the JPEG URLs, so a CDN rewrite can't undo the fix.
**Verify:** `curl -s -o /dev/null -D - -H "Accept: image/png,image/*;q=0.8" "<url>" | grep -i content-type` — must return `image/jpeg`, not `image/webp`.
**First seen:** NLTA, 2026-06-16 — roster images in an email campaign broke in Outlook.
**See also** the ShortPixel entry at the top of this section — leaving SPIO's own CDN off (in favour of `deliverWebp=1`) sidesteps the no-JPEG-fallback problem at source.

### Perfmatters "delay ALL" JS kills front-end AJAX forms — and a *partial* exclusion breaks them harder than none
**Symptom / When:** A contact form's submit button does **nothing** — no entry, no error, no confirmation, no console message that names the cause. Or: "Turnstile verification failed" on a genuine submission. Or: CSP console warnings from the CAPTCHA origin. The form looks completely alive.
**Why:** Delay JavaScript set to "delay all" (`perfmatters_options[assets][delay_js_behavior] = all`) defers every script until first user interaction. Three failure modes stack, and the middle one is the trap:
1. **CAPTCHA delayed.** The widget is rendered by JS (the container div carries no `data-sitekey`), so neither the vendor `api.js` nor the form's render call run before interaction → no token exists at submit → "verification failed".
2. **Partial exclusion is worse than none.** Excluding the *dependent* (the form's submission script, its localised vars object) from delay while leaving its *dependency* (`jquery`) delayed makes the submission script execute on DOMContentLoaded **before jQuery is defined** → uncaught error → the submit handler never binds → **total silence**. A half-done fix converts a visible CAPTCHA error into an invisible dead form.
3. **CSP blocks the widget.** The CAPTCHA origin missing from `script-src` blocks `api.js`; with no `frame-src` entry the widget iframe falls back to `default-src 'self'` and is blocked too. Two console warnings = those two directives.
**Fix:** Exclude the **entire** form stack from delay-JS as one unit — jQuery, the form submission script, the localised vars object, and the CAPTCHA origin. Add the CAPTCHA origin to CSP `script-src` **and** `frame-src`. Both the CSP header and the delay-rewritten HTML are cached, so purge page cache **then** CDN, in that order, or the CDN re-caches the stale copy.
**Verify:**
- `curl -s <url> | grep -oE '<script[^>]*(jquery|<form-script>|<captcha-origin>)[^>]*>'` — none should carry `type="pmdelayedscript"`.
- Real submit in a **fresh incognito window** — an open tab caches the broken JS and keeps failing after the fix.
**Related:** the entry above covers Delay JS and Defer JS killing the WP media modal. Same plugin, same class of failure, different victim and a different exclusion set. **Whenever delay-JS is on, enumerate the dependency chain of anything interactive and exclude it whole.**
**First seen:** JBM, 2026-06-24 — a contact form silently dropping submissions, found while wiring conversion tracking. Root cause was jQuery still delayed while the form's own scripts had been excluded.
**Extended (MMHN, 2026-10-01) — at site scale on Bricks + BricksExtras, delay-all is a net loss even when it works.** With jQuery, `bricks.min.js`/`bricksData`, BricksExtras `frontend.min.js` and each element script excluded, the burger/off-canvas, Pro Sliders, Pro Accordions, WS Form and a plain `?add-to-cart=` link's cart count all went dead, with `Cannot read properties of undefined (reading 'Instances')` on every page: an inline or localized dependency was still delayed, the partial-exclusion trap above. Separately, delay-all **slowed FCP and LCP** against defer-only on all 7 measured templates (FCP 2.1–2.4 s → 2.5–2.8 s) while halving an already-moderate TBT. On such a site stop at **defer JS (incl. jQuery) + minify + lazy-load**, and delay only named, dependency-free scripts (Woo `sourcebuster`/`order-attribution`). Measure each tier with a throttled lab **and** a functional check in which **the click is the page's first interaction**: a scroll beforehand loads everything delayed and hides the bug. (Tier C failed 7/13 checks; tier B passed 13/13 and was fastest.)

### A hidden image early in the header (mega-menu panel, off-canvas) takes the hero's `fetchpriority="high"` and a Perfmatters leading-eager slot, on every page
**Symptom / When:** Mobile PSI drops sharply site-wide on the day a mega menu, off-canvas or any header panel with an image ships. In the PSI network list a menu image is fetched at **High** priority right after the CSS, and the real hero is fetched later or lazy-loaded. Nothing looks wrong on screen. If only one page type is being measured, it reads as a regression on that page and gets blamed on whatever else changed there.
**Why:** A Bricks mega-menu template (or BricksExtras off-canvas/slide-menu content) renders **inside `#brx-header`, hidden**, so its image is the **first `<img>` in the DOM** on every page. Two things key on DOM order. (1) WordPress core's loading optimisation gives the first sizeable image `fetchpriority="high"` and marks that flag as spent, so the real hero gets nothing. (2) Perfmatters' **Exclude Leading Images** counts by DOM order, so the panel image (twice, if a mobile slide menu renders the same template) takes eager slots and strips its own lazy attribute. Image-format plugins that rewrite to `<picture>` may also skip it, so it ships as the original PNG/JPG.
**Fix:**
1. On the panel's image element set Bricks' own `loading: 'lazy'` (builder control, or the `bricks/element/settings` filter if the element is fed from code). An explicit `lazy` tells core the image is off-screen, so it gets no fetchpriority and the flag passes to the next image, the real hero.
2. Keep it out of Perfmatters' eager count:
```php
add_filter( 'perfmatters_leading_image_exclusions', function ( $exclusions ) {
	$exclusions[] = 'shop-menu__feature-image'; // any string in the <img> tag
	return $exclusions;
} );
```
Matching images skip the count and are lazy-loaded normally.
**Verify:** for each page type, list the first six `<img>` tags: the hero must carry `fetchpriority="high"` and both panel copies must be lazy (`perfmatters-lazy` / `data-src`). Then, headlessly, open the menu and confirm the panel image loads (`complete` + `naturalWidth > 0`). Perfmatters' observer catches the reveal. Score the change with a stable meter, not single PSI runs (see the PSI entries above).
**Same flag, different route: `wp_get_attachment_image()` called early (e.g. in `wp_head` for a preload, OG or schema image) spends it too.** Core hands `fetchpriority="high"` to the first sufficiently large image it generates on a request, once (`wp_high_priority_element_flag`, via `wp_get_loading_optimization_attributes()`), so an image built in `<head>` is "first". The knock-on with Perfmatters lazy-load is worse than a lost attribute: Perfmatters exempts `fetchpriority="high"` images from lazy-loading, but its leading-image count does **not** protect a `<picture>`'s `<source>`s, so once the attribute is gone they become `data-srcset` and are never restored, and the browser silently falls back to the `<img>`'s JPG/PNG (MMHN About: a 61 KB JPG instead of a 33 KB AVIF, nothing visibly wrong). **Fix:** in early hooks build what you need from `wp_get_attachment_image_srcset()` / `wp_get_attachment_image_sizes()` / `wp_get_attachment_image_url()`, which don't touch the loading-optimization state; never call `wp_get_attachment_image()` there. **Verify** the hero carries `fetchpriority="high"` and its `<source>`s a real `srcset`, not `data-srcset`; a check that accepts `(data-)?srcset` passes this bug. **Same flag, no header involved: a page whose hero isn't an `<img>`** (inline SVG, CSS background, text) promotes the first `<img>` in document order, however far down the page, such as a photo band five sections in (Clemente, 2026-08-24). Set `loading: 'lazy'` on below-fold image elements deliberately on such pages, and `eager` on an `<img>` hero. The converse: when **every** candidate is lazy, core promotes nothing and the page ships no `fetchpriority` at all. That's correct when the LCP isn't an `<img>`, and a defect only when it is; it can appear as a side effect of unrelated work (deleting the section that held the only eager image, Clemente 2026-08-26). Check the count, not just the target: `curl -sk "<url>?cb=$RANDOM" | grep -o 'fetchpriority' | wc -l`. **Also:** a responsive LCP preload gained nothing on a page whose HTML is output-buffered by Perfmatters/ShortPixel. The HTML lands in one chunk, the preload scanner already finds the hero `<img>` immediately, and PSI's "resource load delay" is server generation time, not discovery. Check whether the HTML streams before reaching for preloads.
**First seen:** MMHN, 2026-10-03 — Shop mega menu shipped 10-02. Product-page mobile PSI fell 91 → ~69 and was first blamed entirely on Stripe's `js.stripe.com`, which landed the same day. Removing Stripe recovered a few points; the header image was the site-wide cause. **MMHN, 2026-10-01** — the `wp_head` route, from an LCP-preload attempt (since removed), caught by a one-fetch-per-viewport network check. · **Clemente, 2026-08-24 / 08-26** — the no-`<img>`-hero route and the all-lazy zero-hint case, on two pages of one build.

### Stripe gateway loads `js.stripe.com` on every product page even with product-page express pay OFF
**Symptom / When:** Product pages carry `<script id="stripe-js" src="https://js.stripe.com/…">` although `express_checkout_button_locations` is `[cart, checkout]`; mobile PSI drops on product singles only.
**Why:** `WC_Stripe_Helper::should_load_scripts_on_product_page()` returns true when the express-checkout locations include `product`, and otherwise falls through to the filter **`wc_stripe_load_scripts_on_product_page_when_prbs_disabled`**, which defaults to **true** (plugin 11.0.0). Cart has a twin (`wc_stripe_load_scripts_on_cart_page_when_prbs_disabled`).
**Fix:** `add_filter( 'wc_stripe_load_scripts_on_product_page_when_prbs_disabled', '__return_false' );` from the core plugin. Safe when no product-page Stripe UI is used (no express buttons, no BNPL messaging). Re-enabling product-page express pay in the Stripe settings bypasses the filter automatically.
**First seen:** MMHN, 2026-10-03 — the product-page PSI drop the day Stripe test mode went on (see the entry above for the larger, site-wide cause found the same day).

## Backups (Duplicator Pro)

### Retention is per *storage*, not per schedule — one shared storage lets the daily backup delete your fulls
**Symptom / When:** Weekly and monthly full backups disappear from remote storage days after they were written, with no failure signal anywhere. Every log reads healthy: upload completed, `last_run_status: 0`, `failedUploads: []`.
**Why:** `max_packages` is a property of the **storage entity**, not of the schedule. Point a daily database backup, a weekly full and a monthly full at one storage and all three share a single retention counter over a single folder — so every daily run's purge trims the **combined** pool oldest-first and deletes the fulls. The per-run log line under-reads badly: `Num packages deleted 2` means two *files* (archive + installer), i.e. **one backup**, so it looks like routine trimming. The tell is a `backup_delete` for a *full* logged inside a **database-only** run.
**Fix:** One storage entity per schedule, each with its own subfolder and its own `max_packages`. Nesting sibling subfolders under a shared site prefix is safe — the purge lists with `Delimiter: '/'` and drops `CommonPrefixes`, so it is strictly one level deep. **Do not park one storage at the parent of the others:** that works today only because of the delimiter, and it is one upstream change away from a daily purge that reaches into the weekly and monthly folders. `max_packages` counts archives, not files, sorted oldest-first by the date embedded in the filename.
**Also worth setting:** failure-only alerting makes a **stopped** schedule indistinguishable from a healthy one. Enable the periodic email summary as a positive heartbeat — a schedule that silently reverted to inactive after a reconfiguration is otherwise invisible.
**First seen:** JBM, 2026-07-30 — a backup audit found the weekly full had been deleted by that morning's database-only daily run, evidenced by a `backup_delete` for the previous Tuesday's archive inside the daily run's log. The single-storage setup had been retaining ~5 mixed backups in total.

### Deleting a storage entity deletes its remote backups too — and the UI keeps listing them
**Symptom / When:** Offsite history is empty immediately after a storage reshuffle. Existing backup records lose their remote flag and their `updated_at` all change to the same second — while the Backups screen still lists the backups as though they exist.
**Why:** Removing the storage removes the remote copies with it, logged as `storage_delete` / `Storage deleted: <name> (<type>) — N package(s) affected`. The **local records survive**, so the UI is not evidence that the archives do.
**Fix:** Take a manual backup into the **new** storage and confirm the object exists **in the bucket** before deleting the old storage entity — otherwise there is a window with no offsite restore point at all. Verify with a bucket listing, never the plugin UI.
**First seen:** JBM, 2026-07-30 — three remaining offsite backups were destroyed along with the old storage entity during a rebuild, leaving exactly one archive (that day's manual full) offsite.

### Duplicator Pro leaves the installer log and BOTH wp-config copies in the web root — the log is publicly readable
**Symptom / When:** After a Duplicator migration the site works and looks clean, but `wp-content/duplicator-backups/installer/` is still there. `dup-installer-log__*.txt` serves **HTTP 200** to anyone, and next to it sit `installer_host_wpconfig` (the *destination* server's live DB credentials) and `source_site_wpconfig` (the source install's credentials and all eight salts).
**Why:** Duplicator writes an `orig_files/` directory holding the pre-install configs plus a verbose install log, and does not remove them. The log obscures passwords but still leaks the DB name, the full server paths, and the source machine's directory tree. The wp-config copies are protected only by a `Deny from All` `.htaccess` in that folder — which works where Apache serves those paths (on a hybrid RunCloud webapp it is honoured for these extensions — see the static-file entry under RunCloud) and is one stack change from not working. That is a property of the stack, not of Duplicator.
**Worse than the log: the wizard itself.** Where the package extracted an installer `index.php` (e.g. `wp-content/duplicator-backups/installer/index.php`), it can still return `200` weeks later. It is a self-contained setup wizard that can re-run the site-creation flow against whatever database it finds, which after a completed migration is the live one. Duplicator's own docs say to delete it immediately. Check `wp-content/duplicator-backups/` itself too: a directory request answering `200` means the backups folder is listable.
**Fix:** After any Duplicator install, move the whole `installer/` directory out of the web root (`~/backups/…`, mode 700) rather than trusting the deny. Then sweep for the rest of the residue: a stale `building_lock_*.tmp` can block later builds, and `wp-content/upgrade-temp-backup/` is often left behind. Verify with `curl`, not `ls` — the point is what is reachable.
**Also check `WP_ENVIRONMENT_TYPE`.** A Local-blueprinted install arrives carrying `'local'`, which survives the migration and makes `wp_get_environment_type()` lie to every plugin that branches on it.
**Check `WP_ENVIRONMENT_TYPE` on any existing site, not only at cutover.**
**First seen:** WCDP, 2026-08-11 — the log was serving 200 at 44 KB on a fresh dev migration; found by sweeping the web root rather than by anything failing. **Extended THM, 2026-08-29** — a production domain deployed by Duplicator 18 days earlier still served the installer wizard at 200, with the backups directory listable. Found while answering an unrelated question; one `curl` would have caught it on day one. · **Extended:** MFH, 2026-11-04 — a production site found still reading `local`, apparently left by an earlier migration.
**Extended Clemente, 2026-09-08 — scanners are faster than the cleanup, and `.htaccess` can't fix the log.** A scanner (`<scanner IP>`) walked the root installer paths **two minutes** after a restore: `/installer.php` answered 500 (it existed and executed), then `/dup-installer/main.installer.php`, `/installer-backup.php`, `/wp-config.php`. The install log `dup-installer-log__*.txt` served 200 in full. Duplicator's own `Deny from All` sits only in `installer/orig_files/`, which is why the extensionless wp-config copies 403 there, and an added `.htaccess` deny for the log was **inert**: `.txt` is nginx-served on a hybrid webapp (see the static-file entry). So: (1) confirm `installer.php`, `installer-backup.php` and `dup-installer/` are gone from the webroot **first thing after the restore**; (2) move the `installer/` directory out as above, or at minimum delete the `.txt` logs or `chmod o-r` them (the mode bit is what nginx honors); (3) verify anonymously with `?cb=$RANDOM`.

### Duplicator Pro "install into existing site" MERGES — the old docroot's non-WP folders survive untouched
**Symptom / When:** A Duplicator install into a docroot that already held a site completes cleanly and the new site serves. Weeks later you find the previous site's non-WordPress directories (a nested second WP install, a huge media folder, old auth/billing handler dirs) still inside the new docroot, publicly reachable, unmaintained, and counted against disk.
**Why:** Without the installer's "remove all files" mode, Duplicator writes only what's in the package. Anything the package doesn't contain stays where it was, and directory-level leftovers are invisible from wp-admin.
**Fix:** Before installing, inventory the target docroot (`ls -la`, `du -sh */`) and decide per folder: keep, move out of the docroot, or delete. After installing, `find <docroot> -maxdepth 1 ! -newermt <install-date>` lists exactly the survivors. A nested WP install left inside another site's docroot is the worst case: a second, unpatched application on the domain.
**First seen:** THT, 2026-09-14 — the target docroot was a years-old clone of a sibling site (74 GB, including a 67 GB nested WordPress install). The new install merged into it and every old folder survived.

### Duplicator Pro 5.0: schedules stop silently until someone opens wp-admin; settings moved to `DynamicGlobalEntity`
**Symptom / When:** After a 4.x → 5.0.x update (auto-update, WP-CLI, or a bulk update nobody follows into wp-admin), `wp plugin list` shows "version higher than expected" and **scheduled backups stop**, with no error and no email.
**Why:** The 4→5 data migration runs only from `Bootstrap::pluginsLoaded()`, which returns on `!is_admin()`. Until an admin request runs it, `dupli_opt_version` keeps the old value and `initialChecks()` won't start the backup runner (it bails while stored ≠ installed version). The migration also renames `wp-content/backups-dup-pro` → `wp-content/duplicator-backups`; on a hybrid webapp that folder is downloadable (see the static-files entry addendum).
**Fix:** After every Duplicator update, load one wp-admin page per site, then check `wp option get dupli_opt_version` equals `wp plugin get duplicator-pro --field=version` (append `|PRO`). Fleet sweep = that comparison per webapp. **Configuring by code:** engine/SSL/dump settings now live in `DynamicGlobalEntity`, and the same-named props on `GlobalEntity` are stale (set with `$save=false` + `GlobalEntity::save()` → silently nothing). Use the setters with default `$save=true`, read back via getters (`getBuildMode()`, `isMysqldumpEnabled()`, `isSslVerifyEnabled()`). Schedules: `new ScheduleEntity()`, set the public props, `setStartDateTime('HH:MM')` (site-local), `setActive(true)`, invoke the protected `updateCronSchedule()`, `save()`; `insertNewPackage(true)` = Run Now. `wp duplicator build` is local-only, so it can't test a remote storage. Retention is **per storage**: weekly vs monthly with different keep counts need separate storages (separate folders), or the dailies push out the monthlies. Remote-only schedules delete the local copy after upload. On MariaDB 11 point the dump path at **`/usr/bin/mariadb-dump`**, since `mysqldump` prints a deprecation warning on every build.
**Reusing a storage's credentials for an arbitrary upload** (e.g. a large file kept out of the archives): clone the storage entity **in memory** (never save the clone), change `config['storage_folder']`, null `adapter`, and loop `copyToStorage($src, $dst, $offset, $chunk, 0, $extra, $gen)`; it validates the remote size at the end. A separate folder keeps Duplicator's retention from ever touching the file. Rerun after the file changes; skip when the remote size already matches.
**Defaults worth changing:** the stock template includes "other" root files, so tooling, caches and big static assets in the web root all ship in every archive (MMHN: 5.8 GB → 490 MB after exclusions). SSL verification for remote uploads shipped **disabled**.
**First seen:** MMHN, 10/08/2026 — configured by an idempotent `wp eval-file` script that backs up the entity rows first; a 4.66 GB map-tile file copied to remote storage through the cloned-entity route.

### `wp plugin deactivate duplicator-pro` can report success and leave it active — read the status back
**Symptom / When:** WP-CLI prints `Warning: Could not deactivate the 'duplicator-pro' plugin.` and `Success: Deactivated 1 of 1 plugins.`
in the same run, and `wp plugin get duplicator-pro --field=status` still says `active`. A second identical command works.
**Why:** Not traced to a line. It reproduced on two hosts the same day (DreamHost VPS, PHP 8.2; and RunCloud right after a DB import,
where the decrypt of license data was failing for a missing `DUPLICATOR_AUTH_KEY`). The cost is real: a staging copy "deactivated" this
way came back on and **ran the live site's weekly schedule toward the live Backblaze bucket**. It failed only because staging lacked the
auth key.
**Fix:** after any Duplicator deactivate, `wp plugin get duplicator-pro --field=status` and repeat until `inactive`. On a staging copy of a
site with remote schedules, also check that `active_plugins` in the DB has no `duplicator-pro`.
**First seen:** Nativity, 2026-11-21 (both hosts, during cutover).

### OpenLiteSpeed ignores Duplicator's `.htaccess` deny — local archives in `wp-content/duplicator-backups/` are downloadable
**Symptom / When:** Duplicator Pro on an OpenLiteSpeed box. Its backups folder carries a deny `.htaccess` and an `index.php`, so it looks protected.
**Why:** OLS reads `.htaccess` for rewrites only, not access rules (on the hybrid stack nginx serves `.zip` itself, see the addendum in RunCloud; on OLS the deny is never enforced at all). A probe `.zip` in `duplicator-backups/tmp/` served **200**. Remote-only schedules still build the archive locally first.
**Fix:** `chmod -R go-rwx wp-content/duplicator-backups`. The probe and the directory then return 404, and Duplicator (running as the site user) still validates its local storage. The folder's default ACL makes new children `o+r`, which is harmless only while other users can't enter the top directory. After a scheduled run the top directory was seen at **750**, which still blocks the web server because group is the site user only and other is `---`. Check the mode (and a cache-busted probe) after the first scheduled run and after every Duplicator update.
**First seen:** WCDP, 2026-11-16; re-checked 2026-12-01.

### Duplicator Pro 5's "Duplicator Cloud" storage can't be deleted
**Symptom / When:** Cleaning up storages; `AbstractStorageEntity::delete()` returns `false` with no message, and the row stays.
**Why:** `isDeletable()` is `!isCreateOnInstall()`. Duplicator Cloud (`storage_type` 17), like the default local storage, is created on install and recreated if missing.
**Fix:** Leave it. It does nothing unless a schedule points at it. Check `storage_ids` on the schedule entities instead.
**First seen:** WCDP, 2026-11-16.


## Email delivery

### Mailster/Mailgun — `mailgun_track` overrides the Mailgun DASHBOARD toggle and breaks SSL on the tracking subdomain
**Symptom / When:** Recipients hit an SSL/cert error clicking links in a campaign. The broken URL is a Mailgun click-tracking redirect (`https://email.mg.<domain>/c/…`) — **even though the Mailgun dashboard shows Click/Open tracking "Off."**
**Why:** Mailster's Mailgun add-on stores a `mailgun_track` option (empty, `opens`, `clicks`, `opens,clicks`). When set, Mailster passes `o:tracking-opens=yes` / `o:tracking-clicks=yes` **per message** — and the per-message API flags **override the domain-level dashboard toggle**. Mailgun then rewrites links through the tracking hostname; HTTPS was never enabled for it *because the dashboard toggle is off*, so there's no LE cert → a cert error for every recipient. Compounding: Mailster also rewrites through the WordPress domain, so links get **double-wrapped** and the broken HTTPS host ends up outermost.
**Diagnosis:** `wp option get mailster_options --format=json` → inspect `mailgun_track`.
**Fix (default — keep Mailster-side tracking only):** `wp option patch update mailster_options mailgun_track ""`. Mailster's own tracking rides the working WordPress domain and is what feeds its campaign reports anyway.
**Only if the client actually wants Mailgun analytics:** enable HTTPS on the tracking domain in the Mailgun dashboard; confirm the `email.mg` CNAME is **DNS-only / grey cloud** in Cloudflare (Mailgun cannot provision LE certs through CF's proxy — same class as the Cloudflare entry above); wait up to ~24h for the cert; then disable Mailster's own tracking to avoid double-counting.
**First seen:** NLTA, 2026-04-29 — client reported an SSL error clicking a campaign link.

### Mailgun sending domain needs MX records, or Exchange-style receivers reject it
**Symptom / When:** Form notifications to the client's own domain never arrive; Mailgun shows `accepted` then `failed` with `450 4.1.8 <bounce+…@mailer.<domain>>: Sender address rejected: Domain not found`. A test to Gmail delivers fine, so the setup "looks" verified.
**Why:** Mailgun's envelope sender (Return-Path) is `bounce+…@<sending domain>`. Receivers like Intermedia/Exchange reject mail whose envelope domain has no MX/A record. A sending subdomain with only SPF/DKIM TXT records does not resolve as a mail domain. Gmail doesn't apply that check.
**Fix:** Add `MX 10 mxa.mailgun.org` and `MX 10 mxb.mailgun.org` on the sending subdomain (Mailgun's own setup lists them; they're easy to skip because sending works without them for Gmail).
**Verify:** read `GET /v3/<domain>/events?recipient=…` for `delivered` on mail to an address **on the client's domain**; a Gmail delivery proves nothing here. **Don't send test mail to a client without telling them (Michael, 2026-11-06):** test sends go to Michael, and client-domain delivery is confirmed from events on real mail.
**Trap — TXT-only "fixes" it on paper:** adding the SPF + DKIM TXT records makes the name resolve and Mailgun flip to `active`/`valid`, but the receiver still says "Domain not found" — it wants MX/A. A fix verified by Mailgun's state rather than a delivered event can leave mail broken for weeks.
**Why they get skipped:** Mailgun's sending checklist lists the MX pair under *Receiving*, so a sending-only setup can show every record verified without them.
**First seen:** FMED — notifications to the client's domain failed 2026-07-18 → 10-19; a 9/9 TXT-only fix was verified by Mailgun's state and didn't hold. · **Clemente, 2026-09-08** — an `mg.` sending subdomain set up with no MX, caught and added before the first real send.

### Mailgun SMTP from a core plugin — force From and envelope Sender, or DMARC fails
> **Superseded for new work (2026-10-19, renamed 2026-11-06):** fleet mail transport is the `mpd-mailgun-mailer` mu-plugin (KB 01 exception); don't build this module on a new site. This entry stays for sites still on a core-plugin SMTP module until they migrate, using the rollout playbook in the private mu-plugins repo. The From/Sender alignment lesson applies to the mu-plugin too.

**Symptom / When:** Porting the fleet core plugin's `phpmailer_init` Mailgun module to a site whose forms (e.g. WS Form) send as `#blog_admin_email`.
**Why:** SMTP auth alone does not align SPF/DKIM with the visible From. A From on an address the Mailgun domain does not cover fails DMARC once the domain publishes a policy, and PHPMailer's envelope sender otherwise defaults to the From.
**Fix:** In `phpmailer_init`, set `From`, `FromName` **and** `Sender` to `MAILGUN_FROM_EMAIL` (on the verified Mailgun domain), and leave Reply-To alone so replies still reach the form-filler. Keep the module inert until its constants exist (`MAILGUN_SMTP_*`, `MAILGUN_FROM_*`), and log `wp_mail_failed` to the error log, since failures are otherwise silent. Then repoint every form's notification To and send one test per form. Related in `03`: "A `wp_mail_from` filter beats an explicit `From:` header" (why a form's own From field is cosmetic) and "WooCommerce — Woo overrides `wp_mail_from`…" (the one sender that bypasses this).
**Verify without mailing anyone:** send one `wp_mail()` with the header `X-Mailgun-Drop-Message: yes`, then read `GET /v3/<domain>/events` — `accepted` + `delivered` / "Delivered in test mode" proves SMTP auth, the forced From and Mailgun acceptance, and nothing is delivered. Check the domain first with `GET /v4/domains/<domain>` (`state: active`, every sending record `valid`); a 404 on `api.mailgun.net` with a 200 on `api.eu.mailgun.net` means the EU region and `smtp.eu.mailgun.org`. **Mailgun's DNS doesn't have to wait for a nameserver move** — the records go wherever DNS lives today.
**First seen:** WCDP, 2026-09-30 — porting the module at launch prep.
**What the headers taught (MMHN, 2026-10-02, Woo transactional mail):** (1) PHPMailer uses the box's bare hostname for EHLO and Message-ID (`@<hostname>`): harmless to delivery, a weak spam signal. Set `Hostname` and `Helo` to the `home_url()` host. (2) When the From domain (`<domain>`) differs from the sending domain (`mg.<domain>`), Mailgun adds `Sender: …@mg.<domain>`; Gmail ignores it, Outlook may render "on behalf of". (3) **DMARC is looked up at the From domain**, so a record at `_dmarc.mg.<domain>` does nothing for `From: …@<domain>`; with none published, Gmail's Authentication-Results carry no `dmarc=` at all. SPF and DKIM on the subdomain still align relaxed. Publish `_dmarc.<root>` yourself, starting monitor-only (`v=DMARC1; p=none; adkim=r; aspf=r;`), which can't break the client's other mail (Clemente, 2026-09-08: the root had no `_dmarc` either). (4) Some VPS providers block outbound mail ports; Vultr left 25/465/587/2525 open, and 587 STARTTLS to `smtp.mailgun.org` worked. (5) **Staging mail guard:** a `wp_mail` filter at `PHP_INT_MAX` that reroutes every message to the admin with the original recipients in the subject and strips Cc/Bcc, lifting itself when `WP_ENVIRONMENT_TYPE=production`. ⚠️ **Gate it by allow-listing production, never by naming staging.** A guard that tested `home_url()` host `=== '<the dev hostname>'` went inert at the next domain move: the equality failed, its "not staging, leave mail alone" path became the only path, and nothing errored or logged while the docs still said mail was neutralized (Clemente, 2026-09-08; it mattered only because no working relay existed yet). Name the condition under which real mail is **permitted** (the production hostnames, or the environment type) and trap everywhere else, including an unreadable host. Its failure mode becomes "trap" (a puzzled developer) instead of "leak" (real applicants mailed from a review site). Re-read every environment guard as a migration step; the migration is exactly what changes what they compare against. The general rule is a convention in `01`. Read the From identity from `woocommerce_email_from_*` so Woo and core send as one sender. Test with a real Store-API COD order and a temporary `wp_mail_succeeded` logger. GoDaddy-hosted DNS: see the GoDaddy entry under Cutover (the host field appends the zone).

### A `pre_wp_mail` transport must fire `wp_mail_succeeded` / `wp_mail_failed` ITSELF — or WS Form's log and every failure logger go silent
**Symptom / When:** After replacing PHPMailer with an HTTP-API transport (Mailgun's API, say) hooked on `pre_wp_mail`, every send "works", but WS Form's action log, any success/failure logger and anything listening on `wp_mail_failed` go quiet. Or the other way round: a staging reroute on the `wp_mail` filter looks bypassed by the new transport.
**Why:** In core `wp_mail()` (`wp-includes/pluggable.php`), returning non-null from `pre_wp_mail` makes `wp_mail()` return that value **immediately**. Core's own `do_action( 'wp_mail_succeeded' )` / `wp_mail_failed` calls sit below the PHPMailer send it never reaches, and nothing downstream is told PHPMailer was skipped. On ordering: `apply_filters( 'wp_mail', $atts )` runs **before** `pre_wp_mail`, so the transport receives `$atts` already rerouted. The reroute only looks bypassed when a test harness calls the `pre_wp_mail` filter directly instead of calling `wp_mail()`.
**Fix:** In the transport, on success `do_action( 'wp_mail_succeeded', $mail_data )` and `return true`; on anything else `do_action( 'wp_mail_failed', new WP_Error( 'wp_mail_failed', $msg, $mail_data ) )` and `return false`, where `$mail_data` is `to` / `subject` / `message` / `headers` / `attachments` as core builds it. Re-apply `wp_mail_from`, `wp_mail_from_name` and `wp_mail_content_type` yourself too, since they live in the code path you skipped. **Test through `wp_mail()`, never by calling `apply_filters( 'pre_wp_mail', … )`**: the direct call skips the `wp_mail` filter, and with it any staging trap.
**Check any HTTP-API mailer for this.** The fleet mailer complies as of 1.1.0: it fires both hooks and re-applies all three filters. Version 1.0.0 skipped `wp_mail_content_type` and ran `wp_mail_from` only when no `From:` header was set, so HTML set by that filter went out as plain text and a form's From could beat the configured sender (found 2026-11-06, testing through `wp_mail()` with the HTTP call intercepted). **It must also respect a non-null `$short_circuit`:** a transport that ignores it sends again after another one already sent, so every message doubles while two are loaded, and web PHP can keep a removed module for up to a minute through opcache. Prove removal with a real web request, because WP-CLI reads fresh files.
**First seen:** Clemente, 2026-09-08 — a core-plugin Mailgun HTTP transport. A direct-filter test delivered a real message to a placeholder address with the staging reroute skipped.

### Mail DNS checks that read as failures but aren't (DKIM selectors, dashboard "fail", pasted newlines)
**Symptom / When:** Verifying a mail provider's DNS (Postale here, but nothing in it is specific to Postale). Three distinct traps: (1) no DKIM record turns up under any common selector; (2) Cloudflare DMARC Management shows **DKIM fail** (and BIMI fail, plus a DMARC warning) on a domain whose DKIM is correct; (3) a TXT record looks right in the dashboard, but `dig` shows `\010` (often followed by spaces) in the middle of it.
**Why:** (1) Providers generate selectors (`s20261020515`), so guessing names doesn't work. DNS does give one tell: `dig _domainkey.<domain> TXT` returns **NOERROR** when any name exists under `_domainkey`, and **NXDOMAIN** when none does. That proves a key was published without knowing its name. (2) The dashboard's DNS check has the same problem: it can't find a selector it doesn't know, so it reports DKIM as failing. BIMI "fail" just means no BIMI record, which requires `p=quarantine` or `p=reject`, an SVG Tiny PS logo and usually a paid VMC. The DMARC warning is `p=none`. None of the three describes real mail. (3) `\010` is a newline pasted into the value, usually from a copied multi-line snippet. DMARC's tag grammar allows only spaces there, so strict receivers can drop the tag or the whole record.
**Fix:** (1) Ask for the selector, then `dig TXT <sel>._domainkey.<domain>` and decode `p=` with `openssl pkey -pubin -inform DER -noout -text` to get key type and size. (2) Prove DKIM from a delivered message: read `DKIM-Signature: d=<domain>; s=<sel>` in the headers, or check a mail-tester send for `dkim=pass`. Then let a day of DMARC aggregate reports show real pass/fail by sender, and move off `p=none` only after every sending service passes. (3) Re-enter the value on one line, then confirm a single clean string on both authoritative nameservers. Public resolvers serve the old copy until its TTL runs out.
**Also:** to send DMARC aggregate reports to Cloudflare in place of an inbox, enable **Email → DMARC Management**. It adds its own `rua=mailto:<hash>@dmarc-reports.cloudflare.net` and publishes the cross-domain authorization (`<domain>._report._dmarc.dmarc-reports.cloudflare.net`) itself. Remove the old `mailto:` from `rua=`, because reports go to **every** address listed. Turning it on edits an existing `_dmarc` record in place, resets its TTL to auto and clears the record's comment; harmless, but don't read the change as someone else's edit (Clemente, 2026-09-08). **Read a new record at the authoritative nameserver** (`dig @<assigned-ns> …`): a public resolver negatively caches the empty answer from your own pre-check probe and keeps reporting the record missing for minutes after it exists. Mail autoconfig CNAMEs (`autoconfig`, `autodiscover`) must be **DNS only**, since a proxied CNAME resolves to Cloudflare's IPs.
**First seen:** Nametank, 2026-10-20. Postale MX, SPF, DKIM, DMARC and autoconfig on a Cloudflare zone. The selector came from Michael after about 35 guesses missed. The dashboard flagged DKIM, BIMI and DMARC on a correct setup. The first DMARC edit kept the old `rua` address, and the second saved with a pasted newline.

## Analytics (GA4 / GTM)

*New section at the MMHN harvest, 2026-10-08. Tracking is set up and verified through Google's APIs at cutover, and these failed silently or with bare 403s.*

### GA4 Admin API: a successful read proves only Viewer — verify Editor with a no-op write, per level
**Symptom / When:** A service account was "given Editor", and every GET against the property returns 200, yet later setup calls (create property, mark key events, add custom dimensions) fail 403. Or it works on the client's property and fails creating a property under the agency's own account.
**Why:** GA4 has no permission-test endpoint, and every read succeeds at Viewer. Roles are granted per level: Editor on a **property** allows changes inside it; creating a **new property** needs Editor on the **account**. A grant at one level says nothing about the other. Listing access bindings needs Administrator, so a 403 there for an Editor is expected, not a fault.
**Fix:** Prove each level with a write that changes nothing, using the `analytics.edit` scope: property → `PATCH properties/{id}/dataRetentionSettings?updateMask=eventDataRetention` with the current value; account → `PATCH accounts/{id}?updateMask=displayName` with the current name. 200 = Editor, 403 = Viewer. The property's `updateTime` will move.
**First seen:** MMHN, 2026-10-05 — the agency service account passed on the client property and got 403 on the agency account until it was raised to account-level Editor; re-test 200.

### GA4 drops headless-browser traffic as bots — a Playwright run can send every hit and GA4 records none
**Symptom / When:** Verifying GA4 with a headless browser: the network shows every `/g/collect` request leaving (correct `tid`, event names, values), yet the Realtime/Data API shows nothing for that run, while a run minutes later does appear.
**Why:** GA4 applies automatic known-bot exclusion, and headless Chrome's default user agent contains `HeadlessChrome`. The hits are accepted and silently discarded, with no error anywhere.
**Fix:** Give the browser context a normal desktop Chrome UA (`newContext({ userAgent: 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) … Chrome/141.0.0.0 Safari/537.36' })`), then confirm on GA4's side (`runRealtimeReport` by `eventName`). "The hit left the browser" proves the tag works; only the property proves it was counted. GA4 also batches events into the same request as `page_view` and flushes on a timer/unload, so wait a few seconds before closing the browser or the batch never goes.
**First seen:** MMHN, 2026-10-05 — the staging property showed only the normal-UA run; the headless-UA order flow, `purchase` included, was missing.

### GTM API scope map — each call checks its own scope; GA4 display names reject punctuation; start every change in a new workspace
**Symptom / When:** Building a GTM container through the API: workspaces, tags, triggers and variables create fine, then `workspaces/{id}:create_version` returns a bare 403 though the service account holds Publish on the container. Or `PUT …/environments/{id}` (pointing an environment at a new version) 403s with the same scopes that made `create_version` work.
**Why:** The container permission is necessary but not sufficient; the token's scope must match the call, and no scope implies another. `create_version` needs `tagmanager.edit.containerversions`; updating an environment needs `tagmanager.edit.containers` (as do workspace contents); publishing to Live needs `tagmanager.publish`. Separately, GA4 Admin custom-dimension `displayName` allows only letters, digits, underscore and space: `Search term (site)` → 400.
**Fix:** Request the scope per call (a JWT can carry several, space-separated). Pattern that keeps Live safe before cutover: a custom **environment** ("Staging"), the new version assigned to it, and the staging site loading `gtm.js?id=…&gtm_auth=<env auth>&gtm_preview=env-<id>&gtm_cookies_win=x` from wp-config constants that production never defines. Live keeps serving its published version until an explicit publish at cutover. A version reassignment leaves the environment's `authorizationCode` **unchanged**, so the site's `gtm_auth` constant keeps working. Start every change in a **new workspace**: once a version is cut from another workspace, the Default Workspace stays based on the old version, and a version cut from it would roll the container back.
**First seen:** MMHN, 2026-09-06 (`create_version` 403; the environment half of that entry was wrong and is superseded) and 2026-10-05 (environment PUT 403, display-name 400, stale Default Workspace).

## Secrets

### Shared API secrets live in `~/.env`, OUTSIDE every web root
**Symptom / When:** You need somewhere to put Cloudflare/Mailgun/etc. credentials on the box, and the obvious spot — next to the project — is the dangerous one.
**Why:** Webapp roots (`/home/runcloud/webapps/app-*/`) are **served directly**, and on the hybrid stack a world-readable file there is one URL away from disclosure regardless of `.htaccess` — see the static-file entry at the top of this file. `~/.env` sits in the home dir, chmod 600, outside all of them.
**Fix / convention:**
- Load with `set -a; . ~/.env; set +a`
- Add new shared creds **there**, rather than scattering them per-project. A credential a **web request** must read (a site's own mail key) is a different case: where it can live depends on the webapp's `open_basedir` jail — see "Choosing where a per-environment secret lives" in the `open_basedir` entry under RunCloud.
- **Inject values without echoing them to the transcript** — `read -rs` into a `sed` replace.
- Token scopes are deliberately narrow, so a call can fail on permissions while the token still verifies as active. Check the scope before concluding the API is broken. A second cause of the same symptom on Cloudflare: a token whose start date is in the future — see "A Cloudflare API token with a future start date…" under Cloudflare.
**First seen:** 2026-06-07.

---

# === PROJECT SECTION — "we learned" ===

*Empty at kickoff. New hosting/cutover/performance gotchas discovered during this project append below, in the entry format above. At go-live these are reviewed and the validated ones fold into the established section of the master.*

*⚠️ The seven entries below were written into the **master's** project section, not a project copy — PAWS is a live Tier 2 site with no project knowledgebase copy to append to. They are unharvested and unreviewed; treat them as staged for Michael's review, same bar as any project-section entry.*

### Cloudflare's default Minimum TLS 1.0 fails a PCI scan while every browser works — and the origin is usually already compliant
**Symptom / When:** A client's bank or card processor reports an ASV scan "Fail" for "TLS Version 1.0 Protocol Detection" and "TLS Version 1.1 Deprecated Protocol" on port 443, and tells them the *hosting provider* must reconfigure the web server. The site works in every browser, and the host will correctly reply that the server is already TLS 1.2+.
**Why:** On a Cloudflare-proxied domain the scanner reaches the **edge**, not the origin. Cloudflare's `min_tls_version` defaults to **`1.0`** and is a per-zone setting, so the edge completes TLS 1.0 and 1.1 handshakes regardless of what the origin allows. The origin's own TLS policy is never tested.
**Fix:** One zone setting — dashboard SSL/TLS → Edge Certificates → Minimum TLS Version → **TLS 1.2**, or:
```bash
curl -sS -X PATCH -H "Authorization: Bearer $T" -H 'Content-Type: application/json' \
  --data '{"value":"1.2"}' \
  "https://api.cloudflare.com/client/v4/zones/$Z/settings/min_tls_version"
```
Available on Free. Test **each leg separately** before accepting the finding — origin via `127.0.0.1` with an SNI and Host override, edge via the public name — or you remediate the wrong layer. Compatibility cost is negligible: TLS 1.0/1.1-only clients are Android ≤4.3, IE10 on XP/Vista, and old Java.
**First seen:** PAWS, 2026-10-15 — the bank's letter named the server. The origin refused TLS 1.0/1.1 outright while the edge served HTTP 200 over both, and `min_tls_version` read `"1.0"`, the zone default, never set by anyone.

### `openssl s_client` prints `Protocol: TLSv1` on a handshake that **failed** — read the cipher, not the protocol
**Symptom / When:** Probing which TLS versions a host accepts, `openssl s_client -tls1` appears to succeed everywhere, including against hosts that genuinely refuse TLS 1.0. Grepping the output for `Protocol` or `New, TLS` returns a false positive on every target.
**Why:** `s_client` prints the *attempted* protocol in its session summary even when no cipher was negotiated. A refused handshake still shows `Protocol : TLSv1`, alongside `Cipher : 0000` and `New, (NONE), Cipher is (NONE)`.
**Fix:** Gate on the cipher, or push a real request through the session:
```bash
out=$(printf 'GET / HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$H" \
  | openssl s_client -connect "$H:443" -servername "$H" -tls1 -cipher 'ALL:@SECLEVEL=0' -quiet 2>&1)
echo "$out" | grep -q '^HTTP/1' && echo ACCEPTED || echo refused
```
⚠️ **`curl --tlsv1.0` cannot test this.** A modern OpenSSL build refuses legacy TLS **client-side** (`error:0A0000BF: no protocols available`), so curl fails identically against a compliant host and a vulnerable one — a client limitation that reads as a server result. `s_client` with `-cipher 'ALL:@SECLEVEL=0'` is the tool; curl is not.
**First seen:** PAWS, 2026-10-15 — the first pass reported the origin as accepting TLS 1.0/1.1 and nearly sent a compliant server to be "fixed." The `Cipher is (NONE)` line in the same output was the tell.

### Cloudflare Flexible SSL is visible from the origin — `HTTPS=on` with `SERVER_PORT=80`
**Symptom / When:** You need to know whether a proxied zone runs Flexible (plaintext to origin) or Full/Full-strict, without dashboard access. An Origin CA cert is installed and `https://127.0.0.1` answers 200, which looks like proof of Full. It is not.
**Why:** On Flexible, Cloudflare fetches over **port 80** and the stack synthesizes `HTTPS` from the forwarded header. The combination is unambiguous: `HTTPS='on'` *and* `SERVER_PORT='80'` *and* `HTTP_X_FORWARDED_PROTO='https'` means the origin leg is plaintext. Under Full (strict) the same probe reports `SERVER_PORT='443'`. A listening 443 with a valid cert proves only that Cloudflare *could* use it.
**Fix:** Drop a throwaway probe in the web root, request it **through** the edge, then delete it:
```php
<?php foreach (['HTTPS','SERVER_PORT','HTTP_X_FORWARDED_PROTO','HTTP_CF_VISITOR'] as $k)
  printf("%-24s %s\n", $k, $_SERVER[$k] ?? '(unset)');
```
Switch with `PATCH /zones/{z}/settings/ssl` → `"strict"`, then re-run the probe and expect `SERVER_PORT 443`. Confirm the Origin CA cert's SANs cover the apex **and** `*.domain` first, or strict fails closed.
**First seen:** PAWS, 2026-10-15 — reported as Full (strict) on the strength of the Origin CA cert being installed; the probe showed port 80 and the zone's `ssl` setting read `"flexible"`.

### OpenLiteSpeed ignores `Header` in `.htaccess` — rewrite directives only
**Symptom / When:** A security or caching header set from `.htaccess` (`Header set Strict-Transport-Security …`, wrapped in `<IfModule mod_headers.c>` or not) never appears in the response, while `RewriteRule` in the same file works.
**Why:** OLS implements a **subset** of `.htaccess` — the rewrite engine. `mod_headers` is not part of it, and an `<IfModule mod_headers.c>` wrapper makes the block silently inert rather than erroring, so the file reads as correct.
**Fix:** Canary it in one command rather than assuming either way:
```bash
printf '\n<IfModule mod_headers.c>\nHeader set X-Canary "1"\n</IfModule>\n' >> .htaccess
curl -skI https://127.0.0.1/ -H "Host: $DOMAIN" | grep -i x-canary || echo "not honored"
```
Set the header at the edge (Cloudflare `security_header` for HSTS) or in PHP — the `wp_headers` filter, plus `admin_init` and `login_init`, which `wp_headers` does not cover. Prefer the edge on a proxied site: one source beats two.
**Partially answers the open `UNVERIFIED` flag** in the `.htaccess` access-controls entry above — OLS's `.htaccess` support is rewrite-only in practice. `Require` was still not canary-tested here, so that flag stands for authorization specifically.
**First seen:** PAWS, 2026-10-15 — HSTS was set in `.htaccess` first and verified absent, then moved to an mu-plugin, and finally to the Cloudflare edge setting once the zone was reachable.

### A `RewriteRule ^ - [L]` pass-through in `.htaccess` 404s every pretty permalink
**Symptom / When:** After adding a canonical-host or scheme-upgrade block above WordPress's own rules, the home page serves fine and **every** other URL 404s — posts, pages, `/wp-json/`. Identical direct to the origin, so it is not the CDN.
**Why:** `[L]` on a no-op "already canonical, pass through" rule ends rewrite processing for that request, so WordPress's `RewriteRule . /index.php [L]` never runs. The front page survives because `DirectoryIndex` reaches `index.php` with no rewrite needed — which is exactly what makes it look like a permalink or database problem.
**Fix:** Never use a pass-through `[L]`. Express the skip as negated conditions on the redirect itself and let the request fall through to the WordPress block:
```apache
RewriteCond %{REQUEST_URI} !^/\.well-known/
RewriteCond %{HTTPS} !=on
RewriteCond %{HTTP:X-Forwarded-Proto} !=https
RewriteRule ^(.*)$ https://example.org/$1 [R=301,L]
```
Test a real inner permalink **and** `/wp-json/` after any `.htaccess` edit. The home page proves nothing.
**First seen:** PAWS, 2026-10-15 — shipped to a live site and 404'd the whole site for a few minutes. Caught only because `/wp-json/` was checked alongside the home page.

### OLS strips `www` at the vhost, before `.htaccess`, and preserves the request scheme
**Symptom / When:** `http://www.domain/` takes two hops — `301 → http://domain/`, then `301 → https://domain/` — and no `.htaccess` rule can collapse it. The first `Location` keeps the plaintext scheme.
**Why:** RunCloud's OLS vhost carries its own `www`→apex redirect that runs **upstream of `.htaccess`**, and it mirrors the incoming scheme (it honors `X-Forwarded-Proto`, so a forwarded `https` yields an `https` Location). Rules in `.htaccess` never see a `www` request at all. That vhost config is root-only and not exposed by the RunCloud API.
**Fix:** Fix it at the edge. A Cloudflare **Single Redirect** in the `http_request_dynamic_redirect` phase evaluates ahead of Always Use HTTPS and collapses both hops into one:
```
expression:  starts_with(http.host, "www.")
target:      concat("https://example.org", http.request.uri.path)   # 301, preserve query
```
`Always Use HTTPS` alone still leaves two hops — edge upgrade, then the origin's apex redirect. HSTS removes the plaintext hop for returning visitors either way.
**First seen:** PAWS, 2026-10-15 — diagnosed as a Cloudflare rule first, because Cloudflare rewrites `Server:` and the origin's vhost 301 carries no `x-turbo-charged-by`. Direct-to-origin probes with a `www` Host header located it.

### Confirm a Duplicator backup exists from the DB flags — the log and the UI both overstate it
**Symptom / When:** Before removing a site you need to know a restorable backup exists. `wp-content/backups-dup-pro/` holds a log and no archive, and the log's own tail reads as a clean success.
**Why:** Duplicator 5 records each run in **`wp_duplicator_backups`** (not `*_duplicator_pro_packages`), and the `flags` column is the truth: `HAVE_REMOTE` **without** `HAVE_LOCAL` means the archive went offsite and the local copy was purged. A run that failed before starting records `status 0`, `progress 0`, `created` and `updated_at` one second apart, **and writes no log file at all** — so the newest log on disk can belong to a much older successful run.
**Fix:**
```bash
wp db query "SELECT id,status,ROUND(progress) pct,flags,created,archive_name \
  FROM wp_duplicator_backups ORDER BY id DESC LIMIT 5"
```
`status 100` plus `HAVE_LOCAL` is the only combination restorable without third-party access. Treat remote-only archives as unverified unless you can list the bucket or folder — the server holds no credentials for it. Take an independent `wp db export` plus a webroot tarball before any destructive action, and verify both: `gzip -t`, archive file count against `find … | wc -l`, and the dump's `CREATE TABLE` count against `information_schema`.
**First seen:** PAWS / app-state, 2026-10-15 — the newest log showed a clean 2026-09-09 transfer to Dropbox, the flags showed no local copy, and a 2026-10-09 scheduled run had failed at 0% with no log. The site was removed against a freshly taken, verified local snapshot instead.

### `wp duplicator build` can't reach remote storage, and its package may hold no database
**Symptom / When:** Taking the "final backup to B2" before a decommission from the shell. `wp duplicator build` reports success, but nothing reaches the remote storage, and the archive may restore files only.
**Why:** The Pro CLI's `build` takes only `--template`, `--dir`, `--delete` and engine flags. There is no storage option, so remote uploads happen only through the admin or a schedule. On the site where this was found, the default template built a files-only package: `unzip -l` showed `dup-installer/` with no `dup_descriptors_*/db_dumps/*-dump.sql`.
**Fix:** Treat the CLI package as a local files backup: `wp duplicator build --dir=<private folder> --delete`, then `unzip -tq` it and `unzip -l … | grep db_dumps` to see whether the database is inside. Always take a separate `wp db export`. For the remote copy, check that the newest remote package is still current (`MAX(post_modified)` against its date, plus `find -newer` on the webroot) or upload it by hand. The adapter reflection in the `wp-to-flat` fixture reference shows how to drive storage from `wp eval-file`.
**First seen:** Punch (app-punch decommission), 2026-11-16. *(Tier 2 site, master project section, unharvested.)*

### Deleting a RunCloud webapp by API removes its files and logs — but NOT its database, DB user or cron jobs
**Symptom / When:** Decommissioning a webapp (`DELETE /servers/{id}/webapps/{w}` → 200) and assuming that was the whole job.
**Why:** The webapp resource owns the vhost, the webroot, the SSL cert, the panel NGINX configs and the webapp's own log files; it does not own the database, the database user or RunCloud cron jobs, which are separate resources. The directory removal is asynchronous — the webroot was still on disk right after the 200 and gone a few seconds later.
**Fix:** Archive first (DB export + webroot tarball outside every webroot, mode 600). Then `DELETE …/cronjobs/{id}`, `DELETE …/webapps/{w}`, `DELETE …/databases/{id}` and `DELETE …/databaseusers/{id}`, re-listing each collection after its delete; then the DNS record. Look up ids by name first and assert the name before each delete. Verify the surviving webapp afterward (`00` → After the harvest, rule 3, has the full order).
**First seen:** Clemente, 2026-11-01 — staging webapp retired after the go-live harvest; the DB and DB user would have been left behind. *(Tier 2 site, master project section, unharvested.)*
**Addendum (parkshere2022, 2026-12-03): it has since cascaded three times, so don't assume either way.** The app-punch delete
(2026-11-16) and both deletes on 2026-12-03 (a test fixture and a flat-conversion rollback) each logged `Deletion of Database …
completed` and `Deletion of Database User … completed` within ~2 s of the webapp, and both ids then returned 404. That
matches the general cascade entry earlier in this file, and it contradicts the 2026-11-01 observation above. Whether RunCloud
changed the behavior or the cases differed is unknown. The rule stays the same: after the webapp DELETE, GET the database and
DB user by id, and delete whichever still answers. Cron jobs did **not** cascade in any case; delete them first.

### A restored Duplicator backup can bring back an in-progress package that loops the worker forever
**Symptom / When:** A clone, staging copy or test fixture restored from a Duplicator Pro backup. Its nginx access log fills with
the box's own IP calling `GET /wp-admin/admin-ajax.php?action=duplicator_process_worker&now=…` about once a second, nearly all
`499`, day and night (~65–70k a day; ~100 MB of raw log every few days).
**Why:** The backup holds the database as it was while that same package was building, so the package's own row comes back at
**status 20 (in progress)**. The worker chains itself through a non-blocking admin-ajax request (the 499 is the caller hanging
up on purpose), so `DISABLE_WP_CRON` doesn't stop it, and neither does turning off the schedule.
**Fix:** On a copy that never needs to make backups, deactivate the backup plugin as part of the lockdown. Otherwise, mark the
stuck package failed or delete it through Duplicator's admin. Check: `grep -ac duplicator_process_worker` on the access log,
twice a minute apart; the count must stop rising. Check the access log an hour after any Duplicator restore.
**First seen:** Punch test fixture (app-wppunch), restored 2026-11-14, found 2026-12-03 after ~1.3M self-requests. The fixture
was retired the same day. *(Tier 2 box, master project section, unharvested.)*
**Addendum (Decades, 2026-11-16): a `wordpress`-type webapp's own database DID go with it.** `GET …/webapps/{w}` showed a `database` object (`{id, name}`) attached to the webapp (it was created by `POST …/webapps/wordpress`). After `DELETE …/webapps/{w}` (200), `GET …/databases/{id}` answered 404 and neither the database nor its user was in the re-listed collections. **Second case (Punch, 2026-11-16):** `app-punch`, type `wordpress`, created 2024; its DB was gone from the `databases` list after the delete. Still not verified for other types or creation paths, so keep the fix above as written: read the webapp's `database` field first, delete in order, and re-list `databases` and `databaseusers` after the webapp delete; delete only what's still there. Cron jobs did not cascade (deleted explicitly first).

### PHP edits on the OLS boxes can take up to 60 s to go live — opcache `revalidate_freq=60`
**Symptom / When:** A one-line fix to a plugin file "doesn't work": a curl test right after the edit still shows the old behavior. `php -l` is clean and the CLI (`wp eval`) shows the new code.
**Why:** lsphp runs opcache with `validate_timestamps=On`, `revalidate_freq=60`. The web workers keep serving the cached bytecode for up to a minute. The CLI has `opcache.enable_cli=Off`, so it always reads fresh. That's why CLI and web disagree.
**Fix:** Wait at least 60 s (a background `sleep 70; <test>`) before retesting over HTTP. Never conclude a fix failed from a test run inside that window.
**First seen:** Millersburg Brewing (app-mbc25, jbm001), 2026-11-02. A case-insensitive regex fix appeared not to apply, then passed 75 s later with no further change. *(Tier 2 site, master project section, unharvested.)*

### Plugin updates on a 1-minute wp-cron tier leave fatals in the cron log — recognize the race before chasing it
**Symptom / When:** After a manual plugin update pass, `~/cron-logs/<app>.log` or `wc-logs/fatal-errors-*` shows `Failed opening required …/plugins/<plugin>/…` or `class "…" not found` fatals, sometimes several in a row with *different* missing files.
**Why:** wp-cron (and Action Scheduler's async runner via `admin-ajax`) fires while the updater is mid-extraction, so the plugin's files are partially present. Each run trips over whichever file hasn't landed yet.
**Fix:** Confirm the race rather than debug the plugin. The named file is present now, its mtime falls in the update window (`stat` the plugin dir), and nothing has been logged in the minutes since. If all three hold, no action. If a fatal recurs after the window, it's real.
**First seen:** Millersburg Brewing (app-mbc25, jbm001): PDF Invoices 2026-09-26, then Duplicator Pro 5.0.5 (×3) and LiteSpeed Cache 7.9.2 on 2026-11-02. *(Tier 2 site, master project section, unharvested.)*

### The Bricks builder can hit PHP's 128M limit and return a bare Apache 503
**Symptom / When:** One or two pages throw a 299-byte Apache "503 Service Unavailable" when opened in the builder, while the same page's front end and canvas load, and other pages open fine. It looks like maintenance mode or a capacity problem, and it's neither: logged-in admins bypass maintenance, and the failing pages fail every time.
**Why:** `?bricks=run` peaks at about 126–128M on a small site, right at a stock `memory_limit` of 128M, so a slightly larger page goes over. A shutdown logger shows START with no END on the failing requests. Why this host answers 503 rather than a PHP 500 wasn't confirmed: the FPM log was root-only.
**Fix:** `define( 'WP_MEMORY_LIMIT', '256M' );`. WordPress's default of 40M doesn't lower a higher `php.ini`, so reading that constant tells you little. To classify the failure without root: a temporary mu-plugin logging START and a shutdown END with `memory_get_peak_usage(true)`, then repeat with `ini_set( 'memory_limit', '256M' )` for `?bricks` only. The pages that pass near the limit will be next, so raise it even if only one fails.
**First seen:** MFH, 2026-11-04. *(Tier 2 site, master project section, unharvested.)*

### Testing live form email without changing the recipient, and proving which email arrived
**Symptom / When:** Nobody testing has access to the inbox a live form sends to. Pointing the form at yourself would send real submissions, with member data, to the wrong person until it's switched back. Separately: "the email arrived" can be the wrong email.
**Fix:** A temporary mu-plugin on `wp_mail` that redirects only mail containing a unique test code, self-disables at a hardcoded timestamp, and logs subject and accepted-or-failed for all mail, with no recipients or content. Have the tester type the code into the message. Check the log before concluding: one MFH test read as a pass, but the log showed no entry for the form, the stored row had no code, and what had arrived was the separate direct test.
**First seen:** MFH, 2026-11-04. *(Tier 2 site, master project section, unharvested.)*

### `umask 077` for a backup leaks into a Bricks CSS regen — every page loses its styling while PHP stays healthy
**Symptom / When:** Right after a CLI write, the whole site looks unstyled, and the header and footer appear to be gone. Pages return 200, the HTML is complete, and the DOM has `#brx-header` and `#brx-footer`. The CSS files exist with the right contents and are owned by `runcloud`, yet `wp-content/uploads/bricks/css/post-*.min.css` return **403** to the browser.
**Why:** `Assets_Files::regenerate_css_files()` deletes and recreates its files under the calling shell's umask. A `umask 077` set earlier in the same command, usually to protect a database export, makes them `600`. The web server reads as a different user (`runcloud-www`), so it can't open them. `02`'s "safe on RunCloud" note covers ownership, not mode.
**Fix:** Never set a shell-wide umask in a command that also writes to the webroot. Use a subshell, `( umask 077; wp db export … )`, or just `chmod 600` the export afterward. To recover: `chmod 644 wp-content/uploads/bricks/css/*.min.css`, then purge the page cache. After any regen: `find wp-content/uploads/bricks/css -type f ! -perm -o=r | wc -l` must print `0`. ⚠️ Fetch the files and check the status. Grepping the CSS on disk, or grepping the page for the rule, passes while every browser gets a 403.
**First seen:** Expert T's (expert-t), 2026-11-04. 14 of 15 files came out `600` on a live site. Nothing failed in the session's own checks, and the owner reported it from the browser. *(Tier 2 site, master project section, unharvested.)*

### `wp db export --no-create-info` fails, and `set -e` won't stop the delete that follows it in a Claude Code command
**Symptom / When:** A partial export prints `mariadb-dump: unknown variable 'create-info='` and leaves a 0-byte file. The next lines of the script run anyway, including the delete the export was meant to protect.
**Why:** Two separate traps. (1) WP-CLI parses `--no-X` as "X is false" and passes `--create-info=` to the dump tool, which rejects it (exit 7). (2) `set -e` is ignored in any context whose status is being tested. A failed command inside a `&&` list doesn't trip it either, which is why a guard like `[ -s "$f" ] && grep -q x "$f"` falls through silently. A command wrapper that runs the script through `eval … && …` disables it for the whole script. Tested 2026-11-04: `bash -c 'eval "set -e; false; echo survived" && echo ok'` prints both lines, and in Claude Code's Bash tool, on Claude Code's build that day, `(set -e; false; echo survived)` also prints `survived` with exit 0, so treat `set -e` as off there.
**Fix:** Write `--no-create-info=1` (tested: exit 0, data rows, no `CREATE TABLE`). Guard every destructive step explicitly and prove the backup holds what you're about to delete: `wp db export "$f" … || exit 1; grep -q 'option_name_being_deleted' "$f" || exit 1`.
**First seen:** Expert T's (expert-t), 2026-11-04. Four plugin options were deleted with no fresh copy. Older dumps still held them, and the plugin was already uninstalled. *(Tier 2 site, master project section, unharvested.)*

### `VAR=1 sudo -u <site-user> php wp-cli.phar …` never delivers `VAR`, so a dry-run toggle becomes a live write
**Symptom / When:** On a box where WP-CLI runs as the site user through `sudo -u` (DirectAdmin and other non-RunCloud hosts), a script is guarded by `getenv( 'DRY' )` and run as `DRY=1 sudo -u site php wp-cli.phar eval-file x.php`. It prints its "written" line. The dry run made every change for real.
**Why:** `sudo` resets the environment by default (`env_reset` in sudoers), so a variable set in front of `sudo` never reaches PHP, and `getenv()` returns `false`. That reads as "not a dry run" with no error. A wrapper that calls `putenv()` from a value it reads with `getenv()` hits the same trap one layer down.
**Fix:** Pass values as arguments, not environment. `wp eval-file x.php DRY=1 ADMIN=2` exposes `$args` (`["DRY=1","ADMIN=2"]`) to the script, and arguments are argv, which `sudo` passes through. Tested 2026-11-09 with Local's WP-CLI. Alternatively, hardcode every value in a `putenv()` wrapper, DRY included. Make dry-run the default, so a write needs an explicit `GO=1`: then a lost variable fails safe.
**First seen:** MFH, 2026-11-09. A production dry run created a post and wrote a footer tree. Every guard had passed and the write was the approved change, so nothing went wrong, but only by luck. *(Tier 2 site, master project section, unharvested.)*

### DigitalOcean DNS can serve the old A record for over an hour after an edit, so one good answer from the "authoritative" NS doesn't mean it's safe to issue LE
**Symptom / When:** Cutover on a zone hosted at DigitalOcean (`ns1–3.digitalocean.com`). Right after the A records change, all three nameservers answer the new IP, so you request Let's Encrypt. Ten minutes later RunCloud's SSL resource reads **"SSL not installed!"**: the record was silently dropped, `GET /servers/{id}/logs` shows nothing, and nginx serves the box's default vhost cert (another client's domain) to anyone reaching the new IP over HTTPS. Re-querying the "authoritative" servers then gives the old IP on some answers and the new one on others, for **both** names, per query.
**Why:** DigitalOcean's nameservers now sit on Cloudflare anycast (they resolve to `172.64.x.x`) and answer from a cache. The proof is in the TTLs: an authoritative server returns the configured TTL every time, while these returned old-IP answers with **counting-down** TTLs (2349, 1929, 1623…). Some old answers also came back with a **fresh full 3600**, so a backend copy of the zone was itself stale and kept re-seeding the cache. The TTL dropped to 300 in the same edit as the IP change, so every cached copy kept the old one-hour TTL. Let's Encrypt validates from several vantage points, each resolving independently, so with a large share of stale answers some vantage points hit the old box and the order fails.
**Fix:** (1) **Lower the TTL in a separate edit at least one old-TTL ahead** (a day ahead is the checklist habit; skipping it is what made this an hour). (2) Before issuing, **sample, don't spot-check**: `dig +norecurse +noall +answer @<ns-ip> <name> A` across all three NS IPs, 60+ queries, and count stale answers *and* their TTLs. A stale answer with a counting-down TTL will expire on its own; a stale answer with the full TTL means the provider still has the old value somewhere and it won't fix itself. (3) Issue when stale answers are rare (it went through in 20 s at ~8% stale). A DNS-01 challenge does **not** route around a stale backend copy, because that copy lacks the new TXT record too. (4) Expect RunCloud to drop a failed LE record with no log entry: poll the served cert (`openssl s_client -connect <ip>:443 -servername <host> | openssl x509 -noout -ext subjectAltName`) and the SSL resource together, and treat "SSL not installed!" as the failure signal.
**⚠️ Conflicts with the established entry above** ("Proxy-first … step 3: the moment the authoritative NS answers the new IP, issue LE"). True for Squarespace/Wix/registrar NS on Highland and WCDP; false for DigitalOcean on NFHL. Resolve at harvest: probably "sample the NS, don't trust one answer," with a provider note.
**First seen:** NFHL (app-nfhl, mpd2025_01), 2026-11-11. Flip at ~11:33; first LE request at 11:36 dropped silently; DO answers ran 25–60% stale until ~12:40 and ~8% at 12:49, when the re-request issued in 20 s. *(Tier 2 site, master project section, unharvested.)*

### Wordfence "Disable Code Execution for Uploads" does nothing on a RunCloud hybrid webapp, so add a `<FilesMatch>` deny
**Symptom / When:** Wordfence → Firewall → "Disable Code Execution for Uploads directory" is on and `wp-content/uploads/.htaccess` holds Wordfence's block, yet a test `.php` dropped in `uploads/` still runs over HTTP (prints its output, 200).
**Why:** Wordfence writes `php_flag engine 0` inside `<IfModule mod_php*.c>` plus `AddHandler cgi-script .php …` / `Options -ExecCGI`. Those only work when PHP runs inside Apache. On RunCloud hybrid, Apache hands PHP to FPM through `proxy_fcgi` (a `SetHandler` in the vhost), so neither directive applies.
**Fix:** Append below Wordfence's markers (so a Wordfence settings save doesn't remove it), in `wp-content/uploads/.htaccess`:
```apache
<FilesMatch "(?i)\.(php\d?|phtml|phar|pht|phps)$">
	Require all denied
</FilesMatch>
```
Verify with throwaway probes (`.php`, `.PHP`, `.php7`, `.phtml`) → 403, removed in the same command, plus an image → 200. `.php` requests always reach Apache on hybrid (nginx doesn't serve them), so `.htaccess` is the right layer here (contrast the static-extension entry). Existing PHP in uploads that's `include`d by a plugin (e.g. Ultimate Addons' `smile_fonts/*/charmap.php`) is unaffected, since it isn't fetched over HTTP. Before turning it on, `find wp-content/uploads -iregex '.*\.\(php[0-9]?\|phtml\|phar\)'` and read what's there: a "no PHP in uploads" scan finding can be wrong.
**First seen:** NFHL (app-nfhl), 2026-11-11. A mailer probe file ran from `uploads/`; Wordfence's setting was then enabled and the probe still ran. *(Tier 2 site, master project section, unharvested.)*

### Merging live's changes into a staged copy without undoing the staging work: load the live dump beside it under a temporary table prefix
**Symptom / When:** Cutover day. The staged copy has weeks of work in its database (plugins removed, users pruned, cleanups), and the client kept editing live meanwhile: pages, uploads, plugin settings, a custom snippets table, form submissions. Re-importing live loses the staging work; REST shows only rendered HTML (no WPBakery/Bricks raw content or meta), and some changes (API endpoint settings, snippet tables) never touch posts at all.
**Fix:** Get a DB dump of live (a Duplicator archive works: extract only `dup-installer/dup_descriptors_*/db_dumps/*-dump.sql` into its own folder outside every webroot, mode 600). Rewrite the table prefix on DDL/insert lines only: `sed -E 's/^(CREATE TABLE IF NOT EXISTS|INSERT IGNORE INTO) \`wp_/\1 \`lv_/'` (check first that those are the only statements naming tables, and that no `lv_` tables exist). Import into the same database. Then diff in SQL: posts by `ID` + `post_modified`, new vs. changed; options by value with the domain normalized (unserialize, replace the live host, compare structures, print **keys only**, never values); custom tables row by row; form submissions after the copy's newest date; column lists of each table pair before any `INSERT … SELECT *`. Merge in **one transaction** after a fresh export: posts + postmeta (filter out meta from plugins you removed), revisions whose parent is merged, the plugin settings that actually changed. Re-apply staging decisions the copy overwrote (e.g. a page made Private). Download new uploads from the live URLs and check sizes against `_wp_attachment_metadata`. Verify by comparing rendered output **by table cell**, not whole-page hashes (core version differences change inline CSS/JS). Then `DROP` the `lv_` tables: they hold live's full user table.
**First seen:** NFHL (app-nfhl), 2026-11-11. Three weeks of live edits (8 pages, 2 PDFs, a season rollover in WPGetAPI endpoints and a PHP-snippets table, 7 WS Form entries) merged into a copy that had UMP and 151 users removed; standings matched live cell for cell (381 / 4,575 / 67). *(Tier 2 site, master project section, unharvested.)*

### Adding a second domain to a live RunCloud webapp means re-issuing its only cert, so give a redirect-only domain its own webapp
**Symptom / When:** A site needs an extra domain (an old `.org`, a typo domain, a legacy brand) that should 301 to the primary. Adding it to the primary webapp seems natural.
**Why:** A webapp has one LE cert, a SAN over every attached domain. Adding a domain doesn't add it to the existing cert; it takes delete → re-issue, which leaves the primary without HTTPS until the new order validates, and if the extra domain fails HTTP-01 (DNS still settling), the **whole** order fails and the primary stays down (see the DigitalOcean entry above).
**Fix:** A separate redirect-only webapp: `POST /servers/{id}/webapps/custom` (`stack: hybrid`, `processManager: ondemand`, `processManagerMaxChildren: 2`, `memoryLimit: 64`), the extra domain as primary and its `www` as an alias. **Delete RunCloud's default `index.html`** from the new webroot, or nginx answers `/` itself and the redirect never runs. Webroot holds only `.htaccess`:
```apache
RewriteEngine On
RewriteCond %{REQUEST_URI} !^/\.well-known/
RewriteRule ^ https://primary.example.com%{REQUEST_URI} [R=301,L]
```
Nonexistent static paths (`.png`, `.css`) fall through to Apache and redirect too. Leaving `/.well-known/` alone keeps HTTP-01 renewals working. Test with `--resolve` before the DNS flip, then flip only the A records (leave MX/TXT) and issue LE on that webapp alone. A failure there can't touch the primary's cert. Domain API note: the `redirection` enum is `none` / `www` / `non-www` (`www_to_non_www` → 422).
**First seen:** NFHL (app-nfhl → app-nfhl-org, mpd2025_01), 2026-11-11. `nationalfieldhockeyleague.org` (Google Workspace mail on it) moved off the old droplet the same afternoon the `.com` cert had been lost for an hour; the `.org` cert issued in 20 s on its own webapp. *(Tier 2 site, master project section, unharvested.)*

*⚠️ The entry below comes from the Millersburg Brewing (app-mbc25) closer, 2026-11-13, on jbm001. Tier 2, master project section, unharvested.*

### Headless Chromium on Ubuntu 20.04 (focal): the package names differ from 24.04, and Playwright's install error can be ignored
**Symptom / When:** You're following *"Headless Chrome on a RunCloud box without root"* (above the seam) on an older box, and `apt-get download` fails on the `…t64` package names. Or `npx playwright-core install chromium` prints a host-requirements stack trace and looks failed.
**Why:** The `t64` suffixes arrived with 24.04's 64-bit `time_t` transition, so 20.04 uses the plain names. Playwright's `validateHostRequirements` runs **after** the download and complains about the same missing libs, but the binary is already on disk. Also, `chromium-headless-shell` isn't a valid install target on Playwright 1.47.x. Use `chromium`.
**Fix:** On focal, with no root and everything in a tool dir:
```bash
npm i playwright-core@1.47.2
PLAYWRIGHT_BROWSERS_PATH=$PWD/browsers npx playwright-core install chromium   # ignore the trailing host-requirements error
apt-get download libatk1.0-0 libatk-bridge2.0-0 libxkbcommon0 libatspi2.0-0 libxcomposite1 libxdamage1 \
  libxfixes3 libxrandr2 libgbm1 libpango-1.0-0 libcairo2 libpangocairo-1.0-0 libpangoft2-1.0-0 libthai0 \
  libdatrie1 libpixman-1-0 libxcb-render0 libxcb-shm0 libwayland-server0 libfribidi0 libharfbuzz0b \
  libgraphite2-3 libxrender1 libxi6 libasound2 libcups2 libavahi-client3 libavahi-common3 libxshmfence1
for d in *.deb; do dpkg-deb -x "$d" libs; done
export LD_LIBRARY_PATH=$(find $PWD/libs -name '*.so*' -printf '%h\n' | sort -u | tr '\n' ':')
ldd browsers/chromium-*/chrome-linux/chrome | grep 'not found'   # expect nothing
```
That list cleared `ldd` in one pass (the first eleven are the direct misses, the rest are their deps). Launch with `executablePath` set to that `chrome` and `args: ['--no-sandbox']`.
**First seen:** Millersburg Brewing (app-mbc25, jbm001), 2026-11-13. Built to measure a cross-origin tap-list iframe (`03`, "A cross-origin embed iframe can't size itself"). Extends the above-seam entry; it doesn't conflict with it. *(Tier 2 site, master project section, unharvested.)*

### A WordPress site restored from a backup shares the original's Redis namespace, because RunCloud Hub's config travels in `wp-content/`
**Symptom:** A restored copy on a new domain renders links and images from the **original** domain although
`search-replace` reported success and the database holds no old URLs. `wp option get home` also returns the old value
after the replace.
**Why:** RunCloud Hub's object-cache drop-in builds every Redis key from `wp-content/rcwp-redis-config.php` (`domain` +
`prefix`), not from `WP_CACHE_KEY_SALT`. A Duplicator package or a files tarball carries that file, so the copy reads and
writes the **original site's namespace**. The copy serves the original's cached objects, and the original (if it ever takes
traffic again, e.g. a rollback) can serve the copy's. Setting a new `WP_CACHE_KEY_SALT` changes nothing.
**Fix:** In the copy, before it takes traffic: run `wp cache flush` once (it's **selective** by default and clears only
that `domain:prefix` namespace, not the whole Redis DB; check `RCWP_REDIS_SELECTIVE_FLUSH` isn't set to false), then edit
`rcwp-redis-config.php` to the copy's own domain and a fresh 14-hex prefix. Confirm with
`wp eval 'global $wp_object_cache; $r=new ReflectionProperty($wp_object_cache,"selective_key"); $r->setAccessible(true); echo $r->getValue($wp_object_cache);'`
on both webapps: the namespaces must differ. Found 11/14/2026 restoring a retired site as a test fixture.
**Same restore, also check:** Duplicator Pro's **schedules and storage credentials** come along too. With cron off they
shouldn't fire, but if one did, the copy would push into the original's remote storage, where retention can rotate out
real backups. Deactivate them in the copy (`ScheduleEntity::getAll()` → `setActive(false)` → `save()`). And
`POST /servers/{id}/webapps/wordpress` needs `name`, `domainName`, `siteTitle`, `adminUsername`, `password`,
`adminEmail` (plus `user`, `phpVersion`, `stack`, `stackMode`); a webapp of type `wordpress` comes with `open_basedir`
already set to its own folder. `POST …/ssl` needs `provider`, `enableHttp`, `enableHsts` (`authorizationMethod: http-01`
issues in about 20 s once DNS resolves).

### A dead mail key behind a custom WordPress transport fails silently; the form plugin keeps saving, nobody gets the email
**Symptom / When:** A client's form notifications stop with no error anywhere. The form plugin (WS Form here) keeps saving submissions, so the admin looks healthy; Mailgun's events log shows nothing at all (no `failed`, because nothing authenticated).
**Why:** A `pre_wp_mail` transport (a custom plugin or mu-plugin posting to the Mailgun API) returns `false` and fires `wp_mail_failed` on a non-200, and nothing listens to that hook, so a 401 from a revoked or rotated key vanishes. "Accepted" is never reached, so Mailgun has no record either.
**Fix:** Test the key itself, read-only: a send-only domain key can only POST, so use a drop-mode send (`X-Mailgun-Drop-Message: yes`, see the Mailgun verify entry) or, with an account key, `GET /v4/domains/<domain>`. If the key 401s but another key on the account can send for the domain, the domain is fine and only the key is dead: create a new **domain sending key** (Mailgun → Sending → Domain settings → Sending API keys) and replace it in one place. Then count submissions since the last delivered event and tell the client what they missed. For a transport you write, log `wp_mail_failed` (`error_log` is enough) so the next failure is visible.
**First seen:** Decades, 2026-11-16 — found during a flat-site rebuild when the new form failed on staging with the old site's key; the WordPress site had saved 79 submissions in six weeks (booking requests most days) with none in Mailgun's log. *(master project section, unharvested.)*

### An optimizer's stale "used CSS" snapshot makes the live site first-paint unstyled until someone interacts
**Symptom / When:** Headless captures (and Googlebot/Lighthouse) show a giant logo, an unstyled nav and browser-default forms; a human who scrolls sees the site snap into shape. The page HTML loads a `…/cache/perfmatters/<host>/css/page-<id>.used.css` and every real stylesheet as `<link data-pmdelayedstyle=…>`.
**Why:** Perfmatters "Remove Unused CSS" serves a per-page snapshot and delays the full stylesheets until the first user interaction. The snapshot is only rebuilt when the cache is cleared; after a builder update changed class names, the January snapshot no longer matched June's markup.
**Fix:** Clear Perfmatters' used-CSS cache after any builder or framework update (Perfmatters → Tools, or delete `wp-content/cache/perfmatters/`), then check a page with a capture that does **not** interact. Captures meant to show the real design need a mouse move or wheel event first (`~/tools/browser/shot` does this since 11/16/2026).
**First seen:** Decades, 2026-11-16 — snapshot dated 01/27/2026, a Bricks update in June; the live site had been first-painting broken for months. *(master project section, unharvested.)*

### `until ! pgrep -f <script>` never ends: the loop's own command line contains the pattern
**Symptom / When:** A wait loop like `while pgrep -f build-images.mjs >/dev/null; do sleep 5; done` runs until the tool's timeout, long after the job finished.
**Why:** `pgrep -f` matches full command lines, and the shell running the loop has the pattern in its own (`bash -c "while pgrep -f build-images.mjs …"`).
**Fix:** Wait on an output instead (`until [ -f <the file the job writes last> ]`), or exclude yourself: `pgrep -f '[b]uild-images.mjs'` (the bracket keeps the pattern from matching its own text). In Claude Code, prefer `run_in_background` with a command that exits, and let the completion notice arrive.
**First seen:** Decades, 2026-11-16 — two waiters sat for 10 minutes each on an image build that had finished. *(master project section, unharvested.)*

*⚠️ The two entries below come from the EA Millwork (app-eacm, flat PHP rebuild) closer, 2026-11-19, on parkshere2022. Tier 2, no project knowledgebase copy, so master project section, unharvested. The second extends an established entry rather than editing it — reconcile at harvest.*

### RunCloud — in basic SSL mode a cert POSTed to `…/domains/{d}/ssl` records `validUntil` and never deploys
**Symptom / When:** Let's Encrypt via `POST …/webapps/{w}/domains/{d}/ssl` returns an id, and `GET` soon shows a real `validUntil` — but nginx keeps serving another site's cert for that hostname. `/etc/nginx-rc/conf.d/<app>.ssl.d/` stays empty, the domain's conf has no `listen 443`, and the activity log (`GET /servers/{s}/logs`) never says "Successfully deployed SSL". Deleting and re-posting at the same endpoint repeats it.
**Why:** The webapp is in **basic** SSL mode (`GET …/webapps/{w}/ssl/advanced` → `"advancedSSL": false`), where SSL belongs to the webapp, not to each domain. The domain-level record is accepted and even issued, but nothing deploys it.
**Fix:** Check the mode first. In basic mode, `DELETE` the domain-level record, then `POST …/webapps/{w}/ssl` `{"provider":"letsencrypt","environment":"live","authorizationMethod":"http-01","enableHttp":false,"enableHsts":false}`. It covers every domain on the webapp, so after adding or removing a domain, delete + re-`POST` it. Verify on the box with `openssl s_client -connect <ip>:443 -servername <host>`, not the API.
**First seen:** EA Millwork flat rebuild (app-eacm), 2026-11-19 — two staging certs sat "valid" for 45+ minutes without deploying; the webapp-level issue was live in 30 s, and the production cutover's in 18 s. *(master project section, unharvested.)*

### RunCloud's placeholder `index.html` also ships with `/webapps/custom` (flat sites) — extends the established entry
**Symptom / When:** A flat PHP site's home page serves "Welcome to RunCloud" although `public/index.php` renders fine from the CLI; every status-code check passes.
**Why:** Same mechanism as the established *"a new webapp ships an `index.html` that SHADOWS your `index.php`"*: creation drops `index.html` into the public path. That entry's incident was a WordPress install; custom webapps get it too.
**Fix:** Delete `public/index.html` at scaffold; check the rendered `<title>`, not the code. Now a step in `flatsite.md` → Staging. At harvest, fold this into the established entry.
**First seen:** EA Millwork flat rebuild (app-eacm), 2026-11-19 — the build's home page sat behind it until a smoke test read the `<title>`. *(master project section, unharvested.)*

### rsync `--exclude='upgrade/'` (unanchored) also skips every plugin's `upgrade/` and `cache/` subfolder, and WordPress fatals
**Symptom / When:** Pulling `wp-content` from an old host with excludes meant for top-level leftovers (`cache/`, `upgrade/`, `*.log`). The rsync reports success, the DB imports, and then every request and every WP-CLI call dies: `Class "Elementor\Core\Upgrade\Manager" not found`.
**Why:** An rsync exclude without a leading `/` matches that name **at any depth**. `upgrade/` also matched `plugins/elementor/core/upgrade/`, and `cache/` matched library folders inside plugins (404 Post SMTP files). Nothing in the output says a plugin folder was skipped.
**Fix:** Anchor excludes to the transfer root: `--exclude='/cache/' --exclude='/upgrade/' --exclude='/wflogs/'`. If it already happened, rerun the same rsync with anchored excludes and `--itemize-changes`; the `>f` lines are what was missing (`grep -c '^>f'`).
**First seen:** Nativity Worcester (app-nativity, mpd2026), 2026-11-18. 431 files missing (Post SMTP 404, Elementor 7, Elementor Pro 2, Duplicator 4); fixed by the anchored re-sync. *(Migration, master project section, unharvested.)*

### Cloudflare "Import DNS records" (BIND file) proxied every proxyable record, including `ssh`/`ftp`/`mysql` and Google Sites CNAMEs
**Symptom / When:** Importing a zone copied from the old DNS host before a nameserver switch, under a gray-cloud-first plan. Every A/CNAME came in **proxied** (TTL auto): `ssh.`, `ftp.`, `mysql.` (non-HTTP, which the proxy doesn't carry), Google Sites `ghs.googlehosted.com` CNAMEs (Google can't issue certs behind it), Mailgun `email.mg` tracking, apex and `www`.
**Why:** The import dialog has a "Proxy imported DNS records" option, and it ended up on. The import result doesn't make the proxy state obvious. After the nameserver switch, those services break while the website still looks fine.
**Fix:** Before the nameserver switch, list the zone with `dns_records?proxied=true` and `PATCH {"proxied":false,"ttl":60}` each one (DNS Edit scope is enough). Then diff answers from the assigned Cloudflare nameserver against the old host for every record (`dig +short <name> <type> @<cf-ns>` vs `@<old-ns>`) before touching the registrar. Also: the old host may refuse AXFR (DreamHost does), so build the BIND file by querying its nameserver name by name (apex types, ~70 common hostnames, DKIM selectors at the apex **and** on the mail subdomain), and have the client check it against the old panel.
**First seen:** Nativity Worcester, 2026-11-18. 10 of 21 records proxied on import; all set back before the switch; zone went active with identical answers. *(Migration, master project section, unharvested.)*

### A staging copy of a site with an API mailer (Mailgun/Post SMTP) sends real mail; block `wp_mail` by host, not by a flag
**Symptom / When:** A live DB lands on staging carrying the live mailer's API keys. Any form test, password reset or cron notice on staging emails real staff from the real domain. Scheduled backups (Duplicator Pro) would likewise push staging archives into the live remote storage and could rotate out real ones.
**Why:** Mailer and backup settings live in the DB and come over with the copy. There's no local MTA to fail safely; the API works from anywhere.
**Fix:** Before the import, drop an mu-plugin that hooks `pre_wp_mail` (priority 1), returns `true` and logs the drop **unless `home_url()`'s host is the live domain**. It switches itself off at cutover even if nobody remembers to remove it, and forms still show success. Deactivate the backup plugin on staging (`wp plugin deactivate duplicator-pro`) and put "reactivate at cutover" on the cutover list. Set `WP_ENVIRONMENT_TYPE` to `staging`.
**First seen:** Nativity Worcester, 2026-11-18 (`wp-content/mu-plugins/mpd-staging-mail-block.php`). *(Migration, master project section, unharvested.)*

### RunCloud `/webapps/wordpress` webapp came up with autoSSL **off**; no cert ever arrives on its own
**Symptom / When:** A new webapp, staging DNS pointed at the box, and you wait for the automatic Let's Encrypt cert. `GET …/webapps/{w}/ssl` keeps saying `SSL not installed!` and the server log has no SSL entry.
**Why:** `GET …/ssl/advanced` returned `{"advancedSSL":false,"autoSSL":false}`. The entry above about adding a domain under advanced SSL describes webapps where both are `true`; it isn't a box-wide default. The handoff had assumed it was on.
**Fix:** Read `…/ssl/advanced` the day a webapp is created. If `autoSSL` is false, `POST …/ssl` with the Let's Encrypt body once DNS resolves to the box. This one issued in ~40 s.
**First seen:** Nativity Worcester (mpd2026), 2026-11-18. *(Migration, master project section, unharvested.)*

### RunCloud OpenLiteSpeed: logs are flat in `~/logs/`, the error log has no PHP errors, and a webroot `.sql` is served as a 200
**Symptom / When:** Checking a site for errors after updates. `logs/apache2/` doesn't exist, and the `<app>_error.log` you do find holds only static-file `PATH_INFO` lines, months old. So you report "no errors" without having seen any PHP output.
**Why:** On RunCloud's OLS stack, logs are `/home/runcloud/logs/<app>_{error,access}.log` (no `apache2/`/`nginx/` subdirectories). The error log is OLS's own and doesn't receive PHP errors. PHP `log_errors` is on with no `error_log` path set. Extends the established hybrid entry *"PHP `error_log()` lands in the apache2 dir"*, which is hybrid-only. Separately, OLS serves a `.sql` file in the webroot directly (`text/x-sql`, 200), the same exposure as the hybrid `.sql` → Apache case.
**Fix:** Identify the stack first (`ls -d ~/logs/apache2` vs. flat files). On OLS, to see PHP errors, temporarily point `WP_DEBUG_LOG` at a path outside the webroot (`WP_DEBUG_DISPLAY` false), crawl, revert. Otherwise state the check as "rendered output only." Sweep the webroot for `*.sql`, `*info.php`, diag folders at every first session on a box that came over from local dev, and check `<app>_access.log` (and `.gz` rotations) for downloads before moving them.
**First seen:** Sheer Professionals (app-sheer), 2026-11-30. A March 9 `backup-pre-perfmatters.sql` (users table) and `local-phpinfo.php` were both live at 200. Logs only reached back to October 18 (no downloads seen). Moved to `~/backups/`, 404 verified. *(Tier 2 site, master project section, unharvested.)*

### OpenLiteSpeed keeps serving a small static file after `chmod 600`, intermittently, and a cache-buster doesn't bypass it
**Symptom / When:** You lock an exposed file with `chmod 600` (the established OLS control, see "Moving a hybrid build to an OpenLiteSpeed box") and verify with `?cb=$RANDOM`. Most files go 403. A few small ones keep returning **200 on some requests and 403 on others**, on the same URL.
**Why:** OLS caches small static files in memory, **per worker process**. A cached entry is revalidated on size/mtime, and chmod changes only ctime, so a worker holding a copy keeps serving it until its entry expires. Query strings don't bypass this cache. Seen on files of 0–2.5 KB. Larger files went 403 at once.
**Fix:** After any chmod-based lock, `touch -c` the locked files (or at least everything under ~64 KB), then probe each URL **several times** (6× here). One 403 proves nothing while workers disagree. `curl -r 0-0` keeps repeated probes of big archives cheap.
**First seen:** app-sheer box webroot sweep, 2026-11-30. 5 of 214 paths flapped 200/403 after chmod; after `touch` on 175 small files, 1,050 probes showed no leaks. *(Tier 2 box, master project section, unharvested.)*

### Pulling a site off ServerPilot onto RunCloud: the user's `~/tmp` is read-only, users can't see each other, and the backups folder's `.htaccess` won't carry
**Symptom / When:** Migrating a WordPress site from a ServerPilot server with SSH as the app's system user. `wp db export ~/tmp/x.sql` fails with `mysqldump: Can't create/write to file … (OS errno 13)`, and `ls -d /srv/users/*/apps/*` from another system user returns "No such file or directory," which reads like a missing site.
**Why:** ServerPilot keeps apps at `/srv/users/<sysuser>/apps/<app>/public` and closes each user's home to the others (`/srv/users/` itself is unreadable), so the site is invisible from any other account. Its per-user `~/tmp` isn't writable by the user. The sysuser has WP-CLI (`/usr/bin/wp`) and rsync but no sudo. Logs live under `~/log/<app>/`.
**Fix:** Log in as the app's own sysuser (the panel's Apps list shows it). Stream the dump so it never lands on the old disk: `( umask 077; ssh <sysuser>@<ip> 'cd ~/apps/<app>/public && wp db export -' > ~/backups/<app>/db.sql )`. Pull files with `rsync -a --delete`, excluding `wp-config.php` and old backup or cache folders. **Keep `wp-content/wflogs/`**: without it, Wordfence prints a WAF "file read failed" warning on every WP-CLI call. Build the new `wp-config.php` from the old one (it keeps salts and any plugin encryption keys like `DUPLICATOR_AUTH_KEY`), swapping in RunCloud's DB credentials and `WP_CACHE_KEY_SALT`. On an OLS target, the deny `.htaccess` files in `updraft/` and `duplicator-backups/` stop protecting anything (see the OLS entries above), so leave old archives behind. Read the old box's access log for post-switch traffic **before** it's decommissioned: here the droplet went dark within minutes of the go-ahead and that check never ran.
For a user pasting an SSH key into a terminal: the long line wrapped on copy and broke (`syntax error near unexpected token newline`). Split the key body into two shell variables (`A=…`, `B=…`, then `echo "ssh-ed25519 $A$B" >> ~/.ssh/authorized_keys`) and have them `tail -1` the file back.
**First seen:** Spicertown (app-spicertown, jbm002), 2026-12-03. Homeo + Elementor site, ServerPilot droplet to RunCloud OLS, same domain, no search-replace. *(Tier 2 site, master project section, unharvested.)*

### RunCloud: `WP_DEBUG_LOG` "outside the webroot" means `/tmp` — `open_basedir` allows nothing else
**Symptom / When:** Following the OLS entry above ("point `WP_DEBUG_LOG` at a path outside the webroot") and choosing `~/backups/<app>/` or `~/logs/`. PHP can't write there, and the log just doesn't appear.
**Why:** A RunCloud `wordpress` webapp's `open_basedir` is `<webapp root>:/var/lib/php/session:/tmp` (read it with `GET …/webapps/{w}/settings`, `openBasedir`). `/tmp` is the only writable path outside the webroot.
**Fix:** `cp -p wp-config.php ~/backups/<app>/wp-config.pre-debug.php`, then `wp config set` `WP_DEBUG true`, `WP_DEBUG_DISPLAY false`, `WP_DEBUG_LOG "'/tmp/<app>-debug.log'"` (all `--raw`), crawl, restore the copy (exact revert, no stray constants), wait out lsphp's 60 s opcache window, load a page and confirm no new log, then archive the log to `~/backups/` and delete it from `/tmp`. Auto mode blocks the `wp-config.php` edit until Michael approves it in the session. Ask up front instead of finding out mid-task. To split old warnings from new ones on a PHP upgrade: "Undefined array key" has been a Warning since 8.0, while "Creation of dynamic property" deprecations are new in 8.2.
**First seen:** Spicertown (app-spicertown), 2026-12-03, PHP 8.0 → 8.3 check: 9,393 entries, all pre-existing or deprecations from a theme-bundled Redux. *(Tier 2 site, master project section, unharvested.)*

*⚠️ The three entries below come from La Rocka! USA (app-larockaus, parkshere2022), a live Tier 2 site with no project knowledgebase copy. Unharvested and unreviewed, same bar as the PAWS block above.*

### RunCloud Hub: the API `runcache/purge-all` returns 200 and purges nothing — `wp runcloud-hub purgeall` is the real purge
**Symptom / When:** After a theme switch on a site running the **RunCloud Hub plugin (1.4.10)**, `POST /servers/{id}/webapps/{w}/runcache/purge-all` answers `200 {"message":"Purge all cache will happen shortly!"}`. Minutes later, requests without a query string still get the old pages, labeled `x-runcloud-cache: HIT` and even `MISS`, while `?cb=` requests show the new site. A second API purge changes nothing.
**Why:** Not traced. The global note that this endpoint is the way to purge was verified on a **RunCache** site (`page_cache_type runcloud-native`, TAB). On a Hub site, `GET …/runcache` already 404s, which is the tell that the endpoint isn't wired to Hub. The `MISS` label on a stale page means a `MISS` proves nothing either.
**Fix:** On Hub sites, purge from inside WordPress: `wp runcloud-hub purgeall`. It took effect on the next request. Verify **without** a cache-buster by grepping the served HTML for something only the new build contains (an old theme's asset path is the easy one). Don't trust the response header or the API status code. A site that has only ever been "purged" by API has probably never been purged.
**First seen:** La Rocka! USA, 2026-12-10, Elementor → classic theme cutover. Old Elementor pages, with Elementor CSS that now 404'd, kept serving for several minutes after two API purges. One `wp runcloud-hub purgeall` cleared them. The Phase 0 note "`runcache/purge-all` returns 200" had been recorded as working without a no-cb check.

### WordPress 7.2 installs a new bundled theme, Ipsum, on update — even on a site that deleted every default theme
**Symptom / When:** After a core update to 7.2, `wp theme list` shows an unfamiliar inactive theme `ipsum` that isn't in the pre-update backup. On a site with a security history, that looks like a planted theme.
**Why:** Ipsum (Author "the WordPress team", Requires 7.2) is 7.2's new default: `WP_DEFAULT_THEME` is `ipsum` in `wp-includes/default-constants.php`, and `update-core.php` lists `'themes/ipsum/' => '7.2'` in its new-bundled files. It's copied in whenever the update crosses 7.2. It came back on a site where it had been deleted minutes earlier, when a second webapp was updated from 7.0.9.
**Fix:** Confirm it's stock, then delete it if the site keeps no default theme: the mtime matches the update minute, `wp core verify-checksums` passes, and there are no exec or obfuscation patterns in its PHP. The cost of deleting it: with no default theme installed, WordPress has nothing to fall back to if the active theme breaks, so a classic-theme site should only take theme changes via staging first.
**First seen:** La Rocka! USA, 2026-12-10 — the owner updated core to 7.2, and the theme appeared on production at the update time; staging grew it again on its own 7.2 update.

### wp2shell (CVE-2026-63030) — what a contained hit looks like, and the indicators to sweep a fleet for
**Symptom / When:** A Phase 0 review lists an inactive plugin named like `security-headers-manager-<6 hex>` as cruft, and `wp user list` has an administrator `wpsvc_<hex>` with an `@wordpress-svc.internal` email. Sucuri's audit log attributes that user's creation to the site's **first real administrator**, which reads like a stolen admin password.
**Why:** It's the WordPress core batch-route bug (CVE-2026-63030, chained with the SQLi CVE-2026-60137), fixed in 7.0.2 / 6.9.5 on 07/17/2026 and mass-exploited within days. A burst of `POST /wp-json/batch/v1` (207) re-runs a rejected create-user request **as the first administrator**. That's why the audit log blames that account: its credentials were never used. The new admin then logged in, uploaded the webshell plugin (a token-gated `?c=` command runner, never activated) and called it directly.
**Fix / sweep:** Indicators: users with `@wordpress-svc.internal` emails or `wpsvc_` logins, plugin folders `security-headers-manager-*`, and nginx `POST /wp-json/batch/v1` bursts from cloud IPs around 07/18–07/21/2026. Containment that held here: the default `wp-content/.htaccess` PHP deny (direct calls 403'd) plus the pool's `disable_functions` (every exec function it tried). Response: delete the user, move the plugin folder out of the webroot as evidence, shuffle salts, rotate every credential stored in the DB (the chain includes SQLi, so treat the whole DB as read), and check core is ≥ 7.0.2. Later `batch/v1` 207s on a patched core are failed retries, not new activity.
**First seen:** La Rocka! USA, found 2026-12-10, hit 07/19/2026 06:30 UTC, 2 days before the site got 7.0.2. The UK sister site and the 13 other webapps on the box were clean. **Not yet swept fleet-wide.**

*Re-hit, not a new entry: "tools create `664`" (MMHN addendum above the seam). La Rocka! USA + UK, 2026-12-10: the project `CLAUDE.md` in each webroot (incident write-up included) served 200 as `text/plain` straight from nginx, so `.htaccess` couldn't help; `chmod 600` → 403. Bots were already probing `/CLAUDE.md` by name (10/28, 12/07). Candidate for the closer checklist: `stat -c %a CLAUDE.md` must read 600 on any webroot-hosted canon.*

*Same re-hit, **OpenLiteSpeed**, jbm001, 2026-12-10: three of nine webroots served `CLAUDE.md` as a static file (`664` → **200** `application/octet-stream`): mbc25 (plus its `docs/*.md`), app-morristow and expert-t. `chmod 600` → 403 on all of them. Allow a few seconds, though: morristow answered 200 once more right after the chmod, then 403. mbc25's copy had been **downloaded by a third party on 2026-12-05** (`46.151.182.7`, by name, the whole file) and held a ShortPixel API key, which now needs rotating. So the closer check is worth adding to `00`: `stat -c %a CLAUDE.md docs/*.md` must read 600, and a curl of `/CLAUDE.md` must not return 200. Better still, sweep the whole box, since one session found two other sites exposed. Keep secrets out of CLAUDE.md regardless.*

*Re-hit, not a new entry: "`umask 077` for a backup leaks into a Bricks CSS regen" (above). Same failure with **WS Form**: a `wp eval-file` import that ran under a shell-wide `umask 077` (set for a backup earlier in the command) wrote WS Form's compiled CSS as `600`, so the files returned 403 and the live contact form lost its styling for ~6 minutes. La Rocka! UK, 2026-12-10. The fix is the same: subshell the umask, or `chmod 644` the plugin's upload dir afterward. It applies to any plugin that compiles assets.*

*⚠️ The three entries below come from La Rocka! UK/USA (parkshere2022), same project and status as the block above.*

### Mailgun: a key the owner reports as revoked can still be live — retest every old key and expect 401
**Symptom / When:** After a key rotation, the owner says the old keys are revoked. A testmode send with each old key still returns `200`.
**Why:** Not pinned down. The first revocation evidently targeted something other than the keys in use. Both old keys could also `GET /v3/domains/<d>`, but so could the new domain sending keys, so that test doesn't tell an account key from a sending key.
**Fix:** Keep each old key readable in a 600 backup until it's verified dead. After revocation: `curl -s -o /dev/null -w '%{http_code}' --user "api:$OLD" https://api.mailgun.net/v3/<domain>/messages --form-string from=t@<domain> --form-string to=<owner> --form-string subject=t --form-string text=t --form-string o:testmode=yes` must read `401`, and the same call with the new key `200`. Record both results.
**First seen:** La Rocka! USA + UK, 2026-12-10: both old keys `200` after the first "revoked", both `401` after the second pass.

### Deleting a webapp leaves its DNS record pointing at the box — the hostname lands on another client's site
**Symptom / When:** After `DELETE /servers/{id}/webapps/{w}` (which also removes the webapp's database and DB user: verified by re-listing `/databases` and `/databaseusers`), `https://<deleted host>/` answers with another site's certificate and a 301 to that site.
**Why:** nginx's catch-all server on the box takes any hostname it no longer has a vhost for. On parkshere2022 that's Clemente's, so `staging.larockausa.com` redirected to clementeworcester.com.
**Fix:** Treat the DNS record as part of the delete: remove it the same day, then confirm with `dig +short A <host> @<authoritative ns>` returning nothing. Until then the hostname shows a cert warning and someone else's site.
**First seen:** La Rocka! USA + UK staging sites, deleted 2026-12-10; DNS removed by Michael the same day.

### Post SMTP's "prevent sender override" hides the site's real From — read it before choosing `MPD_MAIL_FROM`
**Symptom / When:** Planning a Post SMTP → `mpd-mailgun-mailer` move. Post SMTP's logs show every message From one address, so it looks like the site's sender.
**Why:** With `prevent_sender_email_override` / `prevent_sender_name_override` on, Post SMTP rewrites every From to its `sender_email` / `sender_name`. On La Rocka! UK that was `noreply@larockausa.com` (the **US** domain, DMARC `p=quarantine`) sent through `mailer.larockauk.com`, so UK mail was DMARC-misaligned for months while Mailgun showed only `delivered`. WooCommerce's own From underneath was `joe@larockausa.com`, also off-domain.
**Fix:** Read `postman_options` (`sender_email`, `sender_name`, both `prevent_*` flags) and `woocommerce_email_from_*` before cutover. When the real From isn't on the sending domain, set `MPD_MAIL_FROM` to an address on it (the mailer moves the original From to Reply-To). Check the store's From name too: UK still said "La Rocka! USA".
**First seen:** La Rocka! UK, 2026-12-10. Fixed with `MPD_MAIL_FROM=noreply@larockauk.com`; real contact mail delivered `250` with the submitter as Reply-To.

### LiteSpeed Cache 7.9.4+ strips `utm*`/`gclid`/`fbclid`/`_ga` from the request before WordPress runs — redirects stop carrying campaign tags
**Symptom / When:** After updating LiteSpeed Cache to 7.9.4, a PHP 301 map that appends the incoming query string (old-site URLs → new pages) loses UTM tags: `/volunteer?utm_source=flyer` → `/get-involved/volunteer/` with no `?utm_source`. Other parameters still pass (`?foo=bar` is kept), so the map looks only partly broken. A redirect verifier with a UTM case drops one row.
**Why:** 7.9.4 changelog: "Drop Query String now strips its arguments from the request too." `Core::_drop_query_strings()` (`src/core.cls.php`) runs early on front-end GET/HEAD and removes every `cache-drop_qs` parameter (default `fbclid`, `gclid`, `utm*`, `_ga`) from `$_SERVER['REQUEST_URI']`, `QUERY_STRING`, `$_GET` and `$_REQUEST`, so the cached page can't depend on them. Any plugin reading `REQUEST_URI` after that sees the stripped URL. Landing pages are unaffected for analytics, because GA4 reads the browser URL. Only server-side redirects lose the tags.
**Fix:** Decide per site. (a) Accept it when the redirected URLs carry little campaign traffic. (b) A must-use plugin that saves the original `REQUEST_URI` (mu-plugins load before LiteSpeed's init) and have the redirect code read that copy. (c) Remove `utm*` from Drop Query String (`wp litespeed-option set cache-drop_qs …`), at the cost of one cache entry per campaign value. Check `wp litespeed-option get cache-drop_qs` before blaming the redirect code.
**First seen:** WCDP (app-wcdems, jbm001), 2026-12-10, LiteSpeed Cache 7.9.3 → 7.9.4. `redirect-verify.sh` went 30/30 → 29/30 on its UTM row; Michael chose (a). *(Tier 2 site, master project section, unharvested.)*

### Revoking the cross-box migration key freezes the production canon at its last push
**Symptom / When:** Months after go-live, the dev or staging webapp that held the build canon is to be decommissioned (`00`, After the harvest, rule 3). Its `CLAUDE.md` and `docs/` carry edits made **after** the copy pushed to production, and nothing can confirm whether production has them, because the key that pushed them was revoked at handoff.
**Why:** At cutover the canon is copied to production early in the session, then the same session keeps working: the closer appends to `CLAUDE.md`, the harvest stamps banners on the accumulators and writes its review sheet. The handoff checklist revokes the scoped migration key in that same close. The two steps are each correct, but in that order the production copy is frozen at the first push, and the box that holds the newer files has lost its only route to check or fix it.
**Fix:** Make **the final canon re-push the last step before the key revoke**, and verify it on the far side while the key still works:
```bash
rsync -t --chmod=D700,F600 CLAUDE.md <alias>:webapps/<prod-app>/
rsync -rt --chmod=D700,F600 docs/ <alias>:webapps/<prod-app>/docs/
ssh <alias> 'cd webapps/<prod-app> && sha256sum CLAUDE.md' ; sha256sum CLAUDE.md   # must match
```
If the key is already gone, include a `CLAUDE.md` + `docs/` tarball in the decommission archive, and record that production's copy is unverified, so it can be reconciled from a box that still has access.
**First seen:** WCDP, 2026-12-13 — the dev webapp was being deleted. Its `CLAUDE.md` and harvest files post-dated the production push by two to three hours on the 09-30 launch day, and the migration key had been revoked in that same close. Covered by archiving the final canon with the webapp; production's copy is still unverified.
