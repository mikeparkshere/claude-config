# 02 — Build Pipeline

**Token-aware wireframe in, built Bricks page out, Mike reviews.**

Verified against Bricks 2.3.4 / ACSS 3.3.6. V1 baseline: 2026-05-24.

---

## The capability

This is one capability, not two documents. A wireframe — Claude.ai-generated, Figma, or design-supplied, constructed with the project's ACSS tokens known — comes in. Claude Code analyzes it, builds the page programmatically via WP-CLI, and hands it to Mike for review and customization.

The **front half** is wireframe intake: analysis, what good input looks like, the approval gate, section-by-section discipline. The **back half** is the WP-CLI build: the golden rule, the build sequence, the verified schema library, the failure modes.

The older workflow had a paste-into-Bricks-UI step between the two halves. The pipeline is built to eliminate that step. Claude Code builds the page directly.

Claude Code does not produce a finished design. It produces a correctly-structured, correctly-wired build that Mike then reviews and customizes. The wireframe is a structural specification, not a finished design.

---

# FRONT HALF — Wireframe intake

## Required project context

Where this half says "ACSS token" or "ACSS token map," a non-ACSS stack reads its own token map under the same names (`00`, read protocol step 4; `stacks/`). Only the `[stack:acss]`-tagged items below are ACSS mechanics.

Before any build, these must be in hand. If any is missing, ask for it — do not assume defaults.

1. **ACSS token map** — `[stack:acss]` the full ACSS custom property set for this project's install. The wireframe should already be built against these. Extract it once per project from the live ACSS stylesheet (`wp-content/uploads/automatic-css/automatic-variables.css` and the `@supports` clamp block in `automatic.css` — see the gotcha in `03` about which file holds the rendered values).
2. **Sections to skip** — which sections are pre-built: site header, site footer, reusable components that already exist on other pages.
3. **Bricks version** — confirm 2.3.4 or later.
4. **Plugin path and name** — the core functionality plugin, for CSS handoff reference.
5. **Semantic vocabulary overrides** — any project-specific deviations from the semantic defaults in `01`.

## ACSS brand-configuration (before token extraction) `[stack:acss]`

Required-context item 1 (the ACSS token map) assumes ACSS is **already** configured to the brand. That configuration is its own procedure — WP-CLI-first, per the convention in `01`:

1. **Palette (the one interactive step).** Prompt the user to enter the brand palette in the ACSS dashboard (`?acssOpenDashboard=1`) — base colours + which slots to enable (governance-minimal). This is the only dashboard step; the shade derivation is JS-side (`03` → ACSS). Or run a PHP derivation helper.
2. **Everything else by WP-CLI** — one `wp eval-file`: `wp_set_current_user( <admin_id> )` (`00`), read the option, merge type sizes / per-level Font Size Overrides (mobile=min, desktop=max = brand ranges) / scales / radius / button typography / fonts / line-heights / focus, then `\Automatic_CSS\Model\Database_Settings::get_instance()->save_settings( $merged, true )` — an **instance** method via the Singleton trait, never a static call (see `01`).
3. **Tokens** — pinned customs (`--cream`, a `--display` step above `--h1`, focus overrides) into ACSS Global CSS (the dashboard field formerly labeled Global SCSS) — the only token home, by law (`01` → Pinned custom tokens). This delivers **inline** after `automatic.css` (`03` → ACSS), so `:root` overrides win the cascade. Irregular heading ladders are not tokens — they go into per-level Font Size Overrides in step 2, never as `--h1`–`--h6` re-declarations in any CSS home.
4. **Verify on the rendered front end, not the on-disk files** — `curl` and grep the inline `automaticcss-core-inline-css` block + compiled `automatic.css` for palette hexes, per-level clamp sizes, button vars, and that custom overrides win. Pinned tokens specifically: confirm every one resolves — `getComputedStyle(document.documentElement).getPropertyValue('--token')` in the console, or grep the inline block. Any move or re-home of tokens is not complete until this passes and only then is the old copy deleted (`00` → doc/reality mismatches).
5. **Then extract the token map** (below) — now that ACSS is brand-true.
6. **Builder pickers, if Advanced Themer is installed.** In AT → Theme Settings → Builder Tweaks → Classes and Styles, untick **CSS Variables Picker** (`variable-picker`) and keep its autocomplete (`autocomplete-variable`). Otherwise the right-click opens AT's panel, which has no ACSS tokens in it, and ACSS's own menu never opens (`03` → "Right-click in a Bricks field opens Advanced Themer's near-empty variable panel"). Check: `wp option get bricks-advanced-themer__brxc_builder_tweaks_for_classes --format=json | grep -q '"variable-picker"' && echo "FIX NEEDED" || echo ok`. This step is for ACSS sites only; native-Bricks sites keep AT's picker.

## What good input looks like

A wireframe is good input when:

- It is constructed with the project's ACSS tokens known — colors, spacing, type all reference values that map to ACSS, not arbitrary design-tool output.
- It expresses structure and hierarchy clearly. Layout and nesting are what the pipeline imports; finished styling is not.
- It is one page or one coherent set of sections, not a whole site at once.

If the wireframe uses hardcoded values, framework utility classes (Tailwind, Bootstrap), or design-tool cruft, that is fine — the analysis pass catches it and the build refactors it. But a token-aware wireframe makes the remap step short and the build clean.

## The analysis pass

Claude Code reads the wireframe and the ACSS token map, and produces an analysis report before building anything. The report has these sections, in order:

**Section inventory.** Every top-level section with a one-line purpose.

**Sections flagged for skip.** Sections that will not be built, with the reason — header, footer, existing reusable components.

**Token remap table.** Three columns: wireframe token → ACSS token → match quality (exact / close / manual). For any "manual" match, note the delta and recommend snap-to-ACSS or preserve. Default recommendation: snap to ACSS unless the delta is visually significant.

**Bricks compatibility flags.** Per-section, what will not map cleanly and why — `clamp()` on a heading, a CSS counter, a decorative pseudo-element. Flag what is expected fallout vs what needs a rebuild.

**Semantic and ARIA refactoring needed.** Per-section, the semantic corrections and ARIA additions required — a `<div>` that should be a `<section>`, items that should be a `<ul>`, a bare `<p>` testimonial that should be a `<figure>`. The rules are in `01`.

**Proposed section output order.** Simplest first, so a pattern mistake surfaces cheaply before it is repeated.

## The approval gate

After the analysis report, Claude Code stops. Mike reviews the report, confirms the section inventory, approves the token remap, and sets the build order. Claude Code does not build until the gate clears.

## Section-by-section discipline and the authorization gradient

Section-by-section is the **default**, and it exists for a reason beyond caution: it is how CC picks up Mike's preferences and conventions. The cheap, simple sections built first are where the cadence gets established — pattern mistakes surface on a low-stakes section before they would be repeated across the page.

The gradient:

- **Default — one section at a time.** Build the section, verify it, present it, move to the next only after Mike approves. Order is simplest-first, set in the analysis report. This is the trust-building mechanism; do not skip it.
- **Complex sections — pause for input.** Some sections are intricate enough that CC should expect to stop and ask Mike for direction mid-section rather than guessing. A complex layout, an unusual interaction, an ambiguous wireframe region — surface the question, do not push through on assumption.
- **Whole-page build — only on explicit authorization.** Once CC has demonstrably grasped the workflow on a given project — the cadence is proven on the first sections — Mike may explicitly authorize building the rest of the page in one pass. CC never self-promotes to whole-page mode. That authorization is Mike's to give, per project, and only after the cadence is shown.

This mirrors the established pattern from prior projects: the first one or two sections get full propose-and-review; later sections execute with a judgment-call summary once trust on the cadence is established.

---

# BACK HALF — WP-CLI build

## The golden rule

**Never guess Bricks internal schemas. Build one example in the builder, save, read it back, replicate the shape.**

A guessed key persists in the DB, survives builder saves, and emits nothing, or emits something by accident (a string `_padding` emitted valid CSS, MMHN 11/06). Neither a readback nor a save tells you whether it's right. **A shape is verified when it matches builder-written output or the control definition, and shows up correctly in the rendered page.** There is no general validator in the builder JS (2.4.5, read 11/15/2026); the only rewrite is the key-suffix migration under failure modes.

Discovery workflow:

1. Open the target template in the Bricks builder.
2. Add the minimum version of the element you need — one Query Loop with only Query Type set, one element with a single border.
3. Save the template.
4. Read it back: `wp post meta get <id> _bricks_page_content_2 --format=json`.
5. Use the returned shape as the schema template.

When a schema is not in the library below, this is how you get it. An incomplete schema library is expected — the golden rule is the method for filling it.

### Verifying a CLI-written tree — read the render, not a save (Bricks 2.4.5)

When a shape had to be written from control definitions (no builder-saved example anywhere), verify it by what it **emits**: the rendered HTML/CSS for the element (`post-<id>.min.css` or the inline global-class CSS), and the element working on the page. A builder save adds nothing: a save with no edits posts no `content` (`03` → "A Bricks builder save does not bump `post_modified`…", corrected 2026-11-10), and a save that does carry the tree keeps unknown keys anyway. If you need to know what the builder itself makes of a key, read its in-memory tree after load (`document.querySelector('*')…__vue_app__.config.globalProperties.$_state.content`, element carrying `__vue_app__`) and diff it against the DB; the only difference to expect is the key-suffix migration below, and only for an element whose panel was opened. Headless recipe: Chromium on the box (`04` → "Headless Chrome on a RunCloud box without root"), an admin session from `WP_Session_Tokens::get_instance( $uid )->create( $exp )` plus `wp_generate_auth_cookie()` for `logged_in` and `secure_auth` (cookie file mode 600; `->destroy()` the token afterward), ready when `#bricks-toolbar-top` and `#bricks-builder-iframe` exist.

⚠️ **Entries below that cite "survived a builder save", a "builder round-trip clean" or a "builder-save readback" as evidence are verified only by their other evidence** (builder-written source, control definition, rendered result). The save itself verified nothing.

**A sibling install is a legitimate golden-rule source.** When this install has no builder-saved example of a shape, read one from another project's builder-saved output — `bricks_global_classes` (an option, so no builder session needed) or a template's `_bricks_page_content_2`. It is builder-saved output either way, and cheaper than a discovery session. It is weaker only when the Bricks versions diverge, so compare versions first. Several WCDP schemas below were lifted this way from MMHN and then proven rendering on WCDP.

### Discovery cost — the golden rule can evict itself

A readback on a content-bearing page is not free: one `_bricks_page_content_2` blob on staging can run tens of thousands of tokens. Enough of them and the session compacts, evicting the knowledgebase — including this rule. The discovery method must not destroy the context that enforces it. Two disciplines:

**Extract narrowly. Never read a whole blob to learn one shape.**

```bash
# one element type, first match only
wp post meta get <id> _bricks_page_content_2 --format=json \
  | jq '[.[] | select(.name=="section")][0]'

# just the settings keys an element uses (schema discovery without the payload)
wp post meta get <id> _bricks_page_content_2 --format=json \
  | jq '[.[] | select(.name=="heading")][0].settings | keys'

# tree shape only — id/name/parent, no settings at all
wp post meta get <id> _bricks_page_content_2 --format=json \
  | jq 'map({id, name, parent})'
```

**Route bulk readbacks through a subagent.** When a full-blob read is genuinely needed — auditing a whole template, harvesting multiple schemas at go-live — dispatch it as a Task so the JSON burns the subagent's context and only the extracted shapes return to the main session. The main session's context is the scarce resource; spend the subagent's instead.


## Authentication

The first line of any WP-CLI script that writes Bricks template meta:

```php
wp_set_current_user( <admin_id> );  // a real administrator on THIS install; ID 1 may not exist (`00`)
```

Bricks hooks `update_post_metadata` for `_bricks_page_content_2`, `_bricks_page_header_2`, and `_bricks_page_footer_2`, and blocks the write when the builder capability check fails. WP-CLI runs as user 0 — the check fails, the write silently no-ops, the script reports success, nothing lands.

Writes to the `bricks_global_classes` option are not gated this way.

## CSS authoring rules for clean output

When writing CSS into the build — element `_cssCustom`, global class CSS, or the wireframe's own styling for refactor — these rules keep the output clean and as much as possible expressed as typed Bricks settings rather than raw CSS.

**Prefer mappable syntax.**
- `grid-template-columns: 1fr 1fr`, not `60fr 40fr`. The former maps to the Bricks grid UI; the latter lands in custom CSS.
- Longhand physical properties (`padding`) map cleaner than logical (`padding-block`).
- `calc()` expressions often drop to custom CSS — use them deliberately, not by default.

**Avoid features that drop on import.**
- No `@supports`, `@container`, `:has()` — all drop to custom CSS, uneditable via UI.
- No `::before` / `::after` for structural content. They drop. A decorative pseudo gets rebuilt as a Bricks absolute-positioned element.
- No CSS variables at `:root`. Use ACSS variables directly. A genuinely section-scoped variable goes on the block's BEM root class, not `:root`.

**Keep specificity flat.**
- BEM means flat specificity. No nesting like `.block .element .sub`. Each element gets its own BEM class.
- No `!important` as a default tool. Where the layered-cascade gotchas in `03` require winning a specificity fight, use the doubled-class trick first.
- Keep `:hover` / `:focus` / `:focus-within` in separate rule blocks from the base rule.

**Breakpoints.** Use only the registered Bricks breakpoints. Default set on a standard install is `desktop / tablet_portrait (991) / mobile_landscape (767) / mobile_portrait (478)`. There is no `tablet_landscape` on the default set — keys for unregistered breakpoints save to the DB and emit zero CSS silently. Confirm the registered set before relying on a breakpoint:

```bash
wp eval "echo wp_json_encode(\Bricks\Breakpoints::\$breakpoints);"
```

**Token usage.** Every color is an ACSS variable — no hex, no rgb(), no named colors. Every spacing value is an ACSS variable or a `calc()` referencing them — no magic numbers. Typography uses the ACSS type scale and the heading/text font-family variables. The full variable reference is in `01`.

## The build sequence

For each approved section:

1. **Construct the element tree.** Build the section's Bricks element array — SECTION > CONTAINER > BEM elements per the structure in `01`. Each element is `{ id, name, parent, settings, ... }`. Element IDs must be alphanumeric and never all-numeric (see `03`); 6 characters is the house convention for new IDs, not a Bricks requirement — 5-character IDs pass the validator and survive a builder save (WCDP, 2026-08-18), though they have not been tested against `{query_results_count_filter:<id>}`. A script's ID guard validates only the IDs that script adds, never an inherited tree: an inherited page built on 5-character IDs is not corrupt, and a whole-tree guard aborts on it as if it were.

2. **Create global classes.** Project BEM classes get registered in `bricks_global_classes`. Use the verified global class shape below. `settings` must be `array()`, never `new stdClass()` — a stdClass there crashes Bricks site-wide.

3. **Write the element tree.** `update_post_meta` on `_bricks_page_content_2` (or header/footer key), after `wp_set_current_user( <admin_id> )` (`00`).

4. **Apply values as typed settings first — CSS is the exception, not the default.** Before writing any CSS, check whether Bricks has a typed control for the value. Layout, spacing, gap, borders, backgrounds, typography, grid all have typed schemas — use them. This is the typed-settings rule from `00`, and it is the most-violated rule in the knowledgebase: the instinct to reach straight for `_cssCustom` is fast but produces inline CSS that is invisible in the UI and unmaintainable for a junior dev or client handoff. `_cssCustom` is only for what a typed schema genuinely cannot express; global needs go to the child theme. Full order in `01`.

5. **Regenerate per-post CSS.** A DB-side write does not regenerate the per-post CSS files. Run the regen explicitly (see below).

6. **Verify against rendered HTML.** Do not trust the script's own success output. Curl the page, grep for the elements and the expected CSS, confirm element counts against the DB.

## Post-build steps

**CSS regeneration.** Bricks pre-builds per-post CSS at `wp-content/uploads/bricks/css/post-{ID}.min.css`. DB-side writes do not refresh these, and a render request does not reliably trigger regeneration — the on-demand path has capability checks that fail silently from CLI. Regenerate explicitly:

```php
// /tmp/bricks-regen-css.php
wp_set_current_user( <admin_id> ); // a real administrator (`00`); builder cap check blocks CLI writes without this
\Bricks\Assets_Files::regenerate_css_files();
$files = glob( WP_CONTENT_DIR . '/uploads/bricks/css/post-*.min.css' );
echo "post-*.min.css count: " . count( $files ) . "\n";
if ( empty( $files ) ) exit( 1 ); // fail loudly if regen produced nothing
```

Run with `wp eval-file`. The correct method is `Assets_Files::regenerate_css_files()` — not the `Assets::generate_*` methods, which are for inline-render mode and do not write files. Full incident: `03`.

⚠️ **Only where the CLI user is the PHP-FPM user.** On a box where they differ (shared/reseller hosting, FPM as `apache`), a WP-CLI regen creates CSS files FPM can't overwrite, and every later builder save on those pages returns 500. Regenerate from wp-admin there (**Bricks → Settings → Performance → Regenerate CSS files**). Safe on RunCloud, where both run as `runcloud`. See `04` → "SSH/CLI user ≠ PHP-FPM user — whoever creates a file locks the other out…".

**Verification.** Curl the page and grep the inline CSS for the class to confirm a typed setting actually emitted:

```bash
curl -sk https://site.local/path/ | grep -oE '\.my-class[^{]*\{[^}]*\}'
```

If a setting persisted in the DB but emitted no CSS, the schema shape is wrong — see the failure modes below and the `03` entries on typed `_border` and breakpoint-suffix placement.

## Failure modes

**A value reverts or disappears after a builder session.** First suspect a stale builder tab saving over a CLI write (`03`). Second, the one rewrite the builder does make (2.4.5 `main.min.js`, `migrateSettingKeys`): when an element's settings panel mounts, any key containing `_hover` becomes `:hover`, and any `_<breakpoint>` suffix (non-desktop, non-custom breakpoints) becomes `:<breakpoint>`, so `_padding_tablet_portrait` reads back as `_padding:tablet_portrait`. A narrow readback for the old name then finds nothing. Write the colon form. Beyond that it deletes only specific keys (`executeCode` without the permission, a duplicate `_cssId`, import-only keys). A wrong key does **not** vanish: it stays in the DB and emits nothing.

**Global class crashes the site.** Site returns a critical error on every request after a `bricks_global_classes` write; error log shows `Cannot use object of type stdClass as array` in `bricks/includes/interactions.php`. Cause: `'settings' => new stdClass()` instead of `array()`. WordPress will not bootstrap, so WP-CLI fails — recovery is direct MySQL. Prevention: `'settings' => array()` always, even as a placeholder.

**Typed setting persists but emits no CSS.** The setting saves to the DB, readback looks correct, but the rendered page has no corresponding CSS. Cause: wrong schema shape — Bricks' emitter walks specific keys and ignores anything else, without stripping it. Most common with `_border` (flat shape required, not per-side nested) and breakpoint suffixes (must be on the outer key, not nested inside a typed dict). See `03`.

**Dynamic tags not parsed in arbitrary query fields (before Bricks 2.4).** Before 2.4, `post__not_in: ["{post_id}"]` did not work: Bricks didn't resolve dynamic tags inside that array. **From 2.4 it does:** `Query::parse_dynamic_id_in_vars()` (`@since 2.4`, `includes/query.php`) runs each include/exclude value through `bricks_render_dynamic_data()` and splits the result on commas (tested on 2.4.2: `["{post_id}"]` excluded the current post, identical to the literal ID). The general rule still stands: where Bricks has a native key for a behavior, use that key. For the current post that is `exclude_current_post: true`, which applies only when `is_single() || is_page()` (or a builder call), so it's a no-op on an archive or a CLI render.

---

# VERIFIED SCHEMA LIBRARY

Lookup tier. Each schema below was discovered via the golden rule and is verified. Treat anything not here as needing fresh discovery. New schemas append here at go-live harvest.

## Query Loop — Posts

```json
{
  "hasLoop": true,
  "query": {
    "objectType": "post",
    "post_type": ["video"],
    "exclude_current_post": true
  }
}
```

- `post_type` is an array, not a string.
- Exclude current post: `exclude_current_post: true`. Below Bricks 2.4, never `post__not_in: ["{post_id}"]`: the tag doesn't parse there and the invalid shape may get the whole query rejected on builder load. From 2.4 the tag parses (Failure modes above), but the native key is still the right one for the current post.
- Exclude fixed posts (builder-saved, Bricks 2.4.2 — pkjsupport, 2026-10-07): the Query panel's Exclude control stores `post__not_in` as **string** IDs, `[ '41' ]`. Resolve the ID by slug at build time in a CLI script, since IDs differ between installs. The builder clears `post__in` / `post__not_in` whenever `post_type` changes.
- Ordering (same readback): editing the Query panel rewrites `orderby` and `order` as **arrays**, `'orderby' => [ 'menu_order' ], 'order' => [ 'ASC' ]`. Plain strings written by the CLI render and survive a save that doesn't touch the panel, but write the array form so CLI and builder output match.
- Bricks fills `posts_per_page`, `orderby`, `order` from main-query defaults if omitted.

**`meta_query` on a posts loop** (verified — Clemente, 2026-08-08, rendered; parse path source-read on Bricks 2.4.4, `Query::parse_meta_query_vars()` in `includes/query.php`):

```php
'query' => [
    'objectType' => 'post', 'post_type' => [ 'my_cpt' ],
    'meta_query' => [ [ 'id' => 'mq0001', 'key' => 'featured', 'value' => '1', 'compare' => '=' ] ],
    // 'meta_query_relation' => 'OR',   // relation is a SIBLING key, not inside the array
],
```

- Standard WP `meta_query` rows plus an optional repeater `id`, which Bricks unsets before the query runs.
- `value` goes through `bricks_render_dynamic_data()`, so a dynamic tag works there.
- `meta_query_relation` is copied into `meta_query['relation']` and then removed.
- ACF `true_false` stores `'1'` / `'0'` strings, and a record never saved has **no meta row**, so `= '1'` is right and `!= '1'` wrongly drops never-saved records (`03`).

**Loop riding an archive's main query** (verified — WCDP, 2026-08-20, builder-saved readback from a sibling install, proven rendering):

```php
'hasLoop' => true,
'query'   => [ 'objectType' => 'post', 'post_type' => [ 'my_cpt' ],
               'is_archive_main_query' => true, 'posts_per_page' => 12 ],
```

`posts_per_page` merges into the main query, and so do `orderby` / `order` (Bricks' defaults when omitted), which clobbers a plugin's `pre_get_posts` ordering at the same priority — keep ordering in PHP at priority 20. See `03`.

**Scoping a native posts loop from PHP** (source-verified — WCDP, 2026-08-20, Bricks 2.3.10, `includes/query.php`):

```php
// apply_filters( 'bricks/posts/query_vars', $query_vars, $settings, $element_id, $element_name )
add_filter( 'bricks/posts/query_vars', function ( $vars, $settings, $element_id ) {
    if ( false === strpos( $settings['_cssClasses'] ?? '', 'prefix-upcoming-loop' ) ) return $vars;
    // merge meta_query / orderby here; posts_per_page flows through from the element
    return $vars;
}, 10, 3 );

// the loop element:
'query'       => [ 'objectType' => 'post', 'post_type' => [ 'my_cpt' ], 'posts_per_page' => 3 ],
'_cssClasses' => 'prefix-upcoming-loop',   // marker class = the hook key
```

- Key the hook on a **marker class in `_cssClasses`** — not the element id (changes on duplicate) and not `_cssId` (duplicated per loop iteration).
- Prefer this native-loop-plus-filter shape over a custom query type for post-card loops: native loops resolve per-item LINK-context tags correctly, custom types do not reliably `setup_postdata()` (`03`). Verified with distinct per-item hrefs; the shape survived a builder save unstripped.

## Query Loop — Custom (registered via filter)

```json
{
  "hasLoop": true,
  "query": {
    "objectType": "your_custom_type"
  }
}
```

Custom types register via two filters:

```php
add_filter( 'bricks/setup/control_options', function( $opts ) {
    $opts['queryTypes']['your_custom_type'] = __( 'Your Label', 'textdomain' );
    return $opts;
});

add_filter( 'bricks/query/run', function( $results, $query ) {
    if ( $query->object_type !== 'your_custom_type' ) return $results;
    return array( /* iterable of objects */ );
}, 10, 2 );
```

**Options-page-fed variant** (builder-verified — MMHN, 2026-07-21). Bricks' ACF loop (`objectType: acf_<field>`) resolves against the current post, so a Relationship or Taxonomy field on an ACF **options page** never loops. Read the option in a custom type instead:

```php
add_filter( 'bricks/query/run', function( $results, $query ) {
    if ( $query->object_type !== '<prefix>_featured_products' ) return $results;
    $ids = array_map( fn( $p ) => is_object( $p ) ? $p->ID : (int) $p, (array) get_field( 'featured_products', 'option' ) );
    if ( ! $ids ) return [];   // or a fallback order (menu_order / newest)
    return get_posts( [ 'post_type' => 'product', 'post__in' => $ids, 'orderby' => 'post__in', 'numberposts' => -1 ] );
}, 10, 2 );
```

- Return **`WP_Post`** objects so post-context tags resolve per item. `orderby => post__in` keeps the client's drag-order, which is the point of a curated field.
- **Terms** (Taxonomy field, `field_type => 'multi_select'`, `save_terms => 0`, `load_terms => 0` — mandatory on an options page): there is no `post__in` for `get_terms()`, so loop the stored IDs and `get_term()` each in order, returning **`WP_Term[]`**. Consumed by a `hasLoop` block (e.g. `tag: li`). Don't assume native term tags resolve in that loop; register project tags that read `\Bricks\Query::get_loop_object()` directly.

**Loop-context resolver — use in every custom dynamic tag that can run in a custom query loop** (MMHN, 2026-07-20, builder-verified 2026-07-21). Bricks parses an element's `text` inside loop context but `_cssClasses` (and other root attributes) in page context, so on a *custom* query type a tag in `_cssClasses` answers about the page, silently (lost Woo `ajax_add_to_cart` classes). Ask Bricks for the loop object first:

```php
function <prefix>_current_loop_id( $post = null ) {
    if ( class_exists( '\Bricks\Query' ) ) {
        $obj = \Bricks\Query::get_loop_object();
        if ( $obj instanceof WP_Post ) { return (int) $obj->ID; }
    }
    if ( is_object( $post ) && isset( $post->ID ) ) { return (int) $post->ID; }
    return (int) get_the_ID();
}
```

Term loops need their own resolver (`instanceof WP_Term`). The same split makes `{woo_product_price}` render empty inside an ACF relationship loop (it reads the global `$product`); a project price tag through this resolver fixes it. Full entry in `03`.

## Image with dynamic src

```json
{
  "image": {
    "useDynamicData": "{acf_field_name}"
  },
  "altText": "{post_title}"
}
```

- `useDynamicData` is inside `image`; `altText` is at the top level of settings.
- Confirmed path for ACF URL fields.

**Static image** (verified — WCDP, 2026-08-20, builder-saved readback):

```php
'image'   => [ 'id' => 123, 'filename' => 'x.webp', 'full' => '<full-url>', 'size' => 'full', 'url' => '<sized-url>' ],
'altText' => '…',          // top level, as above
'loading' => 'eager',      // top-level scalar (elements/image.php controls['loading'])
```

Static images default to lazy **even as the LCP hero** — set `loading: 'eager'` on the above-the-fold image. Don't count on WP core's automatic `fetchpriority="high"` to find the hero either: it goes to the first eligible `<img>` in document order, which on a page with an inline-SVG or text hero is a band far below the fold (`04`).

**Image bound to the featured image, with caption** (source-read — Clemente, 2026-08-06, Bricks 2.3.12, `includes/elements/image.php`; rendered):

```php
'image'   => [ 'useDynamicData' => '{featured_image}', 'size' => 'large' ],
'caption' => 'attachment',   // 'none' | 'attachment' | 'custom' (+ 'captionCustom')
'tag'     => 'figure',       // pins the root tag (03: the root flips between <img> and <figure>)
'loading' => 'eager',        // only if above the fold
```

- Renders `<figure><img><figcaption>` when the attachment has a caption, `<figure><img>` when it doesn't. No wrapper element, no PHP.
- The tag must resolve to an **ID**. `get_normalized_image_settings()` sets `image.id` only for a numeric value, and the caption is read from the attachment's `post_excerpt`, so a URL-returning tag renders the image and silently drops the caption. `{featured_image}` goes through `get_post_thumbnail_id()`, so a default-image filter on that hook is inherited.
- **`_typography` on the image element targets `figcaption`**, not the `<img>` (`image.php` overrides the control's selector).
- Empty dynamic data renders nothing on the front end (the placeholder is builder-only), so no hide-when-empty gate is needed for the image itself.
- Bricks captions are absolute overlays, and `tag: figure` changes sizing; see `03` before styling one.

**Responsive `sources[]` bound to dynamic data** (rendered — Clemente harvest, 2026-11-01, Bricks 2.4.4, in-memory render, no DB write; **builder-verified** — MFH, 2026-11-04, Bricks 2.4.5, survived a builder save and swapped files at the breakpoint):

```php
'image'   => [ 'id' => <attachment_id>, 'size' => 'full' ],   // base image
'sources' => [
    [ 'breakpoint' => 'mobile_portrait', 'image' => [ 'useDynamicData' => '{my_image_tag}', 'size' => 'full' ] ],
    // 'breakpoint' => '_custom' + 'media' => '(max-width: 600px)' for a hand-written query
],
```

- Each source runs through `get_normalized_image_settings()`, so a dynamic tag works per source. With a tag that returns `[ $id ]` in image context, this rendered `<source media="(max-width: 478px)" srcset="…" type="image/svg+xml">`: `media` comes from the breakpoint width, `type` from the attachment's MIME type.
- The image-context tag rules apply unchanged: return an array in image context (`03`).
- Order matters (the control's own help text): the browser takes the first matching source, so list sources below the base breakpoint smallest first.

**Image fed from an options page — try the `{acf_*}` tag first; `bricks/element/settings` is the fallback.**

The tag works for this shape (verified — SLVPR, 2026-12-13, Bricks 2.5 / ACF Pro 6.8.13; also on Bricks 2.4.2 since 2026-10, builder round-tripped repeatedly): an ACF image field, return format `id`, inside a **Group** on an options page with the default `options` post id, renders with full `srcset` and the attachment's alt through

```php
'image' => [ 'useDynamicData' => '{acf_<group>_<field>}', 'size' => 'large' ],
```

MFH (2026-11-04, Bricks 2.4.5) saw the same in both the `logo` and `image` elements, including in `sources`.

⚠️ **What's still open:** MMHN (2026-07-21, older Bricks) found that `{acf_*}` tags couldn't reach its options page, and that a custom tag in `image.useDynamicData` fails (a string lands raw in `src`; an array fatals in the dynamic-data parser). That failure was not reproduced on 2.5, and other shapes (a top-level options field, a custom options `post_id`, return format array or url) are untested: an in-memory harness with fields registered in-process didn't resolve them while the real field did, so it settles nothing about those shapes. If the tag renders empty, inject the static-image shape at render, keyed on element id (builder-verified — MMHN, 2026-07-21):

```php
add_filter( 'bricks/element/settings', function ( $settings, $element ) {
    if ( ! isset( $element->id ) || '<element-id>' !== $element->id ) { return $settings; }
    $img = (int) get_field( 'hero_image', 'option' );   // ACF image field, return format = ID
    if ( $img ) {
        $settings['image']   = [ 'id' => $img, 'url' => wp_get_attachment_image_url( $img, 'full' ), 'size' => 'full' ];
        $settings['altText'] = get_post_meta( $img, '_wp_attachment_image_alt', true );
    }
    return $settings;
}, 10, 2 );
```

Full `srcset`, the attachment's own alt, field stays client-editable. Works for any element setting (e.g. `loading: 'lazy'` on an image hidden in a mega-menu panel). Element ids are per install: resolve them at build time, and note a builder re-insert changes the id.

## Bricks native Image Gallery (verified — SLVPR, 2026-10-11, Bricks 2.4.2; read from `includes/elements/image-gallery.php` and `helpers.php::get_normalized_image_settings()`, rendered, builder round-trip clean; re-verified 2026-11-12, Bricks 2.4.5, rendered and builder-memory verified)

```php
[ 'name' => 'image-gallery', 'settings' => [
    'items' => [ 'useDynamicData' => '{acf_<gallery>}', 'size' => 'large' ],   // size sits inside items
    'layout' => 'masonry', 'caption' => true, 'link' => 'lightbox', 'lightboxImageSize' => 'full',
    'lightboxCaption' => true, 'loadingAttribute' => 'lazy' ] ]
// on the gallery's class: 'columns' => 3, 'columns:mobile_landscape' => 2, 'gutter' => 'var(--space-m)'  (emit --columns / --gutter)
```
- An ACF gallery field (return format id) is not a LOOP context (`03`) but is an IMAGE context, which is what this element reads — so a gallery field needs no custom query type here. An ACF Gallery inside an options-page Group works too: `'items' => [ 'useDynamicData' => '{acf_<group>_<gallery>}', 'size' => 'medium_large' ]` (2026-11-12).
- Square grid variant, on the global class (CSS controls; layout default grid): `'columns' => 4, 'columns:tablet_portrait' => 3, 'columns:mobile_landscape' => 2, 'gutter' => 'var(--space-s)', 'imageRatio' => '1/1'`.
- `lightboxCaption: true` is PhotoSwipe's dynamic caption, read from `wp_get_attachment_caption()` only. Thumbnails are built with `wp_get_attachment_image()`, so attachment-attribute filters reach them. Caption source and the scoped-filter recipe: `03`.
- Caption is an overlay and masonry loses its vertical gutter under ACSS; both in `03`.

## Link (on container with tag=a, or on a button)

```json
{
  "link": {
    "type": "meta",
    "useDynamicData": "{post_url}"
  }
}
```

- The Link control on Container/Block elements appears only when the HTML tag is `a`. Change the tag first.
- External URLs: `"type": "external", "url": "..."`. Root-relative `url` values (`/legal/…`) work in `external` links and survive a domain change. `url` also **resolves dynamic tags** (Bricks 1.12+, source-read on 2.4.4), so `"url": "{tag}"` and composed values like `"tel:{tag}"` work; `useDynamicData` on an `external` link is ignored and emits no href — `03` → *Bricks link: `useDynamicData` needs `link.type: "meta"`*. (Corrected 2026-11-01; this line used to say "non-dynamic external URLs.")
- New tab (builder-verified — pkjsupport, 2026-10-07, Bricks 2.4.2): `"newTab": true`, a **boolean**. Bricks adds `target="_blank"` and `aria-describedby="brx-new-tab-link-description"`, pointing at a visually hidden description it prints once per page (`base.php`).

## Heading with a link, and rich text (verified — pkjsupport, 2026-10-04, Bricks 2.4.2)

```php
[ 'name' => 'heading', 'settings' => [ 'tag' => 'h3', 'text' => 'Privacy policy', 'link' => [ 'type' => 'external', 'url' => '#doc-privacy' ] ] ]
// → <h3 class="brxe-heading"><a href="#doc-privacy">Privacy policy</a></h3>
[ 'name' => 'text', 'settings' => [ 'text' => '<h4>…</h4><p>…</p><ul><li>…</li></ul>' ] ]
```

- The Heading's `link` renders the `<a>` **inside** the heading (`includes/elements/heading.php`, ~L247–259), which is the shape the clickable-parent pattern needs (`01`). Same `link` control as Button and Container. Passed real-click and Tab tests with clickable-parent and focus-parent.
- Rich text is `Element_Text`: `name` = `text`, an `editor` control keyed `text`, an HTML string. Its descendants are what Theme Style contextual spacing targets (`.brxe-text * + p`; `03`).
- `text` and `text-basic` don't run shortcodes; the `shortcode` element does (below, and `03`).
- `text-basic`'s `text` also takes **inline** HTML (`<em>`, `<br>`), which renders as markup (Clemente, 2026-05-27, rendered, CLI-written). Keep it inline: block markup belongs in the rich-text `text` element, and a `text-basic` whose own tag is `p` can't legally hold a `<p>`.

## Text link, Shortcode and WS Form elements (builder-verified — pkjsupport, 2026-10-07, Bricks 2.4.2)

Read from the element control definitions and rendered. ("Opened and saved in the builder with no changes; every key survived" was also recorded here; a no-change save doesn't re-post the tree, so that step didn't test these keys — see "Verifying a CLI-written tree".)

```php
[ 'name' => 'text-link', 'settings' => [ 'text' => '{post_title}', 'link' => [ 'type' => 'meta', 'useDynamicData' => '{post_url}' ] ] ]
// renders a bare <a class="brxe-text-link">; inside a native posts loop {post_url} resolves per item (verified over 5)
[ 'name' => 'shortcode', 'settings' => [ 'shortcode' => '<p>© [year_sc] [name_sc]</p>' ] ]
// surrounding HTML passes through, dynamic tags render first; wraps in div.brxe-shortcode
[ 'name' => 'ws-form-form', 'settings' => [ 'form-id' => '7' ] ]
// WS Form Pro's own Bricks element (third-party/bricks); the id is read with absint()
```

## Block HTML tag options (native, no `customTag` needed)

`div`, `section`, `a`, `article`, `nav`, `ol`, `ul`, `li`, `aside`, `address`, `figure`, `custom`.

For anything else (`dl`, `dt`, `dd`): `"tag": "custom"` plus `"customTag": "dl"`.

**Not Block-only.** `text-basic` registers the same `tag` + `customTag` pair (`includes/elements/text-basic.php`), so `'tag' => 'custom', 'customTag' => 'cite'` renders `<cite class="brxe-text-basic …">`, and `dt` / `dd` work the same way. With a block at `customTag: 'dl'` / `'blockquote'`, a full `<dl><div><dt>/<dd></div></dl>` or `<blockquote><p><cite>` builds with no custom PHP (verified — WCDP, 2026-08-18). Confirm the control exists on any other element before relying on it: `grep -n "customTag" wp-content/themes/bricks/includes/elements/<element>.php`.

**`<time>` with a machine-readable date** (builder-verified — WCDP, 2026-09-11):

```php
'tag' => 'custom', 'customTag' => 'time',
'_attributes' => [ [ 'id' => 'a1', 'name' => 'datetime', 'value' => '{acf_my_date:Y-m-d}' ] ],
```

The dynamic tag resolves inside the attribute; the bare ACF date modifiers (`:Y-m-d`, `:j`, `:M Y`) all render.

**A real `<button>`** (verified — WCDP, 2026-09-14) for a dismiss/toggle control that does not navigate:

```php
'tag' => 'custom', 'customTag' => 'button',
'_attributes' => [
    [ 'id' => 'a1', 'name' => 'type',       'value' => 'button' ],
    [ 'id' => 'a2', 'name' => 'aria-label', 'value' => 'Close announcements' ],
],
```

Renders `<button class="…" type="button" aria-label="…">`. `customTag` is sanitised against `Helpers::get_allowed_html_tags()`, which on Bricks 2.4.2 starts from `wp_kses_allowed_html('post')` — `button` is in that list natively, so no `bricks/allowed_html_tags` filter is needed for it. Confirm on the install: `wp eval 'echo implode(" ", \Bricks\Helpers::get_allowed_html_tags());'`. Do not use the Bricks Button element for a non-navigating control: it sets its tag to `a` as soon as `settings['link']` is non-empty.

## Bricks Conditions (hide-when-empty etc.)

```json
{
  "_conditions": [
    [
      {
        "id": "random6char",
        "key": "dynamic_data",
        "dynamic_data": "{acf_field}",
        "compare": "empty_not"
      }
    ]
  ]
}
```

Nested array shape: **the outer array is a list of condition SETS, and the logic BETWEEN sets is OR. Rules INSIDE a set are ANDed together.** For a simple "hide if field empty": one set, one rule.

```php
// OR — render if ANY network is set (one rule per set)
'_conditions' => [
    [ [ 'id'=>'cnd001', 'key'=>'dynamic_data', 'dynamic_data'=>'{tag_a}', 'compare'=>'empty_not' ] ],
    [ [ 'id'=>'cnd002', 'key'=>'dynamic_data', 'dynamic_data'=>'{tag_b}', 'compare'=>'empty_not' ] ],
],

// AND — render only if BOTH are set (both rules in one set)
'_conditions' => [
    [
        [ 'id'=>'cnd001', 'key'=>'dynamic_data', 'dynamic_data'=>'{tag_a}', 'compare'=>'empty_not' ],
        [ 'id'=>'cnd002', 'key'=>'dynamic_data', 'dynamic_data'=>'{tag_b}', 'compare'=>'empty_not' ],
    ],
],
```

Authoritative source: `bricks/includes/conditions.php` → `Conditions::check()` — "Loop over condition sets (logic between sets: OR)" wrapping "Loop over conditions inside a set (logic inside a set: AND)". A set short-circuits to false on its first failing rule.

**A condition on a parent hides the whole subtree.** Children never render and need no gate of their own. When auditing coverage, resolve each element's ancestor chain and treat a gated ancestor as covering it: a per-element grep for `_conditions` reports covered children as "ungated," which is true and irrelevant. Prove coverage on the rendered HTML, since the tree can't show it. Gate the highest element that should disappear; gating a link inside a band leaves the band's heading and padding rendering (Clemente, 2026-09-08).

**Page-scoped show/hide with `post_id`** (verified — Clemente, 2026-08-23, rendered; key and operators confirmed in `conditions.php`). Hides or shows one element of a shared template (header, footer, archive) on specific pages, with no PHP and no second template:

```php
'_conditions' => [
    [ [ 'id' => 'cnd001', 'key' => 'post_id', 'compare' => '!=', 'value' => '<page_id>' ] ],
],
```

- `value` is a **string**. `compare` takes the math operators `==` `!=` `>` `<` `>=` `<=`. `post_id` resolves from the rendering instance.
- On an archive or a 404 the current `post_id` isn't the page's id, so `!=` evaluates true and the element renders, which is usually what a footer column wants.
- Ids differ between installs: resolve the page id at build time, as with any id-keyed setting.

**Correction, Clemente 2026-07-25.** This entry previously said the opposite ("outer array is AND groups, inner arrays are OR rules within a group"). Writing an intended OR as three rules in one set silently hid the element: two of the three dynamic tags were empty, the AND failed, and the element vanished with no error. The one-set-one-rule advice for the common hide-when-empty case was correct and unchanged by this — which is why the error survived so long. Verified against `conditions.php` and confirmed empirically on both branches (one network set → renders; all networks empty → hidden).

## Global Class shape

```json
{
  "id": "abc123",
  "name": "class-name",
  "settings": {
    "_cssCustom": "/* CSS goes here */"
  },
  "modified": 1776526083000,
  "user_id": 1
}
```

- `id`: alphanumeric, never all-numeric; 6 characters is the house convention.
- `settings` must be `array()` — never `new stdClass()`. A stdClass crashes Bricks' interactions loader site-wide; recovery requires direct MySQL.
- Custom CSS in `_cssCustom` uses literal class selectors (`.my-class { ... }`), not `%root%`. Bricks substitutes `%root%` to literal at UI save time; the stored value is always literal.
- **So a CLI write never gets `%root%` resolved.** Written into a global class's `_cssCustom`, it ships verbatim and matches nothing, while the page still returns 200 (Clemente, 2026-08-08). The same holds for an element-level `_cssCustom`: the render path (`Assets::normalize_element_custom_css()`, Bricks 2.4.4) only swaps the stored `#brxe-<id>` for the runtime selector inside loops and does no `%root%` substitution, so write `#brxe-<id>` literally (`#<_cssId>` when the element sets one). Verify on the rendered page; a literal `%root%` in the output is the tell, and the stored setting looks the same either way.

## Typed `_border` (flat shape — verified)

```php
'_border' => [
    'width'  => [ 'top' => '1', 'right' => '0', 'bottom' => '1', 'left' => '0' ],
    'style'  => 'solid',
    'color'  => [ 'id' => 'acss_import_base-light', 'name' => 'base-light', 'raw' => 'var(--base-light)' ],
    'radius' => [ 'top' => '2', 'right' => '2', 'bottom' => '2', 'left' => '2' ],
],
```

Width is a per-side object, style is a scalar, color is a single object, radius is a per-side object. Per-side nested shapes (`_border.bottom.{width,style,color}`) persist in the DB without error but emit zero border CSS. For "bottom border only," set `width.bottom = '1'`, other sides `'0'`. Full incident: `03`.

## SVG element

**Without `source`** (builder-saved on a sibling, then proven — MFH, 2026-11-04, Bricks 2.4.5): `'file' => [ 'id' => <att>, 'filename' => 'x.svg', 'url' => '…' ]` with no `source` key renders the file inline. `_attributes` carry `role` / `aria-*`; width and height go on a class. The attachment ID is per-install, so resolve it by filename in a script.

```json
{
  "source": "file",
  "file": { "id": "<attachment_id>" },
  "link": { "type": "...", "url": "...", "newTab": "...", "rel": "..." }
}
```

Color via typed `_typography.color` if the SVG uses `fill="currentColor"`, or via typed `_fill` / `_stroke` for a direct override. The SVG attachment must use `fill="currentColor"` for CSS color inheritance to work — otherwise it renders with a hardcoded fill.

**The `svg` element inlines the markup in every source mode** (`file`, `iconSet`, `dynamicData`, `code`; `includes/elements/svg.php` `render()`, re-read on Bricks 2.4.4). That is what makes it the right element when the SVG must inherit page CSS: `fill="var(--token, #fallback)"` or `currentColor` works in inline markup, and does nothing in an `<img src="….svg">`, which is a separate document the page's custom properties never reach. The element matters, not the source mode.

**Icon-set source** (builder-saved — Clemente, 2026-07-26, Bricks 2.3.12; `svg.php` reads `iconSet.svg.id`, re-read on 2.4.4):

```json
{ "source": "iconSet",
  "iconSet": { "library": "custom_set_<setId>",
               "svg": { "id": "<attachment_id>", "icon_id": "icon_<id>", "url": "<url>" } } }
```

- Same inner shape as the `icon` setting on `button` / `icon` / `text-link` (Icon settings below), under the key `iconSet`. Render needs only `iconSet.svg.id`, and that attachment must be `image/svg+xml`.
- Size it with the element's **own** typed `width` / `height` controls, not `_width` / `_height`; on a global class `{ "width": "2rem", "height": "2rem" }` emits. Icon-set SVGs usually carry `viewBox` and no intrinsic size, so an inherited `font-size` (the font-icon habit) sizes nothing and the icon fills its container. Let color follow the parent link through `currentColor` rather than setting a fill.
- Enumerate `bricks_icon_sets` / `bricks_custom_icons` before authoring any icon; the set the brief needs may already be installed (`03`).

**Dynamic-data source** (source-read — Clemente, 2026-05-19, Bricks 2.3.12, rendered; branch re-read on 2.4.4):

```json
{ "source": "dynamicData", "dynamicData": "{my_svg_tag}" }
```

- The tag is rendered in **image** context and may return SVG markup, an attachment ID (`[ $id ]`, which must be an SVG attachment, so `{featured_image}` on a WebP renders nothing), or an SVG URL.
- Returning markup keeps a brand SVG in the plugin rather than the Media Library: read the file, strip the XML declaration and comments, return the string from a custom tag (three-filter pattern below).
- **Builder-verified with an ACF image field** (SLVPR, 2026-10-21, Bricks 2.4.2; tree identical to the pre-save revision): `{ "source": "dynamicData", "dynamicData": "{acf_<image_field>}" }` with the field's return format `id` and the attachment an SVG — no custom tag needed. The file prints as-is: give it its own `role="img"` and `<title>`, and keep scripts and `on*=` attributes out of it, since nothing sanitizes it on the way out. A CLI `wp_insert_attachment()` doesn't need the site's SVG-upload setting; the media screen does.
- There is no `sources`-style responsive swap on the `svg` element. A different SVG per breakpoint means two elements toggled by `_display`, or the image element's `sources[]` (above) at the cost of CSS-variable styling.

## Custom dynamic tags (three-filter pattern)

```php
add_filter( 'bricks/dynamic_tags_list', function( $tags ) {
    $tags[] = array(
        'name'  => '{my_tag}',
        'label' => 'My Tag',
        'group' => 'My Group',
    );
    return $tags;
});

add_filter( 'bricks/dynamic_data/render_tag', function( $tag, $post, $context = 'text' ) {
    // REQUIRED on Bricks 2.3.x: $tag can arrive as a parsed-tag ARRAY, not the
    // '{my_tag}' string. Without this guard the site fatals on first render
    // (trim(): Argument #1 must be of type string, array given). Returning $tag
    // unchanged lets Bricks' native parsed-tag handler take over.
    if ( ! is_string( $tag ) ) return $tag;

    if ( $tag !== '{my_tag}' ) return $tag;
    return 'resolved value';
}, 10, 3 );

// Required separately for when the tag appears inside a larger content string
// AND for any tag used in an element _conditions (conditions resolve via
// render_content, never render_tag).
add_filter( 'bricks/dynamic_data/render_content', function( $content, $post, $context = 'text' ) {
    if ( ! is_string( $content ) || false === strpos( $content, '{my_tag}' ) ) return $content;
    return str_replace( '{my_tag}', 'resolved value', $content );
}, 10, 3 );
```

- **A tag used as an image source must register `render_tag` at priority 11 or later.** At 10 from a plugin it runs before Bricks' own `get_tag_value`, and an array return fatals (`03`, the image dynamic-source entry).
- `render_tag` handles a standalone tag; `render_content` handles a tag embedded in a string (e.g. `tel:{my_tag}` — the prefix makes it a content string, not a standalone tag). A tag used in both contexts needs both filters.
- **Element `_conditions` resolve via `render_content`, not `render_tag`** — a gate tag registered only on `render_tag` passes through as a literal, and a literal is non-empty, so `empty_not` is always true and the gate never fires. Register both. Boolean gate tags should return `'1'` or `''`.
- **When you refactor to a shared prefix guard, make it cover every prefix the tag map exposes** — a new tag with a different prefix silently fails the guard. Both failure modes are in `03`.
- Inside the render filter, `\Bricks\Query::get_loop_object()` returns the current loop item if called during a loop iteration.
- ACF field names in Bricks dynamic tags use an underscore, not a colon: `{acf_video_duration}`, not `{acf:video_duration}`.
- As the tag count grows, refactor from one-tag-per-filter-body to a single map array that all three filters iterate.

## Typed visual settings (verified — TAB, 2026-05-28 / 2026-05-31)

Read back from builder-saved pages via the golden rule. These four were the library's long-standing gaps (`_typography`, `_padding`/`_margin`, `_background`, `_gridTemplateColumns`) — all now captured.

**Layout**
- `_display`: `"grid"` | `"flex"` · `_direction`: `"row"` | `"column"` (**layout elements only** — `_flexDirection` elsewhere) · `_alignItems`: `"center"` | `"start"` | `"stretch"` · `_justifyContent` · `_flexWrap`: `"wrap"`
- Bricks `block` / `container` **default to flex column**, so `_direction:"column"` + `_rowGap` works *without* setting `_display`. (A class that only does this is redundant with ACSS `.gap--N` — see `03`.)
- `_columnGap` / `_rowGap`: token or value — `"var(--space-m)"`, `"0.6rem"`. **Layout elements only** (`section`/`container`/`block`/`div`) — on any other element the gap key is `_gap`, and `_direction` is `_flexDirection`. Wrong key for the element type = silent no-emit; see `03`.
- **Grid alignment uses separate keys.** On a `_display: "grid"` class, `_alignItems` / `_justifyContent` are the *flex* keys. Bricks emits **both** `align-items: initial` (from the grid gate) and the value you wrote, in settings-key order, so the result depends on which key comes first: `_display` before `_alignItems` → `initial` then `center` (center wins); `_alignItems` first → `center` then `initial` (initial wins). `_alignItemsGrid: center` emits `initial` then `center` and always wins (SLVPR, 2026-12-13, Bricks 2.5, in-memory CSS compile; corrects the earlier "the value is replaced" reading). Don't rely on key order. Use `_alignItemsGrid` / `_justifyItemsGrid` / `_justifyContentGrid` / `_alignContentGrid` (`includes/elements/container.php`, gated on `_display`). Verified — WCDP, 2026-09-13. Mechanism in `03`.
- `_gridTemplateColumns`: a **string** — `"90px 1fr auto"` or `"var(--grid-3)"`. Responsive via breakpoint suffix on the **outer** key: `"_gridTemplateColumns:tablet_portrait": "var(--grid-1)"`. **Layout elements only**, like the gap keys (`03`).
- `_gridAutoRows` / `_gridAutoColumns`: plain text, raw CSS (`"1fr"`) · `_gridAutoFlow`: select (`"row"` …). On the grid element/class; the UI gate on `_display = grid` is panel-only, the emitter just needs the class to set `_display: "grid"`. `_gridAutoRows: "1fr"` gives equal-height card rows with no measured min-height — **cancel it where the grid drops to one column** (`"_gridAutoRows:mobile_landscape": "auto"`) or every stacked card stretches to the tallest. Verified — WCDP, 2026-08-19.
- **Grid-item controls**, on the child (verified — WCDP, 2026-08-18; control definitions re-read on Bricks 2.4.2):
  - `_gridItemColumnSpan` → `grid-column`, `_gridItemRowSpan` → `grid-row`: plain **text** controls, so the value is raw CSS — `"span 2"`, `"1 / 3"`, `"auto"`. A bare `"2"` is valid but means placement at line 2 (`grid-column: 2`), not `span 2` (SLVPR, 2026-10-17: pinning a slider to the middle track of `auto minmax(0, 1fr) auto` so it holds its column when the arrows aren't output; `03`). Registered in `container.php`, so **layout elements only**.
  - `_gridItemJustifySelf` → `justify-self`: an `align-items`-type control (`"center"`, `"start"`, …), registered on layout elements and on every other element via `base.php`. Breakpoint form: `'_gridItemJustifySelf:tablet_portrait' => 'start'` emits inside the 991px media block (SLVPR, 2026-10-09).
  - There is **no** `_gridItemAlignSelf` on Bricks 2.4.2 — don't write it.
  - All take a breakpoint suffix on the outer key. A column span **must** be reset where the grid drops to one column (`"_gridItemColumnSpan:mobile_landscape": "auto"`): `span 2` in a one-column grid creates an implicit second column and overflows. Verify the reset landed inside the `@media` block (`03`).
- `_display` takes a breakpoint suffix too: `"_display:tablet_portrait": "none"` emits `@media (max-width: 991px) { .class { display: none } }` — the typed desktop-only hide, no `_cssCustom` media query (verified — WCDP, 2026-08-18).
- `_flexGrow`: `"1"` (emits `flex-grow: 1`; defined in `base.php` and `container.php`) — survived a builder save (WCDP, 2026-09-11). `_flexShrink`: `"0"` emits `flex-shrink: 0`; a zero string is not dropped (SLVPR, 2026-10-09).
- `_alignSelf`: `"flex-start"` | `"stretch"` (an `align-items`-type control). `stretch` emits `!important` plus `width: 100%`; see `03` (SLVPR, 2026-10-09, Bricks 2.4.2).
- `_opacity`: number control, `"0.5"` → `opacity: 0.5` · `_pointerEvents`: text control, `"none"` (SLVPR, 2026-10-09, Bricks 2.4.2; read from the control definitions, written by WP-CLI, rendered, survived a builder save).
- **Flex keys on a non-layout element** (rich text `text`): `_display: "flex"`, `_flexDirection: "column"`, `_gap: "var(--space-s)"` emit — the non-layout key set from `03`'s element-type entry, verified on `text` (SLVPR, 2026-10-09).
- `_width` / `_height`: `"100%"`, `"90px"`, `"var(--width-xl)"` · `_widthMax`: `"560px"` (note the `'100%'` special case in `03`). `_widthMax: "none"` emits `max-width: none` — needed for full-bleed negative-margin work, since Bricks caps every element at `max-width: 100%` (`03`; builder-verified — WCDP, 2026-09-11)
- **Number-unit controls take plain units and CSS function values alike.** `_width`, `_height`, `_widthMax`, `_heightMin` and the rest accept `"72ch"`, `"32rem"`, and also `clamp()`, `min()`, `calc()` and `var()`, which emit verbatim: the emitter appends a unit only to a bare number. The builder field may display **blank** for a function value (and the unit dropdown may not list `ch`); that's the input, not the CSS. Tested on Bricks 2.3.12 and 2.4.4, 2026-11-01 (Clemente harvest, in-memory render). Re-read the setting after anyone saves that element in the builder. Full entry: `03` → *Bricks number fields won't hold `clamp()` / `min()` / `var()` in the builder UI — but a headless write emits them fine*.
- `_overflow`: `"hidden"`, or any keyword (`"clip"` verified — SLVPR, 2026-10-09) · `_aspectRatio`: a **scalar string** — `"4/3"`, `"1"` (not an object)
- Absolute positioning: `_position: "relative"|"absolute"`, `_top`/`_right`/`_bottom`/`_left`: `".8rem"`, `_zIndex: "2"`
- **Sticky** (verified — Clemente, 2026-08-07, rendered: the rail held at its `_top` through a 1400px scroll). `sticky` is a valid `_position` option (`setup.php` `control_options['position']`: `static` | `relative` | `absolute` | `fixed` | `sticky`):
  ```php
  '_position' => 'sticky', '_top' => '2rem',
  '_position:tablet_portrait' => 'static',   // release it where the grid collapses
  ```
  The parent needs `align-items: start` (on a `_display: "grid"` element that's `_alignItemsGrid: "start"`, per the grid alignment keys above), or the item stretches to the row height and has no room to travel.
- `_objectPosition`: a plain **string**, `"center top"` or a percentage pair `"50% 30%"`, paired with `_objectFit`. On the image element it emits on the dual-route selector, `.class:not(.tag), .class img { object-position: … }` (Clemente, 2026-08-07, rendered; percentages SLVPR, 2026-10-09).

**Spacing**
```php
'_padding' => [ 'top' => 'var(--space-m)', 'bottom' => 'var(--space-m)' ],  // partial keys allowed
'_margin'  => [ 'left' => 'auto', 'right' => 'auto' ],                      // 'auto' for centering
'_padding:mobile_landscape' => [ 'top' => '4px', 'bottom' => '4px' ],    // partial keys hold at breakpoints too
```

Partial keys work at breakpoints because typed spacing emits **longhands** (`padding-top`, …), never the shorthand, so the base sides a breakpoint object omits are untouched. Restating unchanged sides is noise — prune to the deliberate deviation. Verified — WCDP, 2026-09-14 (base `padding-left` held across the boundary).

**Typography**
```php
'_typography' => [
    'font-family'    => 'custom_font_169',   // named families MUST use custom_font_<id> — see 03
    'font-size'      => 'var(--h4)',         // or '0.85rem'
    'font-weight'    => '600',
    'letter-spacing' => '0.1em',
    'text-transform' => 'uppercase',
    'text-align'     => 'center',
    'line-height'    => '1.3',
    'color'          => [ 'raw' => 'var(--token)' ],   // {raw} alone works; fuller {id,name,raw} also valid
],
'_typography:tablet_portrait' => [ 'font-size' => '3rem' ],   // breakpoint on the OUTER key
```
- `'_typography' => [ 'text-decoration' => 'none' ]` — `text-decoration` is in Bricks' typography key list, so link classes need no `_cssCustom` for it (verified — SLVPR, 2026-10-09, Bricks 2.4.2, header/footer/404, builder save clean).
- Breakpoint-only flex on a `text-link` class: `_display:mobile_landscape`, `_alignItems:mobile_landscape`, `_heightMin:mobile_landscape` give a touch row with no `@media` in custom CSS (SLVPR, 2026-10-09).

**Background**
```php
'_background' => [ 'color' => [ 'raw' => 'var(--token)' ] ],   // {raw}-only works even for non-ACSS child-theme tokens
```

**Pseudo-state suffix and transition** (verified — WCDP, 2026-08-19, read back from builder-saved global classes on a sibling install):
```php
'_border:hover'     => [ 'color' => [ 'raw' => 'var(--primary)' ] ],  // partial: only the changed props
'_typography:hover' => [ 'color' => [ 'raw' => 'var(--token)' ] ],    // text-decoration etc. too
'_cssTransition'    => 'border-color .2s ease, transform .2s ease',   // plain string, raw CSS value
```
The `:hover` suffix rides the **outer** key exactly like a breakpoint suffix, and the value is a *partial* of the base control's shape. Emits `.class:hover { … }` at `(0,2,0)`. Element-level control keys take it too (`subMenuBackground:hover`, `buttonBorder:hover` on nav/pagination elements).

**Filters, blend mode and isolation** (builder-verified — pkjsupport, 2026-10-07, Bricks 2.4.2; read from the control definitions and the CSS generator, rendered, then survived a builder save):
```php
'_cssFilters'   => [ 'saturate' => '0', 'contrast' => '110', 'brightness' => '115' ],
// Bricks appends the unit (% for brightness/contrast/invert/opacity/saturate/sepia, px blur, deg hue-rotate)
// and emits in array order. There's no grayscale key: saturate 0 is grayscale.
'_mixBlendMode' => 'multiply',   // select, Setup::$control_options['blendMode'] (normal … luminosity)
'_isolation'    => 'isolate',    // select, auto | isolate
```
On the **image** element, `_cssFilters` is re-routed to `&:not(.tag), img`, so the filter lands on the `<img>` whether or not the image has a wrapper tag; `_mixBlendMode` stays on the element root. Brand duotone with no `_cssCustom`: the wrapper takes `_background` (the brand color) plus `_isolation: isolate`, and the image takes `saturate(0)` plus `multiply`.

**Box shadow** (source-read, not builder-saved — Clemente, 2026-08-03, Bricks 2.3.12; emitter re-read on 2.4.4, `includes/assets.php` → `case 'box-shadow'`; control `_boxShadow` in `elements/base.php`, type `box-shadow`):
```php
'_boxShadow' => [
    'values' => [ 'offsetX' => '1rem', 'offsetY' => '1rem', 'blur' => 0, 'spread' => 0 ],
    'color'  => [ 'raw' => 'var(--token)' ],
    // 'inset' => true,   // the key's presence alone prepends `inset` (isset test)
],
'_boxShadow:mobile_landscape' => [ /* same shape; breakpoint on the OUTER key */ ],
```
- Emits `box-shadow: [inset] offsetX offsetY blur spread color`, in that order. A missing value defaults to `0`.
- A non-zero **number** gets `px` appended (`16` → `16px`); a string passes through (`'1rem'`). A numeric `0` gets no unit and emits `0`.
- **An absent `color` emits `transparent`**, so a shadow written without one is invisible.
- Use `color.raw`. An `id` resolves only against Bricks' own color palette; an id it doesn't know (ACSS's `acss_import_*` ids, for one) with no `raw` beside it emits no color at all, and the shadow falls back to `currentColor`.
- A shadow takes no layout space: a large offset can overflow the page at narrow viewports, where the side gutter is all the room there is. Check `document.documentElement.scrollWidth`.

**Two-color border.** Typed `_border` is single-color. For e.g. a gold top plus a light all-round: set 1px all sides via typed `_border`, then add `_cssCustom: ".class{ border-top:3px solid var(--secondary); }"` (literal selector).

## Element envelope (verified — VMG, 2026-06-06)

The wrapper every element is written in. The traps in each field have their own `03` entries; this is the shape.

```php
[
  'id'       => 'abc123',   // alphanumeric, never all-numeric; 6 chars = house convention — see 03
  'name'     => 'block',
  'parent'   => 'xyz789',
  'children' => [ 'def456' ],   // MUST be populated — parent alone renders empty shells (03)
  'label'    => 'Optional builder label',
  'settings' => [
      '_cssGlobalClasses' => [ 'clsID1', 'clsID2' ],  // class IDs, NOT names — see 03
      '_cssClasses'       => 'raw-class other',        // string — dynamic-data-parsed
      '_cssId'            => 'my-hook',                // id attr; the stable PHP-filter hook (03)
      '_attributes'       => [ [ 'id' => 'a1', 'name' => 'href', 'value' => '/?add-to-cart={post_id}' ] ],
      'tag'               => 'custom',
      'customTag'         => 'article',
  ],
]
```

- `_cssClasses` and `_cssGlobalClasses` are independent. A name in `_cssClasses` lands in the HTML `class` attribute but links no Global Class CSS; only an id in `_cssGlobalClasses` does. The reverse trap: cloning or rebuilding an element from its `_cssGlobalClasses` alone silently drops whatever rode in `_cssClasses` (framework utilities, JS hooks), so readbacks must print the full settings (`03`; Clemente, 2026-07-26).
- Both `_cssClasses` (the raw string) and `_attributes[].value` are **dynamic-data-parsed** — `value: "/?add-to-cart={post_id}"` resolves per loop item, which is how you build per-item links with no PHP. See `03` for the loop-aware-tag delimiter caveat.
- Non-native tags: `tag: 'custom'` + `customTag: '…'` (see Block HTML tag options above for what's native).

**Component instance** (builder-saved — Clemente, 2026-07-25, read back from an instance placed in the builder). Each placement of a Bricks component in a page or template is a single stub element:

```php
[ 'id' => 'abc123', 'name' => 'section', 'parent' => 0, 'children' => [], 'settings' => [],
  'label' => 'Optional builder label', 'cid' => '<component id>' ]
```

- `name` is the component's root element type, `cid` points at the component, and `children` / `settings` stay empty: the tree lives once in the **`bricks_components` option** (each component's own `elements` array), not in post meta.
- So any audit keyed on post meta (orphan-class sweeps, dynamic-tag usage scans, `_cssCustom` sweeps) must also walk `bricks_components`, or it reports a component's classes as unused (`03`).

## Photo-in-wrapper (the standard for any contained image)

Two elements — a wrapper (block) carrying the box, an image inside carrying object-fit. **Do not collapse this into an image-as-figure for aspect-ratio'd photos** — the image element's `_aspectRatio` dual-routes to the inner img and the figure collapses (`03`).

```php
// wrapper class (block; add tag:"figure" if it needs a figcaption)
[ '_aspectRatio' => '3/4', '_overflow' => 'hidden', '_background' => [...], '_border' => [ 'radius' => [...] ] ]
// image class
[ '_width' => '100%', '_height' => '100%', '_objectFit' => 'cover' ]
// image element settings
[ 'image' => [ 'useDynamicData' => '{featured_image}', 'size' => 'medium' ] ]
```
Circle (author photo): wrapper `_aspectRatio: "1"` + `_border.radius` = `var(--radius-circle)`.

## Query Loop — ACF field (relational rendering, no custom code)

Any ACF **Relationship** or **Post Object** field on the current post is auto-exposed as a query loop:

```json
{ "hasLoop": true, "query": { "objectType": "acf_<field_name>" } }
```

**`objectType` is exactly `acf_<field_name>` — no fixed infix.** Bricks registers the loop tag as literally `'acf_' . $field['name']` (`provider-acf.php`). A field named `performers` is `acf_performers`, full stop — do not pattern-match a longer field name (e.g. a project's own `post_related_service` field, which is `acf_post_related_service` only because that's its literal name) into a perceived `acf_post_related_<x>` convention. When in doubt, grep `provider-acf.php`'s tag-registration line rather than inferring from an example.

- Post Object → 1 iteration; Relationship → N. The loop item is the **related post**, so post-context tags (`{post_title}`, `{post_url}`, `{acf_<field>}`, `{post_terms_*}`) resolve per-item — **including LINK-type settings** (a `link: {type:'meta', useDynamicData:'{post_url}'}` control resolves correctly per item), provided the loop is anchored correctly (see the `hasLoop` placement note below). An earlier version of this entry said LINK tags do not resolve per-item; that was a misdiagnosis of the placement bug, not a real limitation — corrected THM, 2026-08-30, see `03`.
- **`hasLoop` only works on `block` / `div` / `section`** (anything extending `Element_Container` — that's the only code path that actually dispatches a `\Bricks\Query` and repeats the element). Setting `hasLoop` on a leaf element (`text-link`, `heading`, `text-basic`, etc.) is silently accepted and persists in the DB, but does nothing — the element renders once, in the *parent* loop's context. Nest the tag-bearing leaf element one level inside a looped container instead; it inherits the correct context automatically. Full incident: `03`.
- **Repeater** loops work too (`objectType: acf_<repeater>`), including **options-page** repeaters (WCDP: five of them, builder-save verified, 2026-08-22) — **at the top level of the field group, not nested in an ACF group**, which registers no loop (SLVPR, 2026-10-17; `03`) — but subfield tags are namespaced: `{acf_<repeater>_<subfield>}`. The bare subfield tag prints literally.
- **On a repeater loop the loop object is a row array, not a `WP_Post`.** `\Bricks\Query::get_loop_object()` returns whatever the loop iterates; for `acf_<repeater>` that is the row's associative array keyed by sub-field name. A custom tag that assumes `instanceof \WP_Post` silently renders empty text there. Branch on the type (verified — WCDP, 2026-08-22):
  ```php
  $row = \Bricks\Query::get_loop_object();
  if ( is_array( $row ) && ! empty( $row['my_subfield'] ) ) { /* repeater row: read sub-fields by name */ }
  elseif ( $row instanceof \WP_Post )                     { /* post loop: use $row->ID */ }
  ```
  This is what makes computed-from-the-row tags possible (e.g. initials derived from a `name` sub-field, so the client never maintains a second field in step with the first).
- **`gallery` and `image` fields are NOT loopable** — they aren't `CONTEXT_LOOP`. Use a custom query type. See `03`.

## Query Loop — Terms (verified — SLVPR, 2026-10-11, Bricks 2.4.2)

```php
// Terms of the current post, in the order they were assigned
'query' => [ 'objectType' => 'term', 'taxonomy' => [ '<tax>' ], 'current_post_term' => true ],
```
- Entry order needs `register_taxonomy( …, [ 'sort' => true, 'args' => [ 'orderby' => 'term_order' ] ] )` (`03`: the classic tag box re-sorts on save without `args`), plus `bricks/terms/query_vars` (keyed on a marker class) setting `orderby => 'term_order'`: WordPress honors it only with `object_ids`, which `current_post_term` sets just before that filter runs.
- Set `number` explicitly (or `0` in the same filter): unset, a term loop silently caps at Settings → Reading posts per page (`03`).

## Hide-when-empty (two verified mechanisms)

- **Loop on the section element** — when the query returns 0, the section + subtree render 0 times → entirely absent. Cleanest whole-section hide.
- **`_conditions` on the section** — the Conditions schema above, `compare: "empty_not"`. Note conditions read an ACF `true_false` as raw `"1"`/`""` (not "True"/"False"), and custom gate tags need `render_content` registered. Both in `03`.

## Archive template conditions

```php
// CPT archive  (/projects/)
[ 'main'=>'archiveType', 'archiveType'=>['postType'], 'archivePostTypes'=>['project'] ]
// Taxonomy archive  (/projects/category/{term}/)
[ 'main'=>'archiveType', 'archiveType'=>['term'], 'archiveTerms'=>['project_category::all'] ]
// Specific page (scores 8 — beats a `main:any` default)
[ 'id'=>'cnd001', 'main'=>'ids', 'ids'=>[ $page_id ] ]
```
The keys are `archivePostTypes` / `archiveTerms` — **not** `postType` / `taxonomy`, which are silently ignored and match every archive (`03`). One template can hold both conditions. The built-in `post` type needs the `page_for_posts` workaround instead (`03`). The archive template's `_bricks_template_type` is `'archive'`.

**CPT single template** (verified — WCDP, 2026-08-20, builder-saved readback from a sibling install): the type is **`'content'`, not `'single'`**:
```php
update_post_meta( $id, '_bricks_template_type', 'content' );
update_post_meta( $id, '_bricks_template_settings', array_merge(
    (array) get_post_meta( $id, '_bricks_template_settings', true ),
    [ 'templateConditions' => [ [ 'main' => 'postType', 'postType' => [ 'my_cpt' ] ] ] ]
) );
```
**Merge `_bricks_template_settings`, never replace it.** The same meta holds the builder preview post (`templatePreviewType`, `templatePreviewPostId` as an ID string), so a wholesale write wipes it on every re-run of the script (SLVPR, 2026-10-10, Bricks 2.4.2; `03` → "Bricks template build scripts must merge `_bricks_template_settings`, not replace it"). Every snippet below follows the same rule.
Don't write `'single'`: it isn't a registered template type (`setup.php` registers `content`, labeled "Single"). It only appears to work because `Database` buckets every type other than header, footer, section and popup into the `body` list, so the builder's type listing can misbehave on it while the front end renders (source-read — Clemente harvest, 2026-11-01, Bricks 2.4.4).

The template applies **whether or not the CPT is in Bricks' own `postTypes` setting.** `Helpers::is_post_type_supported()` gates only the builder edit affordances and the `database.php` fallback that makes a post's own `_bricks_page_content_2` its content; condition matching runs regardless. So a CPT can be closed to the builder (editors can't open Bricks on a single record) and still render through a Bricks single template (verified — Clemente, 2026-08-07, with `postTypes` = pages only).

**Error (404) template** (verified — WCDP, 2026-08-18, Bricks 2.3.10; from `includes/database.php` — `is_404()` → content type `error`, condition `main === 'error'` scores 8 — and proven by a live 404 render with full header/footer):
```php
update_post_meta( $id, '_bricks_template_type', 'error' );
update_post_meta( $id, '_bricks_editor_mode', 'bricks' );
update_post_meta( $id, '_bricks_template_settings', array_merge(
    (array) get_post_meta( $id, '_bricks_template_settings', true ),
    [ 'templateConditions' => [ [ 'id' => 'cnderr', 'main' => 'error' ] ] ]
) );
// tree goes in _bricks_page_content_2 — error renders as a content-type template
```
Re-verified on Bricks 2.4.3 (VMG, 2026-10-18): same meta, live 404 render, builder open-and-save round-trip left every key intact.

**Maintenance template** (verified — VMG, 2026-10-18, Bricks 2.4.3; from `includes/maintenance.php` + `admin/admin-screen-settings.php`, builder round-trip clean). There is **no** `maintenance` type: the Settings dropdown lists `content` templates, and the template carries **no conditions** so it renders on no real page. Wiring and traps: `03` → "Bricks maintenance mode serves a plain unbranded page…".
```php
update_post_meta( $id, '_bricks_template_type', 'content' );
update_post_meta( $id, '_bricks_editor_mode', 'bricks' );
update_post_meta( $id, '_bricks_template_settings', [] );   // no templateConditions, on purpose; first write only: a re-run wipes a preview post set in the builder, so unset templateConditions on the existing array instead
// tree in _bricks_page_content_2 (wp_set_current_user( <admin_id> ) first, `00`)
$gs = get_option( 'bricks_global_settings' ); $gs['maintenanceTemplate'] = (string) $id;   // inert until maintenanceMode is set
update_option( 'bricks_global_settings', $gs );
```
Preview without enabling the mode at `/template/<slug>/` as a logged-in admin (logged out gets a 301). The preview always shows header/footer; live maintenance renders them only when `maintenanceRenderHeader` / `maintenanceRenderFooter` = `'1'`.

Same map: `is_search()` → type `'search'` with condition `main: 'search'`; archives → `'archive'`.

## Bricks Query Filters — taxonomy order and button-mode pills (verified — THM, 2026-08-11 / THT, 2026-09-16; re-read THT, 2026-10-05, Bricks 2.3.12 `includes/elements/filter-base.php`)

Applies to `filter-select` / `filter-checkbox` / `filter-radio` bound to a taxonomy.

**Explicit term order from term meta:**
```php
'filterTaxonomyOrderBy'      => 'meta_value_num',
'filterTaxonomyOrderMetaKey' => 'my_term_order',
```
⚠️ The key is passed to `get_terms()` as `meta_key`, which is a **join**: a term with no row for that key is dropped from the filter entirely, not sorted last. Seed the meta on `created_term` so a term the client adds later still appears (`03`).

**Pill styling, typed.** These controls register only when `displayMode` is `'button'` (`required => [ 'displayMode', '=', 'button' ]`), which is why the builder hides them until Mode is switched:
```php
'displayMode'                 => 'button',
'buttonBackgroundColor'       => [ 'raw' => 'var(--primary-light)' ],
'buttonBorder'                => [ … ],   // emits ONLY border-color
'buttonTypography'            => [ … ],
'buttonActiveBackgroundColor' => [ 'raw' => 'var(--primary)' ],
'buttonActiveBorder'          => [ … ],
'buttonActiveTypography'      => [ … ],   // targets the right node for active text color
'buttonOptionsGap'            => '…',
```
They emit against `&[data-mode="button"] .bricks-button` and `… .bricks-button.brx-option-active`. `buttonBorder`'s `css[]` maps a single property, `border-color`, so width, style and radius in it persist and emit nothing. Radius is the one legitimate `_cssCustom`:
```php
'_cssCustom' => '.my-filter[data-mode="button"] .bricks-button { border-radius: var(--radius-xl); }',
```

## post-content element

Renders `the_content()` with **no element settings** — just a Global Class. Style rendered descendants via that class's `_cssCustom` (`.class h2`, `.class blockquote`, …) since they have no typed control; add `scroll-margin-top` for in-content anchor jumps. No vertical margins on `h2` / `p` there: ACSS's flow spacing owns them (`03`).

## Button (dynamic CTA)

```json
{ "text": "{acf_cta_text}", "style": "btn--primary",
  "link": { "type": "meta", "useDynamicData": "{acf_cta_url}" } }
```
`type` MUST be `"meta"` for dynamic hrefs — `"external"` is literal-`url`-only and emits **no href at all** (`03`).

- A button with **no `link` setting** renders as `<span class="bricks-button …">` — fully styled, no anchor, inert (verified — WCDP, 2026-08-20). Useful deliberately; also the tell when a button unexpectedly won't click — check for a missing or invalid `link` key.
- The reverse: once `link` is non-empty the element renders `<a>`, so it is the wrong element for a control that does not navigate — use a layout element with `customTag: 'button'` (Block HTML tag options above).
- Icon on a button: see Icon settings below.
- **Outline variant** `[stack:acss]` (Clemente, 2026-05-27, rendered): `'style' => 'btn--neutral', 'outline' => true` rendered `class="… btn--outline bricks-color-btn--neutral"`. Bricks tests `isset( $settings['outline'] )` (`button.php`), so `outline => false` is also ON: write `true` or omit the key. With `outline` set, the style lands as `bricks-color-<style>` instead of `bricks-background-<style>`. ⚠️ **The color half depends on the site's ACSS button setup.** On at least one ACSS config (3.3.6, governance-minimal palette) `btn--neutral` emits **zero** CSS while `btn--outline` does, so this exact pair renders an outline with no neutral color. Grep the generated `automatic-bricks.css` for the class name before relying on any `btn--<color>` (`03`).
- **`tag` is free text on the Button, not a select** (verified — THT, 2026-10-05, Bricks 2.3.12 `includes/elements/button.php` ~L24: `'type' => 'text'`, placeholder `span`, shown only when `link` is empty). Write the real tag name, `'tag' => 'button'`, and **no `customTag`**. The `tag: 'custom'` + `customTag` pair from Block HTML tag options does not apply here: `'custom'` fails the allowed-tags validation with a builder error telling you to extend `bricks/allowed_html_tags`, which can never fix it (`03`).

## Icon settings — custom icon sets (verified — WCDP, 2026-08-18)

Custom icon sets are **`wp_options` state, not code**: Bricks has no filter to register one, and each icon row binds to an attachment ID on that install. Rebuild the set per install from the SVG files — `bin/bricks-icon-import.php` in this repo does it idempotently (`ICON_SET=<name> ICON_SRC=<dir|files> wp --user=1 eval 'include ".../bin/bricks-icon-import.php";'`, `ICON_DRY=1` to preview). The silent-nothing failure when an attachment doesn't resolve is in `03`.

Option shapes (read from a working install):
```json
// bricks_icon_sets
[ { "id": "set_abc123xyz", "name": "MySet" } ]

// bricks_custom_icons — one entry per icon
[ { "id": "icon_def456uvw", "name": "arrow-right-line",
    "url": "https://<site>/wp-content/uploads/<yyyy>/<mm>/arrow-right-line.svg",
    "setId": "set_abc123xyz", "attachment_id": 53 } ]
```

Element setting — **identical on `button`, `icon` and `text-link`** (8 usages read back from a builder-saved page):
```php
'icon' => [
    'library' => 'custom_set_abc123xyz',       // "custom_" . <setId>
    'svg'     => [ 'id' => 59, 'icon_id' => 'icon_def456uvw', 'url' => '<url>' ],   // id = attachment, icon_id = the icon row
],
'iconPosition' => 'right',                     // button + text-link; absent on the icon element
```

- **The `svg` element's icon variant is verified** (builder-saved — Clemente, 2026-07-26; source-confirmed). It is `source: "iconSet"` with this same inner shape under the key `iconSet`, not `icon`. Shape and sizing traps: SVG element above. (Until 2026-11-01 this bullet said the variant was unverified.)
- Bake `fill="currentColor"` and `aria-hidden="true"` into the files at import: Bricks inlines the SVG verbatim, and a button's icon renders with no attributes at all, so there is no per-element place to set either. `render_svg()` replaces an existing `aria-hidden` rather than duplicating it.
- Bricks inlines the file contents, so the filename never appears in rendered HTML — don't count icons by grepping for it. Icons inside a query loop render once per iteration.
- The same `icon` shape feeds BricksExtras icon controls (`prevIcon` / `nextIcon` on the Pro Slider Control below).
- **On the standalone `icon` element, `iconSize` and `iconColor` misbehave with a custom-set SVG** (THT, 2026-09-06): `iconSize` emits only `font-size`, which an inlined SVG with no `width` ignores (it grows to fill its flex row), and `iconColor` emits `fill` as well as `color`, painting a stroke-only icon solid. Size it with typed `_width` / `_height` and add `fill: none` in `_cssCustom`. Prefer the `svg` element for a stroke icon where the `icon` element's own behavior (e.g. `isAccordionIcon`) isn't needed; its typed `height`/`width` don't emit `fill`. (Its icon-set variant is in SVG element above.) Full entry in `03`.

## BricksExtras ProSlider

Element type is `xproslider`. Each slide block (typically `block` with `tag: "li"`) MUST carry the identity classes, or the SSR markup lacks them until Splide's JS initialises — slides flash unstyled, and screen readers that don't wait for JS miss the carousel semantics:

```php
'_hidden' => [ '_cssClasses' => 'x-slider_slide splide__slide' ]
```

**Control values are typed by control, and the wrong type fails OPEN — read the control definition before writing one** (`grep -n -A10 "controls\['<key>'\]" wp-content/plugins/bricksextras/components/classes/x-pro-slider.php`). The builder never produces an invalid value, so a builder-saved readback does not protect a CLI write here:

| Control type | Examples | How BE reads it | Write |
|---|---|---|---|
| checkbox | `pagination`, `pauseOnHover`, `pauseOnFocus` | `isset( $settings['x'] )` | **`true`, or omit the key.** `false` is *set*, so **`false` = ON** — `pagination => false` renders dots. |
| checkbox, value passed through | `rewind` | `isset()` then the value | `true`; `false` happens to work here, but omit it anyway — the checkbox rule is the safe default |
| select of strings | `arrows` (`'true'`/`'false'`), `keyboard` (`'false'`/`'focused'`/`'global'`), `autoplayscroll` (`'autoplay'`/`'autoscroll'`/`'none'`) | value passed through | **One of the literal option strings.** A boolean is not an option: `keyboard => true` was coerced to `'global'` and hijacked the arrow keys document-wide. |
| numeric strings | `interval`, `speed` | value | `'4000'` |

`arrows => true` (boolean) is silently dropped. There is no `autoplay` key on BE 1.7.4 (this table once listed one as a boolean) — autoplay is `autoplayscroll => 'autoplay'`. A builder save did not reintroduce omitted checkbox keys (BE 1.7.1), but re-read after one anyway. Same `isset()` mechanism as the Bricks Form `redirectAdminUrl` below; full entry in `03`. **Correction, WCDP 2026-09-14:** this table previously listed `pagination` and `pauseOnHover` as booleans; that shape rendered dots with `pagination => false`.

`arrows => 'false'` is correct but BE copies the raw string into its per-breakpoint config, where `"false"` is truthy, so Splide builds a `.splide__arrows` wrapper anyway. **Harmless** — BE's own CSS hides any `.splide__arrows:not(.x-splide__arrows)`, expecting arrows to come from `xproslidercontrol` (below). Don't write a rule to hide them.

`listTag: 'ul'` + a slide with `tag:'li'` gives proper list semantics.

**Slide padding — two traps, both on the slide:**
- BE's `proslider.css` ships `.x-slider_slide { padding: 4rem 1rem }` — right for card carousels, wrong for a ticker, logo strip or quote rotator (a single text line became a 173px band). Zero it with a typed `_padding` on your own slide class; typed won against BE's `(0,1,0)` with no escalation (WCDP, 2026-09-14).
- `slidePadding` is **not** Splide's `padding` option — it emits `#brxe-<id> .x-slider_slide { padding }` at ID specificity, crushing the card's own padding. Leave it unset when the slide *is* the card (WCDP, 2026-09-11; `03`).

**Query-loop slide** (builder-verified — WCDP, 2026-09-11, zero strips):
```php
[ 'name' => 'xproslider', 'settings' => [
    'perPage' => 3, 'perPage:tablet_portrait' => 2, 'perPage:mobile_landscape' => 1,   // breakpoint suffix on the outer key
    'perMove' => 1, 'gap' => '32px', 'arrows' => 'false', 'rewind' => true, 'listTag' => 'ul' ] ],   // arrows STRING; pagination omitted = none
[ 'name' => 'block', 'parent' => '<slider-id>', 'settings' => [
    'tag' => 'li', '_hidden' => [ '_cssClasses' => 'x-slider_slide splide__slide' ],
    'hasLoop' => true, 'query' => [ 'objectType' => 'post', 'post_type' => [ 'my_cpt' ], 'posts_per_page' => 6 ],
    '_cssClasses' => 'prefix-marker' ] ],
```
`_hidden._cssClasses` and the user `_cssClasses` both render (verified in the DOM).

## BricksExtras Pro Slider Control — nav arrow (verified — WCDP, 2026-09-11, BE source `x-pro-slider-control.php` + builder save)

```php
[ 'name' => 'xproslidercontrol', 'settings' => [
    'controlType' => 'navArrow', 'navType' => 'prev',   // 'next' + nextIcon / nextAriaLabel for the other
    'slider'      => 'section',                         // finds the slider in the same <section>
    'buttonType'  => 'icon',
    'prevIcon'    => [ 'library' => 'custom_set_abc123xyz', 'svg' => [ 'id' => 115, 'icon_id' => 'icon_def456uvw', 'url' => '<url>' ] ],
    'prevAriaLabel' => 'Previous items' ] ],
```

Renders `<div class="x-slider-control" data-x-slider-control='{…"type":"navArrow"}'><button class="x-slider-control_nav x-slider-control_nav--prev" type="button" disabled aria-label="…">`. The button ships `disabled` and BE's JS enables it — curl shows it disabled. Style through a global class on the root: the `navbutton*` controls are element-level BE CSS and hit the CLI-regen gap (`03`).

## BricksExtras Pro Accordion — child tree (verified — MMHN, 2026-07-21 build; builder-save readback clean 2026-09-06)

Element type `xproaccordion`; opt-in `bricksextras_pro_accordion`. The child tree is replicated from the plugin's own `get_nestable_item()` (`components/classes/x-pro-accordion.php`), i.e. exactly what the builder inserts:

```
xproaccordion                  faqSchema OFF (default — leave it unset)
└ block                        _hidden._cssClasses = x-accordion_item      ← put the query loop here to repeat items
   ├ block tag=h4              _hidden = x-accordion_heading-wrapper
   │  └ block                  _hidden = x-accordion_header   (+ _alignItems/_direction/_justifyContent/_flexWrap,
   │     │                                                     _attributes role=button, tabindex=0)
   │     ├ text-basic tag=span _hidden = x-accordion_title
   │     └ icon                _hidden = x-accordion_icon
   └ block                     _hidden = x-accordion_content
      └ div                    _hidden = x-accordion_content-inner
```

- The identity classes go in **`_hidden._cssClasses`**, never `_cssGlobalClasses`: BE's JS finds its parts by those names and breaks silently without them. Your styling classes ride alongside in `_cssGlobalClasses`.
- **`faqSchema` stamps `itemscope itemtype=FAQPage` on `<body>`** (site-scoped, via `bricks/body/attributes`). Where a plugin owns JSON-LD, leaving it off is the only way to emit exactly one FAQPage (`03`).
- BE's visual defaults are `:where()` (zero specificity), so one class overrides them. State rules like `.x-accordion_header[aria-expanded=true] .brxe-icon` sit at (0,2,1); beat those with a doubled class.
- The same `get_nestable_item()` read works for any BE nestable element: it is builder-authoritative by construction.

## Bricks native Form element — auth action settings (verified — Highland, 2026-08-04, Bricks 2.3.10)

Read back from working login / lost-password / reset-password forms. The action set lives in **`actions` (plural array)** — not `action`. Field bindings are by **field id**, not name:

```php
// LOGIN
'actions'          => [ 'login', 'redirect' ],
'loginName'        => 'e5b556',   // <- ids from settings.fields[].id
'loginPassword'    => 'ba4114',
'loginRemember'    => 'grxbiw',
'redirectAdminUrl' => true,       // present = redirect to wp-admin

// LOST PASSWORD
'actions'                   => [ 'lost-password' ],   // note the hyphen
'lostPasswordEmailUsername' => 'e5b556',

// RESET PASSWORD
'actions'          => [ 'reset-password', 'redirect' ],
'resetPasswordNew' => 'e5b556',
'redirect'         => '{site_login}',   // dynamic tags ARE rendered here
```

- `redirect` + `redirectAdminUrl` are **not** mutually exclusive — the admin branch overwrites the rendered redirect and re-wraps the *raw* string. To use a dynamic redirect, `redirectAdminUrl` must be **unset**, not `false` (the code tests `isset()`). Full mechanism in `03`.
- The reset form needs **no** hidden key/login fields — Bricks renders `form-field-key` / `form-field-login` itself from `$_GET` whenever `resetPasswordNew` is set and `reset-password` is in `actions`.
- `?redirect_to=` is honored **only** when no redirect action is configured.
- **Login error message** (source-read and tested — MFH, 2026-11-04, Bricks 2.4.5, `form/actions/login.php`): `'loginErrorMessage' => 'Incorrect username or password.'`. Rendered through `render_data`, and replaces the `wp_signon()` error, which otherwise names the username. The `login_errors` filter never runs on this form (`01`).

**Field `autocomplete`** (source-read — Clemente, 2026-07-26, Bricks 2.3.12; re-read on 2.4.4, `includes/elements/form.php`): a plain text key on the field row, no JS needed for password-manager hints.
```php
[ 'type' => 'password', 'autocomplete' => 'current-password' ]   // 'username' | 'new-password' | 'email' | 'off' …
```
- The control registers for `text`, `textarea`, `email`, `number`, `password`, `tel` and `url` fields, and the value goes through dynamic data before it lands as the `autocomplete` attribute.
- A honeypot field (`isHoneypot`) is forced to `autocomplete="off"` whatever you write.

**Email action recipient** (verified — THM, 2026-08-29; re-read THT, 2026-10-05, Bricks 2.3.12 `includes/integrations/form/actions/email.php` L17):
```php
'actions'       => [ 'email' ],                 // plus any others
'emailTo'       => 'custom',                    // the literal sentinel, never an address
'emailToCustom' => '{acf_support_email}',       // address or dynamic tag; render_data() parses it
```
Put an address straight on `emailTo` and the `=== 'custom'` test fails, so the email silently goes to `admin_email` (`03`).

**Form styling keys and the password toggle** (verified — WCDP, 2026-09-13, Bricks 2.3.13; read back from builder-saved auth pages on a sibling install, rendered and function-tested on WCDP):

Class-level styling keys on the `form` element that emit — typed shapes, so they go on a global class like any other typed setting:
```php
'labelTypography'             => [ … ],   // typography shape, incl. text-transform
'fieldTypography'             => [ … ],
'placeholderTypography'       => [ … ],
'fieldBackgroundColor'        => [ 'raw' => 'var(--white)' ],
'fieldBorder'                 => [ … ],   // flat _border shape
'fieldPadding'                => [ 'top' => '…', 'right' => '…', 'bottom' => '…', 'left' => '…' ],
'fieldMargin'                 => [ … ],   // side object
'submitButtonWidth'           => '100',
'submitButtonBackgroundColor' => [ 'raw' => 'var(--primary)' ],
'submitButtonTypography'      => [ … ],
'submitButtonBorder'          => [ … ],
'submitButtonMargin'          => [ … ],
```
There is **no submit hover control** — the hover state is the one legitimate `_cssCustom` on a form class.

Password field with the eye toggle (an entry in `settings.fields[]`):
```php
[ 'type' => 'password', 'passwordToggle' => true,
  'passwordShowIcon' => [ 'library' => 'svg', 'svg' => [ 'id' => <att>, 'url' => '<url>', 'filename' => 'eye.svg' ] ],
  'passwordHideIcon' => [ 'library' => 'svg', 'svg' => [ … ] ] ]
```
Renders `.password-input-wrapper > button.password-toggle`. `rememberme` and `html` field types take `'width' => '50'` for a half-width pair. Importing the SVG attachments from WP-CLI needs `wp --user=<admin> media import` (`03`).

**AJAX submit, for verifying a form without a browser** (verified — WCDP, 2026-10-13, Bricks 2.4.x, by request against a live reset-password form): POST to `/wp-admin/admin-ajax.php` with `action=bricks_form_submit`, `postId` (the page), `formId` (the form element's id), `nonce` (`bricksData.formNonce` from the page source), and each field as `form-field-<fieldId>`. The response is JSON; errors arrive as `success:false` with `data.message`.


## WS Form choice field — radio chip row (verified — Clemente, 2026-08-25, WS Form Pro 1.12.6; read back from a working radio field, then built against and rendered)

A choice field's rows live in `meta.data_grid_<type>`. With the single-column default the label **is** the submitted value; to separate them, add a second column and name the columns by index:

```php
$field->meta->radio_field_value = '0';            // column index that is submitted
$field->meta->radio_field_label = '1';            // column index that is shown
$field->meta->radio_style       = 'button-full';  // '' | button | button-full | circle | image | color | switch
$field->meta->data_grid_radio = [
    'rows_per_page' => 10, 'group_index' => 0, 'default' => [],
    'columns' => [ [ 'id' => 0, 'label' => 'Value' ], [ 'id' => 1, 'label' => 'Label' ] ],
    'groups'  => [ [ 'id' => 0, 'label' => 'Radios', 'page' => 0, 'disabled' => '',
                     'mask_group' => '', 'label_render' => 'on',
                     'rows' => [ [ 'id' => 1, 'data' => [ 'opt_a', 'Option A' ] ] ] ] ],
];
```

- **The column order is not fixed; the two index keys decide it.** Read them before trusting `data[0]` or `data[1]` as value or label.
- `radio_style` options come from `$checkbox_radio_style_options` in `includes/class-ws-form-config.php`. `button` / `button-full` is a native chip control: use it before hand-building chips from divs.
- To keep the choice list client-editable (an ACF options repeater, a CPT), leave the persisted grid empty and rebuild `data_grid_radio` per request in `wsf_pre_render` (the generic hook, checking the form id inside), finding the field with `wsf_field_get_objects_by_class()`. Mechanics and traps: `03`.
- Writing the field still goes through the WS Form PHP API rules in `03` (capability gate, `db_create()` defaults, `db_publish()`).

## WS Form data flow (verified — SLVPR, 2026-10-09, WS Form Pro 1.12.13; real submissions into Mailpit + the published form object)

- **Pre-select a checkbox from the URL:** field meta `default_value` (UI "Default Value", config key `default_value_checkbox`) takes variables and comma lists, e.g. `#query_var("service")`. Matches on the value column. No custom JS.
- **Referrer into a hidden field:** `default_value = '#tracking_referrer'` stays **literal** unless the form toggle `tracking_referrer = 'on'` (the client JS skips a tracking id whose toggle is off; `03` → "WS Form tracking meta is written whenever the form toggle is on"). With it on, the field gets `document.referrer`, and the submission also stores `wsf_referrer`.
- **Recipient from an ACF options page:** `#option_get("options_<group>_<field>")`. ACF stores an options-page group sub-field as `options_<group>_<field>`. Resolved server-side in actions only, so it's not in the page source.
- **Labels, not slugs, in the email:** `#email_submission` prints the value column. For a choice field whose values must stay slugs, set `<type>_field_parse_variable` to the label column index. For one that doesn't need slugs, make value = label.
- **Hidden-type fields are left out of `#email_submission`:** append them to `action_email_message_text_editor` / `_html_editor` with `#field(<id>)`.
- **Help between label and field:** form meta `help_position_form = 'top'` (values `top` | `bottom`).
- **Widths:** mobile-first, `breakpoint_size_25` is the base and `_75` applies from 768px, which matches Bricks' 767 boundary.
- **Default actions** on a new form: Save Submission, Show Message, Send Email. For a redirect, replace Show Message with `{ id: 'redirect', events: ['submit'], meta: { action_redirect_type: 'url', action_redirect_url: '/path/' } }`. The URL type survives an export to another environment; the page type stores an ID.

## Nav menu and logo (verified — pkjsupport, 2026-10-04, Bricks 2.4.2)

Sibling builder-saved readback on Bricks 2.3.8, keys re-checked against the 2.4.2 control definitions, rendered and function-tested. (A no-change builder open-and-save was also recorded; it doesn't re-post the tree — see "Verifying a CLI-written tree".)

```php
// nav-menu element
'menu' => '<menu term_id as string>', 'mobileMenu' => 'never', 'submenuStatic' => 'true',   // static = in-flow accordion (panel nav)
'menuIcon' => <icon shape below>,   // dropdown toggle; Bricks renders a <button aria-expanded> per parent item
'_attributes' => [ [ 'id' => 'a1', 'name' => 'aria-label', 'value' => 'Main navigation' ] ],   // lands on the inner <nav>, not the outer div
// nav-menu class (element-level controls on a global class emit as `.class .bricks-nav-menu …`)
'menuGap', 'menuMargin' (spacing → `> li`), 'menuAlignment' => 'column', 'menuTypography' (+ ':hover'),
'menuIconMargin', 'subMenuBackgroundList' (color), 'subMenuBorder' (flat _border shape), 'subMenuPadding', 'subMenuTypography' (+ ':hover')

// logo element: alt = logoText, else the site name. Default loading is eager.
'logo' => [ 'id', 'filename', 'size', 'full', 'url' ], 'logoText' => 'Brand name',
// logo class: 'logoWidth' => 'calc(…)'   (number control → `.class .bricks-site-logo { width }`)
```

⚠️ Bricks ships `li { margin-left: 30px }` and `.sub-menu { line-height: 60px }` on the nav-menu, and `menuGap` replaces neither. Set `menuMargin` left 0 and an explicit `line-height` in `subMenuTypography` (`03`). `_alignSelf` (align-items type) places a child in a flex-column block.

**Mega menu on the native `nav-menu`** (builder-verified — MMHN, 2026-10-02, Bricks 2.4.2; CLI-written, survived a builder save of both the header and the panel template). Keeps the primary nav on a WP menu, no `nav-nested` restructure:

```php
// Panel: a bricks_template with _bricks_template_type = 'section' (tree in _bricks_page_content_2).
// Attach it to a WP menu ITEM (nav_menu_item post meta, string):
update_post_meta( $menu_item_id, '_bricks_mega_menu_template_id', (string) $template_id );
// nav-menu element:
'menu' => '<menu term_id as string>', 'megaMenu' => true,
'megaMenuSelector' => '#brx-header',   // panel takes this node's width + left position
'megaMenuToggleOn' => 'both',          // 'click' | 'hover' | 'both' (unset = hover)
```

Renders `li.brx-has-megamenu[data-toggle][data-mega-menu] > .brx-megamenu`; the caret is a real `<button aria-expanded>` and Escape closes. Any host element with mega enabled renders the item's template, so the mobile menu can share it (Slide Menu below).

**Query loop inside a Nav (Nestable) dropdown** (verified — SLVPR, 2026-10-08, Bricks 2.4.2; rendered valid, builder round-trip identical). Menu children are text-links, which can't carry `hasLoop`, so loop a `block` tagged `li`. `Element_Container` wraps any direct child of `brx-nav-nested-items` / `brx-dropdown-content` in `<li class="menu-item">` unless its HTML already starts with `<li` (`includes/elements/container.php`; mega-menu dropdowns are never wrapped), so no double wrap:
```php
[ 'name' => 'block', 'parent' => '<dropdown content ul>', 'settings' => [ 'tag' => 'li', 'hasLoop' => true,
  'query' => [ 'objectType' => 'post', 'post_type' => [ 'service' ], 'orderby' => [ 'menu_order' ], 'order' => [ 'ASC' ], 'posts_per_page' => -1 ] ],
  'children' => [ '<text-link>' ] ]
```
The `<li>` carries your class, not `menu-item`; style it by your class. Inside a nested ACF repeater loop, `{post_url}` still resolves to the parent post, so `'link' => [ 'type' => 'external', 'url' => '{post_url}#{acf_<repeater>_<subfield>}' ]` builds per-row anchor links.

## BricksExtras Slide Menu (verified — MMHN, 2026-10-02, BE 1.7.4 `x-slide-menu.php` controls + builder save)

Opt-in: `update_option( 'bricksextras_slide_menu', '1' )`.

```php
[ 'name' => 'xslidemenu', 'settings' => [
    'menuSource' => 'dropdown', 'menu' => '<menu term_id as string>',
    'megaMenu'   => true,                         // renders the menu item's mega template (nav-menu block above)
    'subMenuAriaLabel' => 'Show sub menu',   // from plugin source, not yet seen in a builder save
    'icon' => [ 'library' => 'custom_<setId>', 'svg' => [ 'id' => <attachment>, 'icon_id' => '<icon row id>', 'url' => '<url>' ] ],   // dropdown toggle; Icon settings shape
] ],
// Element-level style keys, on the slide menu's global class: 'menuTypography', 'menuPadding', 'subMenuTypography'
```

With `megaMenu` on, the item renders its template inside `.brxe-xslidemenu_mega-menu.sub-menu`, toggled by `button.x-slide-menu_dropdown-icon` inside the item's `<a>`, and that item's WP child items are dropped. Inside an offcanvas panel that is a flex row, set the panel's inner wrapper to `nowrap`, or the opened panel wraps the menu into an off-screen second column.

## BricksExtras Pro OffCanvas + Burger Trigger (verified — Highland, 2026-07-02, BE 1.6.9; BE 1.7.4 changes below)

```php
'name' => 'xoffcanvasnestable', // one nestable child block = panel content
'settings' => [
  'direction'            => 'x-offcanvas_right',      // x-offcanvas_{left|right|top|bottom}
  'offcanvas_width'      => ['top'=>'400','right'=>'400','bottom'=>'400','left'=>'400'],
  'aria_label'           => 'Mobile menu',            // default "Offcanvas"; role default dialog
  'auto_aria_control'    => 'true',                   // writes aria-controls onto triggers
  'sync_burger_triggers' => 'true',                   // burger inside the panel = close button
  'clickTrigger'         => '.brxe-xburgertrigger',   // selector; matches ALL burgers (open + close)
  'backdrop_color'       => ['raw'=>'var(--black-trans-50)'],
  'backdrop_to_close'    => true,
  'esc_to_close'         => 'true',   // DEFAULTS OFF — set explicitly
  'trapFocus'            => 'true',   // exists (undocumented in BE docs); DEFAULTS OFF
  'preventScroll'        => 'true',   // DEFAULTS OFF; returnFocus defaults ON — leave it UNSET
  'reduce_motion'        => 'notransition', // fade | slide | notransition
],
// Burger: 'name' => 'xburgertrigger', 'settings' => [ 'aria_label' => 'Open main menu' ]
```

**BE 1.7.4 changes** (pkjsupport, 2026-10-04, Bricks 2.4.2; control definitions re-read, rendered, builder round-trip clean). These go on a global class and emit on `.class .x-offcanvas_inner`, `calc()` included:
```php
'offcanvas_width' => 'calc(…)',                 // SCALAR number control on 1.7.4 — the per-side object above is the 1.6.9 shape
'offcanvas_color' => [ 'raw' => 'var(--…)' ],   // BE ships the panel WHITE, 300px wide, 30px padding
'content_padding' => [ 'top' => …, 'right' => …, 'bottom' => …, 'left' => … ],
// burger element: 'burger_animation' => 'x-hamburger--slider' MUST be written. Its default exists only in the builder UI;
// with the key absent, the active (close) state still draws ☰.
```
`content_padding` with all four sides `'0'` emits (zero strings are kept), so it replaces a `.x .x-offcanvas_inner { padding: 0 }` override (SLVPR, 2026-10-09).
BricksExtras elements are switched on from the CLI with `update_option( 'bricksextras_<element>', '1' )` (`bricksextras_offcanvas_nestable`, `bricksextras_burger_trigger`). Confirm with `isset( \Bricks\Elements::$elements['xoffcanvasnestable'] )`.

⚠️ **The three a11y flags default OFF.** Set `esc_to_close` / `trapFocus` / `preventScroll` explicitly on every build. ⚠️ **But never write `returnFocus`** (THM, 2026-08-11, BE 1.7.1): the render tests `'enable' === $settings['returnFocus']` while the control's options are `'true'`/`'false'`, so *any* stored value, "Enable" included, renders `"returnFocus": false`. Unset is the only ON (`03`). Renders `.x-offcanvas_backdrop` + `.x-offcanvas_inner` (role=dialog, `inert` when closed); config lands in `data-x-offcanvas` JSON — verify via curl. BE base CSS gives the inner 300px width + 30px padding; zero it on your own class. Burger renders a real `<button>` with aria wired at runtime by JS (curl won't show it).

## BricksExtras Before/After Image (verified — Highland, 2026-07-11, BE 1.6.9)

```php
'name' => 'xbeforeafterimage',
'settings' => [ 'maybeLabels' => true ],  // 'start' => 50, 'direction' => horizontal|vertical — defaults fine
// EXACTLY two children, each a `block` with the hidden BE class; each holds one `image`:
// block:  '_hidden' => ['_cssClasses' => 'x-before-after-image_block']
// image:  'image' => ['useDynamicData' => '{acf_before_image}', 'size' => 'medium'],
//         'caption' => 'none', '_hidden' => ['_cssClasses' => 'x-before-after-image_image']
```

- **Child order is semantic:** child 1 = *before* (absolutely positioned, clip-path from left), child 2 = *after* (static, defines flow height). BE CSS keys off `:nth-of-type()`.
- Works inside a query loop with dynamic images — verified over 8 iterations.
- Labels ship unpositioned; their controls are element-level BE CSS → the CLI-regen gap (`03`). Bridge on your own global class.
- **Height chain for an aspect-pinned wrapper:** `.wrapper .brxe-xbeforeafterimage, .wrapper .x-before-after_container, .wrapper .x-before-after-image_block { height:100% }` + `img { width/height:100%; object-fit:cover }`.
- Front-end JS bails inside the builder iframe — **blank in canvas is expected**.

## BricksExtras Pro Slider Gallery (verified — Highland, 2026-07-03, BE 1.6.9)

Child of a `galleryMode` Pro Slider; renders the `ul.splide__list` itself (BE's "place outside the Pro Slider" doc text is a copy-paste error — it goes INSIDE).

```php
'name' => 'xproslidergallery',
'settings' => [
  'items' => [ 'images' => [ ['id'=>73,'full'=>'<full-url>','url'=>'<sized-url>'] ], 'size' => 'medium' ],
  'objectFit'       => 'cover',
  'lazyLoadSupport' => 'none',      // none | splide (default) | bricks
  'maybeSRCSET'     => 'enable',    // disable (default) | enable
],
```

⚠️ **Above the fold, `lazyLoadSupport` must be `'none'`** — the `splide` default ships a placeholder data-URI `src` and makes the LCP element a 0×0 SVG. And `maybeSRCSET` defaults to *disabled*, so without it you ship the full-size original. On the parent `xproslider`: `rewind => true` is REQUIRED for fade+autoplay to cycle back, and `arrows` is a **string** `'true'`/`'false'` while `pagination` is an `isset()` checkbox — `true` or omit, never `false` (see the ProSlider table above).

## Bricks native Breadcrumbs (verified — Clemente, 2026-08-07, Bricks 2.3.12; read from `includes/elements/breadcrumbs.php`, rendered; controls re-read on 2.4.4)

The install had no saved example, so this is control-definition plus render, not a builder readback.

```php
[ 'name' => 'breadcrumbs', 'settings' => [
    'homeLabel'         => 'Home',
    'singularStructure' => [                       // repeater: one row per post type
        [ 'id'                   => 'brs001',
          'postType'             => [ 'my_cpt' ],  // ARRAY, matched with in_array()
          'showPostTypeArchive'  => true,
          'postTypeArchiveLabel' => 'Archive label' ],   // empty = the post type's own label; dynamic data resolves
    ],
    // top level, optional: separatorType 'text' | 'icon' | 'none', separatorText, separatorIcon, homeURL, homeIcon
] ]
// row-level, optional: hideCurrentPost, showParentPosts, showTaxonomy + taxonomy (slug; first assigned term), showParentTerms
```

- **Accessibility, no schema.** Renders `nav[aria-label="Breadcrumb"]`, `<a class="item">` crumbs, `<span class="separator" aria-hidden="true">`, and `<span class="item" aria-current="page">` on the last one. There is no `BreadcrumbList`, microdata or JSON-LD anywhere in the element, so it pairs with an SEO plugin's breadcrumb schema with nothing to de-duplicate (unlike BricksExtras below).
- Markup is **flat** (links and separator spans), not `<ol>` / `<li>`; style it as inline items, not a list.
- `showPostTypeArchive` links through `get_post_type_archive_link()`, so the CPT needs `has_archive`.

## BricksExtras Breadcrumbs (verified — WCDP, 2026-09-12, BE 1.7.1 source `x-breadcrumbs.php` + builder save)

⚠️ BE elements render nothing until switched on in BricksExtras → Elements (`03`). Confirm `isset( \Bricks\Elements::$elements['xbreadcrumbs'] )` before writing the tree.

```php
[ 'name' => 'xbreadcrumbs', 'settings' => [
    'ariaLabel'       => 'Breadcrumb',
    'maybeSchema'     => 'disable',   // DEFAULTS ON — emits BreadcrumbList microdata
    'maybeCPTarchive' => 'enable',    // DEFAULTS OFF — adds the CPT archive crumb
    'separator'       => '›',
] ]
```

- Every `maybe*` control is a select with **`'enable'` / `'disable'` strings**, not booleans.
- `maybeSchema` defaults ON and duplicates a plugin- or PHP-owned BreadcrumbList JSON-LD — disable it wherever schema lives in code. The current crumb keeps a stray `itemprop="name"` span even with schema off (no `itemscope`, so inert).
- `separator` emits `#brxe-<id> ol { --x-breadcrumb-separator: "›" }` — element-level CSS, so it needs the CSS regen.
- Renders `nav.brxe-xbreadcrumbs[aria-label] > ol.x-breadcrumbs_list > li.x-breadcrumbs_list-item`, `aria-current="page"` on the last `li`. Style through a global class on the root: `.my-crumbs a`, `.my-crumbs [aria-current="page"]`, `li:not(:first-child)::before` for the separator, `--x-breadcrumbs-gap` for spacing.

## BricksExtras Media Player — `crossorigin` (verified — THT, 2026-08-31; re-read THT, 2026-10-05, BE 1.7.1 `components/traits/media-player-trait.php` ~L1845)

```php
$el['settings']['crossorigin'] = 'null';   // the STRING 'null', not a real null: suppresses the attribute
```
Unset defaults to `'anonymous'` (`isset( $settings['crossorigin'] ) ? … : 'anonymous'`), which makes the media request CORS-controlled. A source on another origin that sends no `Access-Control-Allow-Origin` then never plays: endless spinner, no console error, no failed request. Set `'null'`, or add CORS headers on the media host (required anyway if WebVTT tracks are ever added). Safe for same-origin playback too (`03`).

## Theme Style keys — root font-size and default heading tag (verified — WCDP, 2026-08-11)

`01`'s Theme Style requirements live in `bricks_theme_styles`, not `bricks_global_settings`, under keys that don't match the UI labels. There is no `defaultHeadingTag` setting under any name (`03`).

```php
$ts = get_option( 'bricks_theme_styles', [] );
$ts[ $k ]['settings']['typography']['typographyHtml'] = 'var(--root-font-size)';   // "HTML: font-size"
$ts[ $k ]['settings']['heading']['tag']               = 'h2';                      // unset = h3
update_option( 'bricks_theme_styles', $ts );
```

The control definitions are authoritative for both the group key and the control key: `includes/theme-styles/controls/typography.php` and `includes/theme-styles/controls/element-heading.php` each `return [ 'name' => …, 'controls' => … ]`. The heading element reads `$this->theme_styles['tag'] ?? 'h3'`, so an unset tag is h3, not h2. `htmlFontSize` in `includes/i18n.php` belongs to the Style Manager and is a red herring.

**Container width** goes through the **container group**, not `general → containerMaxWidth`, which reaches root containers only (`03`; pkjsupport, 2026-10-04, Bricks 2.4.2):
```php
$ts[ $k ]['settings']['container']['width'] = 'var(--content-width)';   // targets .brxe-container
```
**Font fallback stack:** `typographyBody` / `typographyHeadings` (and any `_typography`) take `'fallback' => 'system-ui, sans-serif'` next to `'font-family' => 'custom_font_<id>'` (`03`).

## Bricks Style Manager — Color Manager and Variable Manager rows (verified — pkjsupport, 2026-10-04, Bricks 2.4.2)

Builder-saved readback. The token home on `stack: bricks-native` (`stacks/`), and the shape for any CLI token write.

```php
// bricks_color_palette: [ { id, name, colors[] } ]   — one palette, written whole (03: the Default palette trap)
[ 'id' => 'abcdef', 'raw' => 'var(--color-bg)', 'light' => 'var(--slate-810)' ]
// raw = the variable name (no `name` key on a color row); light = the value, passed through verbatim.
// Never write legacy hex / rgb keys: they override light. No extra shade rows, empty utilityClasses = no shades, no utility classes.

// bricks_global_variables: variable row
[ 'id' => '…', 'name' => 'space-m', 'value' => 'clamp(…)', 'category' => '<category id>' ]   // name has no leading --
// bricks_global_variables_categories: category row
[ 'id' => '…', 'name' => 'Spacing' ]
```

A two-tier palette works: purpose tokens in the Color Manager (they feed the color picker) pointing at raw values in a Variable Manager category. A `--name` must not exist in both managers. After a CLI write, refresh the CSS in two requests (`03`: "Bricks never rebuilds `style-manager.min.css`").

## Bricks custom fonts — `bricks_font_faces` meta shape (verified — Highland, 2026-06-13)

Each custom font is a **`bricks_fonts`** post (plural post type); faces live in post meta `bricks_font_faces`, keyed by weight. Normal weights use an INTEGER key; **italics use a STRING key `"<weight>italic"`**:

```php
get_post_meta( $font_id, 'bricks_font_faces', true ) === [
  500         => [ 0 => [ 'woff2' => 14 ] ],   // normal weight  → upright file
  '500italic' => [ 0 => [ 'woff2' => 16 ] ],   // italic → separate italic file
];
```

A single **variable** woff2 can back multiple discrete weight faces, but any weight you don't declare falls back to the nearest declared one — declare every weight the brand uses. Italics need a genuinely separate italic-axis file. Unlike `_bricks_page_*_2`, this key is **not** write-gated: a plain `update_post_meta` sticks.

## Schemas not yet captured

- `_border` image/gradient backgrounds (`_background` beyond a flat color).
- `_transform` / `_transform:hover` — not found in any builder-saved class or tree on the fleet as of 2026-09. A hover lift currently lives in `_cssCustom`.
- `_boxShadow` from a **builder save**. The shape in Typed visual settings is emitter-read only (Clemente, 2026-08-03), matching the nearby builder-saved `subMenuBoxShadow = { values: { offsetX, offsetY, blur }, color: { raw } }`. `_boxShadow:hover` is untested.

An incomplete library is expected. When you need one, discover it via the golden rule and append it here for the harvest.

---

## CSS handoff

All section CSS belongs in the core functionality plugin or the child theme `style.css`, per the styling-layers order in `01` — not left as per-page Bricks custom CSS. Bricks inline CSS is not cached, not minified, and duplicated across every page that uses it. The handoff happens at pre-launch as a separate sweep, not during the build.

The sweep is implemented as `bricks-css-sweep.md` at the repo root: a per-page operation run at the Staging → Live boundary, once the page is visually locked and client-approved. It extracts page- and element-level custom CSS into the core plugin, then empties the Bricks fields. Do not run it during active development.
