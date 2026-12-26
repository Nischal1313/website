# Plan: Minimal single-screen redesign of nischal1313 website (hrust.pl-inspired)

## Problem
The site (`/home/n/website`, plain static `index.html` + `style.css`, no build step) is long: fixed nav, hero, about+photo, skills (2 boxes), 10 project cards, contact with CV download links. The user wants:
- Minimal / near-zero scroll, light hrust.pl-style design.
- Projects revealed by hovering the **right half** of the page; once revealed, a **`hide`** button appears that collapses projects back to the minimal text + photo view.
- CV fully removed.
- Bottom of the page: `Bachelors, Metropolia UAS 2027` and email.
- Line of work: `R&D — embedded systems & IoT`.

## Confirmed decisions (from user)
| Topic | Decision |
|---|---|
| Hover side | Right half reveals projects; text + photo live on the left half |
| After `hide` | Projects close; hovering the right half again re-opens them, but only **after the mouse has left the right half once** (prevents instant re-open under the cursor) |
| Mobile | **Not supported / not required.** Target laptop & desktop only. Do not build a mobile variant (a basic sane fallback is fine but not required) |
| Theme | Light, hrust-style: white/off-white bg, near-black ink, grey muted text, one clean sans font, thin 1px dividers, no red accents |
| CV | Remove all CV links **and** delete `pdfs/cv[eng].pdf`, `pdfs/cv[fin].pdf`, the `pdfs/` dir, and untracked `nischal-gautam-cv.pdf` |
| Skills section | Remove; fold into a one-line mention in the intro if useful |
| R&D wording | `R&D — embedded systems & IoT` |
| Email | Keep obfuscated text: `G.Nischal[@]protonmail.com` (not a mailto link) |

## Reference: hrust.pl design traits to borrow
- Two-column grid on desktop; small body text; muted secondary lines (`text-muted` ≈ grey ~#8a8a8a).
- Large but light "display" section headings in muted grey (e.g. "Selected work").
- Work grid: 2 columns, square rounded tiles (`border-radius` ~6px), caption below with title (ink) + one-line subtitle (muted).
- Thin top border between sections, generous padding (~24px), subtle fade/slide/blur-in on load, `prefers-reduced-motion` respected.
- Footer: two small caption columns.
- No nav bar.

## Target layout (desktop, fits in 100vh, no page scroll)
```
┌──────────────────────────────┬──────────────────────────────┐
│ Nischal Gautam               │                              │
│ R&D — embedded systems & IoT │      (right half = hover     │
│                              │       zone; idle shows a     │
│ short 2–3 line intro         │       muted "Selected work"  │
│                              │       label / hint "hover")  │
│ [ photo, rounded, small ]    │                              │
│                              │                              │
├──────────────────────────────┴──────────────────────────────┤
│ Bachelors, Metropolia UAS 2027      G.Nischal[@]protonmail.com · GitHub ↗ │
└─────────────────────────────────────────────────────────────┘
```
On hover of the right half → a projects panel slides/fades in covering the right half (optionally expanding wider, e.g. to ~60–65vw), showing all projects in a compact 2-column grid, with a `hide` button in its top-right corner. Panel may scroll **internally** (`overflow-y: auto`) if projects exceed the viewport; the page itself must not scroll.

## Implementation steps

### 1. `index.html` — rewrite body structure
- Keep `<head>` but clean it: remove duplicate Google Fonts preconnects, Font Awesome (no longer needed unless an icon is kept), and unused fonts (Major Mono Display, Nova Square, Space Grotesk, Outfit). Load one font (e.g. `Inter` or `IBM Plex Sans` 400 only). Add `<meta name="description">` with the R&D line.
- Remove `<nav id="main_nav">`, hidden anchor `<a id="about|projects|contactme">` elements, skills section, and old contact block.
- New structure (suggested):
  ```html
  <main class="page" data-state="intro">
    <section class="intro">            <!-- left half -->
      <h1 class="name">Nischal Gautam</h1>
      <p class="role">R&amp;D — embedded systems &amp; IoT</p>
      <p class="bio muted">…2–3 short lines from current about text…</p>
      <img class="portrait" src="photos/snowcv.jpg" alt="Nischal Gautam">
    </section>

    <section class="work-zone" aria-label="Selected work">  <!-- right half, hover target -->
      <p class="work-hint muted">Selected work →</p>
      <div class="work-panel" id="work-panel" aria-hidden="true">
        <button type="button" class="hide-btn" aria-controls="work-panel">hide</button>
        <h2 class="display muted">Selected work</h2>
        <ul class="work-grid"> … one <li> per project … </ul>
      </div>
    </section>

    <footer class="footer">
      <span>Bachelors, Metropolia UAS 2027</span>
      <span>G.Nischal[@]protonmail.com</span>
      <a href="https://github.com/Nischal1313" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
    </footer>
  </main>
  ```
- Projects: keep **all 10** existing projects with their existing links (`target="_blank" rel="noopener noreferrer"` — add `rel` which is currently missing). Each item: title (ink) + one-line muted subtitle (shorten current descriptions to ~1 line, hrust-style). Strip the `[ongoing]` suffix into a small muted tag or keep it in the subtitle. No images exist for projects — use text tiles (no placeholder images).
- Fix existing HTML bug: stray `</i>` in the email `<li>`.
- Exact intro copy: base on existing text, e.g. "Third-year IT student at Metropolia UAS (IoT – Embedded Devices). Passionate about hardware, embedded systems and product design." Keep it short.

### 2. `style.css` — replace wholesale
- Delete old rules (dark theme, red `span` color, nav, `.digitaltools*`, `.myproject`, `.project-card`, `.contact*`, scrollbar styling, etc.). Write a fresh, small stylesheet.
- CSS variables: `--paper:#fff; --ink:#111; --muted:#8a8a8a; --line:#e6e6e6; --radius:6px; --pad:24px;`.
- `html, body { height:100%; }` and `body { overflow:hidden; }` (page doesn't scroll; desktop-only target).
- `.page`: CSS grid `grid-template-columns: 1fr 1fr; grid-template-rows: 1fr auto; height:100vh;`. Footer spans both columns with `border-top: 1px solid var(--line)`.
- `.intro`: left column, padded, flex column; portrait constrained (e.g. `max-height: 45vh; width:auto; border-radius: var(--radius); object-fit: cover;`) so everything fits without scroll at ≥ 1280×720.
- `.work-zone`: right column, `position: relative`, `border-left: 1px solid var(--line)`, cursor hint.
- `.work-panel`: `position:absolute; inset:0;` (or `position:fixed` covering right side), background `var(--paper)`, `overflow-y:auto`, padding; hidden by default via `opacity:0; visibility:hidden; transform: translateX(16px); pointer-events:none;`, transitions ~250–350ms with `cubic-bezier(0.215,0.61,0.355,1)`.
- `.page[data-state="work"] .work-panel` → visible (`opacity:1; visibility:visible; transform:none; pointer-events:auto`). Also fade `.work-hint` out.
- Optional nicety: when `data-state="work"`, dim the intro slightly (`opacity:.35`) to focus attention; when `intro`, everything normal ("hide shows the text and photo in a minimal design").
- `.work-grid`: `display:grid; grid-template-columns:1fr 1fr; gap:12px 16px;` tiles with `border:1px solid var(--line); border-radius:var(--radius); padding:12px;` hover → border to ink.
- `.hide-btn`: small, top-right of panel (`position:sticky/absolute`), styled like hrust's Menu/Close button: `border:1px solid var(--line); border-radius:6px; padding:4px 10px; background:var(--paper)`.
- Load animation: simple fade + translateY(8px) + blur(4px)→0 on `.intro`, `.work-zone`, `.footer` with staggered delays; wrap in `@media (prefers-reduced-motion: no-preference)`.
- Muted large "display" heading: `font-size: clamp(28px, 3vw, 44px); font-weight:400; color:var(--muted);`.

### 3. Small inline script (end of `<body>`, or `script.js`) — hover/hide state machine
Hover alone could be pure CSS, but the `hide` + "re-arm after leaving" rule needs JS:
```js
const page = document.querySelector('.page');
const zone = document.querySelector('.work-zone');
const panel = document.getElementById('work-panel');
const hideBtn = panel.querySelector('.hide-btn');
let armed = true;                      // may hover open?

function setState(s) {
  page.dataset.state = s;
  panel.setAttribute('aria-hidden', s !== 'work');
}
zone.addEventListener('mouseenter', () => { if (armed) setState('work'); });
zone.addEventListener('mouseleave', () => { armed = true; });
hideBtn.addEventListener('click', () => { setState('intro'); armed = false; });
document.addEventListener('keydown', e => { if (e.key === 'Escape') { setState('intro'); armed = false; } });
```
- Important: projects stay open after mouse leaves the zone (they close only via `hide`/Esc), because the user explicitly wants a `hide` button. Verify this matches intent; if the panel widens over the intro, `mouseleave` on the zone must not close it.
- Keyboard accessibility: make the zone/hint focusable (e.g. hint is a `<button class="work-hint">Selected work →</button>` that also opens the panel on click/Enter) so the panel isn't hover-only.
- Move focus to `hide` button on open via keyboard; return focus to hint on hide.

### 4. Remove CV
- `git rm pdfs/cv[eng].pdf pdfs/cv[fin].pdf` (quote paths: `git rm "pdfs/cv[eng].pdf" "pdfs/cv[fin].pdf"`).
- Delete untracked `nischal-gautam-cv.pdf` (`rm nischal-gautam-cv.pdf`).
- Ensure no remaining references: `grep -ri "cv\[\|\.pdf" index.html style.css` returns nothing.
- Photo `photos/snowcv.jpg` stays (it's the portrait, not the CV). Optionally rename to `photos/portrait.jpg` and update `src`. Optionally downscale it (currently 1.4 MB) to ~800px wide for load speed — nice-to-have, only if a tool like ImageMagick is available.

### 5. README
- Update `README.md` with one line describing the new minimal layout (optional, minimal).

## Validation (executor must do)
1. Serve locally: `python3 -m http.server 8000` in `/home/n/website`, open `http://localhost:8000`.
2. At 1280×720, 1440×900, 1920×1080: page has **no vertical scroll**; intro, photo, footer (Bachelors line + obfuscated email) all visible.
3. Hover right half → projects panel appears with all 10 projects + `hide` button. Moving mouse off the zone keeps panel open.
4. Click `hide` → back to minimal text + photo. Mouse still over right half → panel does **not** reopen; move out and back in → reopens.
5. Esc closes panel; keyboard Tab to "Selected work" + Enter opens it.
6. All project links open in new tab and are correct (same URLs as before).
7. No CV links/files remain; no console errors; no references to removed fonts/Font Awesome.
8. If a headless browser is available (e.g. `npx playwright`), take screenshots of intro and work states to confirm.

## Out of scope
- Mobile/tablet layout (user: "only laptop and pc size").
- Project images/videos (none exist); text tiles only.
- Framework/build tooling — stay plain HTML/CSS/JS.
- Committing/pushing — only if the user asks.
