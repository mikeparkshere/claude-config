# Animation Toolkit — hardened

> Lightweight, dependency-free scroll-reveal framework for the MPD stack (Bricks + ACSS + child theme). Chosen over Bricks' and Advanced Themer's built-in animation systems deliberately: ~8 KB, no library, and it gives the same polish without the weight.
>
> **This is the hardened build.** The 2026-06-28 review listed four fixes needed before site-wide use; they were never folded back into the file, so every project that copied it forward inherited the unhardened version. They are applied here. Copy from this folder, not from an older project.

---

## Files

| File | Role | Ship it? |
|---|---|---|
| `animations.css` | Gated hidden states, revealed states, stagger, modifiers, reduced-motion | ✅ |
| `animations.js` | IntersectionObserver engine, DOM re-scan, `window.mpdAnim.refresh()` | ✅ |

`accessibility.js` from older copies of this framework is **not** part of it and is not included here. It patches Bricks' *native* offcanvas (`brx-open`), submenu icon SVGs and a duplicated `aria-current`, against one project's BEM classes. On a build using BricksExtras' offcanvas — which wires its own ARIA — every selector in it is dead. If a project needs those fixes, merge them into that project's own `a11y.js`.

---

## API

**Reveal** (on the element): `anim-fade-up` · `anim-fade-in` · `anim-fade-down` · `anim-slide-left` · `anim-slide-right` · `anim-scale-in` · `anim-scale-up` · `anim-blur-in`

**Stagger** (on the parent; direct children with reveal classes fire in sequence; the 13th on arrive with the 12th): `anim-stagger` (80 ms) · `anim-stagger-tight` (50 ms) · `anim-stagger-wide` (120 ms)

**Modifiers:** `anim-fast` (.3s) · `anim-slow` (.8s) · `anim-delay-1`…`-5` (100–500 ms) · `anim-ease-smooth` · `anim-ease-spring` · `anim-ease-bounce`

**Body config:** `data-anim-threshold` (default `0.1`, **`0` is honoured**) · `data-anim-margin` (default `-40px`) · `data-anim-once` (`false` to re-trigger) · `data-anim-observe-dom` (`false` to disable the AJAX re-scan)

**Tokens** — retune motion from `:root` in ACSS Global CSS (the token home, `01`) rather than editing rules. The file's own defaults are zero-specificity, so the override wins wherever it loads:

```css
:root {
  --anim-duration: .6s;
  --anim-delay: 0ms;
  --anim-easing: cubic-bezier(.25,.46,.45,.94);
  --anim-travel: 28px;      /* fade-up / fade-down */
  --anim-travel-x: 40px;    /* slide-left / slide-right */
  --anim-stagger-step: 80ms;
}
```

---

## What was hardened, and why each one matters

**1. Fail-safe gate — the one that could hide a live site.** The base state is `opacity: 0`. Unhardened, that applied unconditionally, so if JS failed, was deferred badly, or was stripped by an optimiser, the content was **invisible to users and crawlers, permanently**. Every hidden rule is now scoped under `html.js-anim`, set by an inline `<head>` script before first paint. No JS → no class → nothing hidden.

**2. AJAX re-scan.** Elements were observed once at `DOMContentLoaded`. Anything injected afterwards — query-loop pagination, filters, load-more — was never observed and stayed at `opacity: 0` for good. Now re-scans on a debounced `MutationObserver` with a cheap early-out, plus `window.mpdAnim.refresh()` for DOM swaps that don't mutate detectably. **Check this on any site with a paginated archive.**

**3. `data-anim-threshold="0"` now works.** It was parsed as `parseFloat(x) || default`, and `0` is falsy — so it silently became `0.1`. That's precisely the value the tall-wrapper fix needs (an element taller than ~10× the viewport can never cross a 0.1 threshold and so never reveals), which meant the documented workaround could not be expressed through the documented config.

**4. Stagger children are no longer double-observed.** They were registered with the element observer *and* handled by the stagger observer, so a child entering the viewport before its container revealed itself and broke the sequence.

**5. `will-change` released on reveal.** It was permanent on every reveal element; `.anim-visible { will-change: auto }` drops the compositor hint once the element has arrived.

**6. Tokenised, and `!important` removed.** Modifiers set tokens instead of fighting the base rule, so all six `!important` declarations are gone. The delay modifiers use the doubled-class trick (`.anim-delay-1.anim-delay-1`, `(0,2,0)`) so an explicit delay still beats a stagger container's computed one — same outcome, without poisoning the property for later overrides. Stagger collapsed from 36 near-identical rules to 15 by putting the step in a token the container sets.

**7. Injected stagger children reveal (2026-10-09).** Item 2 was incomplete. The re-scan skipped an already-observed stagger parent and also skipped every element inside a stagger parent, so cards that pagination or a filter added to a grid that had already revealed were watched by neither observer and stayed at `opacity: 0`. `03` had recorded this since AHML (2026-04-30), but it was never folded in here. The engine now remembers which stagger parents have fired and reveals new children on the next scan; the `nth-child` delays still stagger them.

**8. The gate has a fallback (2026-10-09).** The gate only failed open when *no* JavaScript ran. When the inline gate ran but `animations.js` never arrived (a 404, a blocker, an optimiser's **Delay JavaScript**, which holds scripts until the visitor interacts, and crawlers never interact), everything below the fold stayed hidden. The gate now removes `js-anim` after 3 seconds unless the engine has arrived. The engine sets `window.mpdAnim` the moment it is evaluated, so a slow page keeps its animations, and it stands down if the fallback already fired.

**9. End states are `none` (2026-10-09).** Revealed elements ended at `translateY(0)`, `scale(1)` and `blur(0)`. Those look the same as no transform, but each still makes the element a stacking context and the containing block for absolutely and fixed-positioned descendants. That clips a stretched clickable-parent link to the animated wrapper and traps any popover inside. They now end at `transform: none` / `filter: none`.

**10. Token defaults yield to the project (2026-10-09).** The defaults sat on `:root`, and the file is enqueued after ACSS's inline Global CSS. So a project's `--anim-*` override in Global CSS, the one token home (`01`), lost on source order at equal specificity, silently. The defaults are now declared on `:where(:root)`, specificity 0.

**11. Keyboard focus reveals what it lands on (2026-10-24).** The observers only fire on scroll, so Tab could reach a link inside a reveal still hidden below the fold: a scripted Tab pass on a homepage found 11 focus stops at `opacity: 0` (card links, slider arrows, a CTA button). A delegated `focusin` listener now reveals the focused element's reveal, and its whole stagger group, at once (transition off for one frame). Same pass after: none.

**12. Staggers past twelve children (2026-10-24).** Delays were defined for `:nth-child(1)` to `(12)` only, so a longer list's 13th item on kept `0ms` and arrived first. One `:nth-child(n+13)` rule brings the tail in with the 12th.

Fixes 7–10 were tested on a Local harness against the previous file as a control, with a stub IntersectionObserver (an automation tab in a hidden window never gets IO callbacks; `03`).

---

## Integration

**Home: the child theme.** Presentation lives there per stack convention — not the core plugin, not WPCodeBox.

**The builder guard is two-tier, and the tiers differ on purpose:**

```php
add_action( 'wp_enqueue_scripts', function() {
    $dir = get_stylesheet_directory();
    $uri = get_stylesheet_directory_uri();

    // General child-theme CSS: skip only the builder PANEL. Brand tokens and
    // signature devices need to render in the canvas so the build looks like
    // the site.
    if ( ! bricks_is_builder_main() ) {
        wp_enqueue_style( 'bricks-child', get_stylesheet_uri(), [ 'bricks-frontend' ], filemtime( $dir . '/style.css' ) );
    }

    // Animation layer: skip EVERY builder context. The hidden state is
    // opacity: 0, which blanks the canvas and makes the page uneditable.
    if ( ! bricks_is_builder_main() && ! bricks_is_builder() && ! isset( $_GET['bricks'] ) ) {
        wp_enqueue_style(  '<prefix>-animations', $uri . '/css/animations.css', [ 'bricks-frontend' ], filemtime( $dir . '/css/animations.css' ) );
        wp_enqueue_script( '<prefix>-animations', $uri . '/js/animations.js', [], filemtime( $dir . '/js/animations.js' ), true );
    }
} );

// The gate. Inline and in <head> — animations.js loads in the footer and would
// arrive after first paint, producing exactly the flash the gate prevents.
// The timer lifts the gate if the engine hasn't arrived in 3s (hardening item 8).
add_action( 'wp_head', function () {
    if ( bricks_is_builder_main() || bricks_is_builder() || isset( $_GET['bricks'] ) ) {
        return;
    }
    echo "<script>(function(d){d.classList.add('js-anim');setTimeout(function(){if(!window.mpdAnim){d.classList.remove('js-anim');}},3000);})(document.documentElement);</script>\n";
}, 1 );
```

⚠️ **Do not collapse the two guards.** `03` → *"Frontend Toolkit must skip the builder iframe"* is about the animation layer specifically. Tightening the general child-theme enqueue to `bricks_is_builder()` instead stops the brand tokens loading in the canvas.

**Register the vocabulary as name-only Bricks global classes** (21 of them) so they autocomplete for whoever builds pages. `settings` must be `array()` — a `stdClass` there crashes Bricks site-wide and recovery needs direct MySQL (`02`).

---

## Usage — restraint is the brand

Site-wide does **not** mean motion on everything. Subtle and consistent reads expensive; over-animation reads cheap.

| Context | Use | Notes |
|---|---|---|
| Section intros / headers | `anim-fade-up` | The workhorse — **one reveal per section** |
| Card grids | `anim-stagger` on the grid + `anim-fade-up` on cards | The premium move, **below the fold only**. Measure first (see below) |
| Feature images | `anim-scale-in`, or `anim-blur-in` sparingly | Blur-in reads expensive; use rarely |
| Default easing | `anim-ease-smooth` | Elegant expo-out |

- **Avoid `anim-ease-bounce` / `anim-ease-spring`** on premium brands — playful, reads cheap.
- Keep the default travel; don't increase it.
- **Never** on: header, nav, sticky elements, footer utility rows, form fields, or anything above the fold. Reveal-on-scroll is a below-the-fold technique and animating the LCP element delays it.
- **Measure the fold before picking reveal targets.** The fold belongs to the rendered page at a given viewport, not to tree position. The IntersectionObserver fires at load for anything already on screen, so an above-fold reveal animates the moment the page opens. On a short, content-light site the header, hero and first card row can all fit in the first screen, and there a staggered card grid delays the LCP and reads cheap, not considered. Classify each section against `innerHeight` at the target viewport before writing any classes (Clemente, 2026-08-23; `03`, the Motion fold-measurement entry).
- Don't cascade text line-by-line.

**Roll out template-by-template**, not all at once, so a vocabulary mistake surfaces on one page rather than across the site.

---

## Stack interactions

- **Remove-Unused-CSS (Perfmatters and friends).** The `.anim-*` rules are applied by JS, so RUCSS treats them as unused and strips them — leaving every animated element permanently hidden. **Exclude `animations.css`.** Put it on the go-live checklist the moment RUCSS is switched on.
- **Delay JavaScript (Perfmatters and friends).** Delaying `animations.js` until interaction hides everything below the fold for 3 seconds on every visit, until the fallback lifts the gate, and it never animates. **Exclude `animations.js`.** Same checklist line as RUCSS.
- ⛔ **…and exclude the inline gate too, or the site goes blank (found 2026-10-14, JBM).** Perfmatters **"Delay ALL"** delays *inline* scripts as well, so "leave the inline gate alone" is not enough. With `animations.js` excluded but the gate delayed: the engine runs at load, sees no `js-anim`, and **stands down for good** (it assumes the fallback fired); on first interaction the delayed gate adds `js-anim` and hides every `.anim-*` element, with no engine to reveal it and no fallback, because `window.mpdAnim` exists. Content vanishes on first scroll. **Add `js-anim` to the delay-JS exclusions** (keyword exclusions match inline script content) alongside `animations`. Test any deploy *with an interaction* (scroll or mouse move), not on page load alone: the failure doesn't appear until then.
- **Own transitions.** The hidden rule sets `transition-property: opacity, transform, filter` at `(0,2,1)`, which replaces any transition the element already has: a card's `border-color` hover goes instant for good. Put the reveal on an inner wrapper, or on the card's parent with `anim-stagger`, rather than on an element that has its own transition. A stagger still works through an inner reveal wrapper, because `--anim-delay` is a custom property and inherits. If the outer element is a stretched-link positioning context, the revealed state releases its transform and `will-change`, so the link's `::after` resolves to the outer element once the reveal completes (SLVPR, 2026-10-25).
- **Reduced motion** — handled in both CSS and JS; motion-sensitive users get instant, static content. Aligns with a WCAG 2.1 AA target.
- **CWV** — negligible, and off the LCP path provided nothing above the fold is animated.
- **Tall wrappers** — an element taller than ~10× the viewport can never cross the default 0.1 threshold. Animate the small pieces, not the container that grows with content. `data-anim-threshold="0"` is the escape hatch and now actually works.

---

*Hardened 2026-08-11 on the WCDP build, from the 2026-06-28 review of the WPCodeBox-migrated original. Verified against Bricks 2.3.10 / ACSS 3.3.6 / WordPress 7.0. Items 7–9 added 2026-10-09 on SLVPR (Bricks 2.4.2).*
