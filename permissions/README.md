# Phase gate — permission tiers

Three project phases, one file each. The doctrine lives in `knowledgebase/00-operating-rules.md`
(read protocol step 3, and "Changing phase mid-session"). This directory is the enforcement layer.

## How the layers stack

Claude Code project settings can only **tighten**, never loosen:

- `defaultMode: "auto"` is ignored from `.claude/settings.json` and `.claude/settings.local.json`
  (v2.1.142+), and the whole `autoMode` block is not read from project settings at all (v2.1.207+).
  A repo cannot grant itself auto mode. By design.
- `defaultMode: "plan"` and `"acceptEdits"` **do** work from project settings and override the
  user-level default.
- `ask` and `deny` rules merge across every scope, and deny/ask beat allow regardless of origin.

So: **user settings are the sprint, project settings are the brake.**

| Layer | File | Carries |
|---|---|---|
| Baseline | `~/.claude/settings.json` | `defaultMode: auto`, `autoMode.environment`, never-ever denies |
| Gate | `<project>/.claude/settings.json` | one of the tier files below |

These tier files are pure restriction (`ask` + `deny` + `defaultMode`), so they apply without a
workspace trust dialog. Only `allow` rules and `additionalDirectories` require trust.

## The tiers

| Phase | File | Effect |
|---|---|---|
| `DEV` | *(none)* | Inherits auto. Sprints. `set-phase.sh` removes any stale file. |
| `STAGING` | `staging.settings.json` | Auto mode, `ask` on twelve destructive WP-CLI forms. |
| `STAGING+TXN` | `staging-txn.settings.json` | As STAGING, plus `deny` on Woo, Action Scheduler and manual cron runs. A staging site pointed at a live gateway can email real customers and fire real webhooks; the scheduler is the thing that does it. |
| `LIVE` | `live.settings.json` | Starts in **plan mode**. `ask` on write verbs, `deny` on the three irreversible DB commands. The same rules again for `wp-remote`, plus remote post/option/config gates and `ask` on `ssh`, `scp`, `sftp` and `rsync`. |
| `LIVE+TXN` | `live-txn.settings.json` | As LIVE, plus `deny` on users, post deletes, Woo and Action Scheduler, local and `wp-remote` alike. Option writes (`update`, `delete`, `patch`, `add`) are `ask`, as in LIVE, since 2026-12-03. |

Unmarked project → LIVE. Fail closed.

## Choices worth knowing

- **`wp db export` and `wp db query` are deliberately not in STAGING's ask list**, and export is
  absent from LIVE's. Export is the safe one; prompting on it trains you to click through.
- **`Bash(wp db *)` is never used as a single rule** for the same reason. Enumerated forms only.
- **No `curl` argument rules.** Bash patterns that try to constrain arguments are fragile: options
  before the URL, protocol swaps, redirects and variables all slip past. Panel-API restrictions
  belong in `autoMode.soft_deny` prose, where the classifier reads intent rather than string shape.
- **LIVE gates write verbs, not whole command groups.** `plugin`, `theme`, `core`, `user`, `site` and
  `rewrite` are enumerated by verb (`plugin install|update|activate|…`, `core update|update-db|…`), so
  `list`, `get`, `version`, `status` and `verify-checksums` run without a prompt, locally and remotely.
  Same click-through reasoning as `db export`. Exceptions that still prompt on reads: `db query` and
  `eval`/`eval-file`, which can't be told apart from writes by pattern, and `wp config *`, whose
  `get`/`list` print DB credentials. LIVE+TXN keeps `user` as a blanket `deny` (local and remote);
  it isn't narrowed.
- **Option writes are `ask` on LIVE+TXN, not `deny` (changed 2026-12-03).** A `deny` can't be lifted by
  anything said in the session, so every site-setting change (a site title, an email footer, cleaning up a
  removed plugin's leftovers) had to be handed to Michael as a script to paste. Worse, the denial pushed
  sessions toward wrapping `update_option()` in `wp eval-file`, which the auto-mode classifier rightly
  blocks as getting around the gate. With `ask`, Claude Code shows the exact command and Michael approves
  or rejects that one call. Approval is per command, not a standing chat permission. What stays `deny` on
  a payments site is what can reach customers or money, or can't be undone: `user`, `wc`,
  `action-scheduler`, `post delete`, `db drop|reset`, `site empty`. Found on app-mpdclient (Brand 2.0
  rollout), when three one-line option writes each needed a hand-off.
- **`wp config *` is in `ask` because `Edit(**/wp-config.php)` can't see it.** `wp config set` rewrites
  the file from a Bash call, which the Edit rule never matches.
- **LIVE gates the remote path too.** A Mac session reaches production through `wp-remote <alias> …`
  and `ssh <host> …`, and none of the `Bash(wp …)` rules match either one: before this, a LIVE
  project's gate covered only its Local clone, and the live box was guarded by plan mode alone.
  `wp-remote` mirrors the local `ask`/`deny` lists as `Bash(wp-remote * <subcommand> *)` (the alias
  is the wildcard), and adds remote-only gates on `post meta update|delete|patch`, `post update`,
  `post create` — content writes that the local list leaves alone so on-box Bricks builds (which
  live on `post meta update`) aren't slowed. `option patch` and `option add` are `ask` both locally and
  remotely (local added 2026-12-03; before that they had no rule at all and ran unprompted). Plus `eval`, `eval-file` and
  `--shell`, which run arbitrary code.
  `ssh`, `scp`, `sftp` and `rsync` get a **blanket** `ask`: a raw shell command can't be classified by
  pattern (see the `curl` note), and `rsync` looks the same pushing as it does pulling. That's
  noisier during planning; it's the price of a box with no other brake. Found 2026-10-10, when a
  LIVE session moved files out of a production docroot over `ssh` with no prompt.
- **LIVE uses plan mode rather than a slow mode.** One gate per task, not one per action. The plan
  approval prompt offers "Yes, and use auto mode", so the work runs at full speed once agreed.
- **STAGING's brake is light on purpose.** By the phase definition it covers most of a project's
  life; a gate you want to disable is not a gate.

## Baseline

`user.settings.json.example` is a starting point for `~/.claude/settings.json`. Fill the
`REPLACE:` prose lines with real infrastructure. **Do not commit the filled version to this repo —
it is public.** The completed file names hosts, org, and buckets, which makes it a fleet map;
it belongs in the private `server-provisioning` repo alongside the per-box token table.

Keep `"$defaults"` at the head of every `autoMode` array. Each array *replaces* the built-in list
unless `$defaults` is present, so a `soft_deny` without it silently discards the built-in blocks
including `curl | bash` and force-push. Verify with `claude auto-mode config` after any edit.

## Exit codes

`set-phase.sh` in report mode exits **4** when it finds drift, so it works as a pre-flight
check rather than something you have to grep stdout for:

```bash
# every marked project on a box, drift only
find /home/runcloud/webapps -maxdepth 2 -name CLAUDE.md -printf '%h\n' | while read -r d; do
  ~/claude-config/bin/set-phase.sh --dir "$d" >/dev/null 2>&1 || echo "DRIFT: $d"
done
```

`0` clean · `1` missing file or bad template · `2` bad arguments · `3` demotion refused ·
`4` drift.

## Backing it out

Nothing here touches a site, database, content, or server config. The gate only restricts what
Claude Code does without asking, so a bad outcome is unwanted prompts, not damage.

```bash
# before you start, in claude-config:
git tag pre-phase-gate

# to back out later:
git -C ~/claude-config revert --no-edit pre-phase-gate..HEAD
# then on each box: git -C ~/claude-config pull

# remove the gate from every project on a box:
find /home/runcloud/webapps -maxdepth 2 -name CLAUDE.md -printf '%h\n' \
  | xargs -I{} ~/claude-config/bin/set-phase.sh --uninstall --dir {}

# user-level baseline (not tracked here — back it up before you write it):
cp ~/.claude/settings.json ~/.claude/settings.json.pre-gate
```

Hard rule 0 in a project `CLAUDE.md` is inert without the rest. Leave it or delete the line.
