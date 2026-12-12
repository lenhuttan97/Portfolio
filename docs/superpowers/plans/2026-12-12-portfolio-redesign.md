# Portfolio Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the current single-page portfolio with a taste-skill-built static page that works at every width, loads under 1.5 MB and has a working `mailto:` contact form.

**Architecture:** One static `index.html` at the repo root built from the taste-skill `starter.html`, styled and animated only by the kit copied into `assets/` (`system.css`, `system.js`, `assets/motion`, `assets/layout`, dealt moment). No page JS of our own unless a reference requires it. Old `css/`, `js/` and unused assets are deleted.

**Tech Stack:** HTML, CSS, vanilla JS; taste-skill 2.5.1 kit and scripts (Node v22.24.0, Chromium); ImageMagick (`/usr/bin/magick`) for image compression; `playwright-cli` for spot checks.

**Spec:** `docs/superpowers/specs/2026-12-12-portfolio-redesign-design.md`

`<skill>` below = `/home/tan-le/.claude/skills/design-taste-frontend`.

## Global Constraints

- Static files only, no build step; `index.html` stays at the repo root (GitHub Pages).
- Page kind `service`, page type `service`, site-kind `other`: flat grounds, photographs/screenshots, real icons, hero entrance, 1–2 dealt moments, hover layer. No particles, tilt, orbit, shader, scene or effect.
- Copy in English (`<html lang="en">`), same facts as today, typos fixed, no invented claims.
- Contact: email `tan.lenhut97@gmail.com`, area "Thủ Đức, Hồ Chí Minh"; no phone number. House rule 9 is waived for these two only, reason: "owner's own contact, spec 2026-12-12".
- Project URLs unchanged:
  - The News Pages: demo `https://the-news-6412.onrender.com`, source `https://github.com/lenhuttan97/the-news-pages`
  - UI Shop: demo `https://lenhuttan97.github.io/suntech/`, source `https://github.com/lenhuttan97/fontend-SUNTECH/tree/main/full-CSS`
  - Google News clone: demo `https://lenhuttan97.github.io/google-news/home`, source `https://github.com/lenhuttan97/google-news`
- Canonical / Open Graph base URL: `https://lenhuttan97.github.io/Portfolio/`.
- First load ≤ 1.5 MB at 1440; no request to `smtpjs.com`; no `SecureToken` in the tree.
- `.taste-skill/` and `shots/` are never committed.
- Work on `main`. No commit unless Q asks; each "Commit" step below runs only on Q's go.

## Review Focus

- Visitor with no mail app: the `mailto:` submit opens nothing → the email address must stay visible as text and as a link next to the form (Task 5, check by `find "tan.lenhut97@gmail.com"`).
- Vietnamese diacritics in the name "Lê Nhựt Tân" and "Thủ Đức" with the dealt font → glyphs must render, no fallback boxes (Task 5, shoot and read the hero and contact at 1440 and 390).
- Form with a message containing `&`, `?`, line breaks → the `mailto:` body must carry them intact (Task 6, submit with `a & b?\nline 2` and read the opened URL).
- 320px phone → no sideways scroll, every tap target 44px (covered by `gate.mjs` at 320, Task 6).
- Render.com demo cold start / dead link → links still open in a new tab and nothing on the page depends on them loading (Task 6, `consistency.mjs` [links]; a dead external URL is reported to Q, not removed).

---

### Task 1: Repo prep, kit copy, gate armed

**Files:**
- Create: `.gitignore`
- Untrack: `.DS_Store`, `assets/.DS_Store`
- Create (copy): `assets/system.css`, `assets/system.js`, `assets/starter.html`, `assets/{backgrounds,components,diagrams,effects,icons,layout,moments,motion,objects,photos,scenes,ui}/` from `<skill>/assets`
- Create: `.taste-skill/` (by the gate)

**Interfaces:**
- Produces: kit at `assets/…` as `starter.html` references it; gate armed with kind `service`, category `"full-stack web development"`, primary `"Send a message"`.

- [ ] **Step 1:** Check no name clash: `ls <skill>/assets` vs `ls assets` → existing `assets/icon/` (singular), `av.png`, `br1.jpg`, `project1-3.png`, `particles.json` do not collide with kit names. Expected: no shared name.
- [ ] **Step 2:** `.gitignore` with exactly: `.DS_Store`, `.taste-skill/`, `shots/`, `.playwright-cli/`.
- [ ] **Step 3:** `git rm --cached .DS_Store assets/.DS_Store`.
- [ ] **Step 4:** `cp -rn <skill>/assets/. assets/` (`-n`: never overwrite an existing file).
- [ ] **Step 5:** Arm the gate: `node <skill>/scripts/gate.mjs --start index.html --kind service --category "full-stack web development" --primary "Send a message"`.
- [ ] **Step 6: Verify:** `git ls-files | grep -c DS_Store` → `0`; `test -f assets/system.css && test -f assets/starter.html` → exit 0; `ls .taste-skill` lists the gate's build file.
- [ ] **Step 7: Commit (only on Q's go):** `git add .gitignore` (the `.DS_Store` removals are already staged); `chore: ignore build artefacts and add taste-skill kit` — kit files added by path after Task 7's prune, not here.

### Task 2: Compressed images

**Files:**
- Create: `assets/img/portrait.webp` (from `assets/av.png`, 649x696), `assets/img/news-pages.webp` (`project3.png`), `assets/img/ui-shop.webp` (`project2.png`), `assets/img/google-news.webp` (`project1.png`), each at 1600w and 800w (`-1600.webp`, `-800.webp`); `favicon.png` 64x64 from the portrait crop.
- Delete: `assets/av.png`, `assets/project1.png`, `assets/project2.png`, `assets/project3.png`.

**Interfaces:**
- Produces: the paths above with their pixel sizes (`magick identify`) for `width`/`height` attributes in Task 5.

- [ ] **Step 1:** `magick <src> -resize <W>x -strip -quality 80 <dst>.webp` for each size; portrait at 640w and 320w (source is only 649 wide, never upscale).
- [ ] **Step 2: Verify:** `du -k assets/img/*` → every screenshot 1600w ≤ 250 KB, portrait ≤ 150 KB; `magick identify assets/img/*` prints the sizes; no file is wider than its source.
- [ ] **Step 3:** Delete the four source PNGs.

### Task 3: Copy written and linted

**Files:**
- Create: `.taste-skill/copy.md` (fact sheet, voice card, every visible string of the page).

**Interfaces:**
- Consumes: spec "Content" section (facts only).
- Produces: final strings Task 5 pastes verbatim: h1, hero line, button labels ("View projects", "Send a message"), section h2s, 3 project blurbs, 3 service descriptions, About text (keeps "3 years"), contact lines, form labels (First name, Last name, Email, Message), footer line.

- [ ] **Step 1:** Read `<skill>/references/copy.md`, `copy-voice.md`, `copy-registers.md`, `copy-moves.md` in full.
- [ ] **Step 2:** Write the fact sheet from the spec only (name, role "full-stack developer", stack Java Spring + React, 3 years, 3 projects with stacks, 3 services, 9 tools, contact). No new facts.
- [ ] **Step 3:** Write the voice card and all copy. h1 names the category and the person; one hard fact on the first screen ("3 years", or "Java Spring + React").
- [ ] **Step 4: Verify:** `node <skill>/scripts/copy-lint.mjs .taste-skill/copy.md --kind service` → no FAIL; each WARN either fixed or written down with its reason for the report.

### Task 4: Deal and page plan

**Files:**
- Create: `.taste-skill/plan.md` (kind line, deal line, one line per section).

**Interfaces:**
- Produces: hero id, palette id, type id, radius `soft`, moment id(s), nav/footer/close/rhythm/buttons/mark picks — Task 5 builds exactly these.

- [ ] **Step 1:** Read `<skill>/references/system.md`, `layout-v4.md`, `sections.md`, `cards.md`, `moments.md`, `icons.md`, `perf.md` in full.
- [ ] **Step 2:** Run from the repo root, in order:
  - `node <skill>/assets/layout/deal.mjs --type service --has photo,ui --history .taste-skill/layout-history.json`
  - `node <skill>/scripts/start.mjs deal --page service --trade "web developer" --history .taste-skill/history.json` → take the first palette and pairing (never violet: deal again)
  - `node <skill>/scripts/start.mjs css --page service --palette <id> --type <id> --radius soft --history .taste-skill/history.json`
  - `node <skill>/scripts/moments.mjs pick --page service --count 2 --fits section,statement --photo --history .taste-skill/history.json`
  - the random one-liner over the service lists: `"nav-mega|nav-split|nav-centre" "footer-visit|footer-dark|footer-columns" "close-type|close-photo" "surface-pairs|dark-band|space" "solid|tonal|block|arrow" "wordmark|initial|arc|ring|stack|dots"`
  - Check: the dealt font renders "Lê Nhựt Tân" and "Thủ Đức" (Vietnamese subset); if not, take the next pairing and say why on plan line 2.
- [ ] **Step 3:** Write `.taste-skill/plan.md`: line 1 `service`; line 2 the deal + one sentence on why the palette fits; then sections in this order with screens: `hero` (1), `projects` (one per project, 1 each, screenshot leads), `skills` (1, icons grouped Frontend / Backend / Database), `services` (1), `about` (1, portrait), `contact` (1, form + email + area), footer. Mark which section holds each moment.

### Task 5: Build `index.html`

**Files:**
- Modify (rewrite): `index.html` from `assets/starter.html`
- Create: `assets/icons/*` via `icons.mjs scan`; `share.jpg` from `shoot.mjs`
- Delete: `css/styles.css`, `js/main.js`, `js/anime.min.js`, `js/particles.min.js`, `assets/particles.json`, `assets/br1.jpg`, `assets/icon/` (replaced by kit icons), `assets/starter.html` after use

**Interfaces:**
- Consumes: Task 2 image paths and sizes, Task 3 copy, Task 4 deal.

- [ ] **Step 1:** Head: `<html lang="en" data-type="service" data-radius="soft" data-buttons data-motion>`, `<meta name="page-type" content="service">`, `<meta name="site-kind" content="other">`, title "Lê Nhựt Tân — Full-stack developer", description, `og:*` with absolute URLs on `https://lenhuttan97.github.io/Portfolio/` and `share.jpg`, `<link rel="icon" href="favicon.png">`, theme-color; the dealt `:root` block as printed; deal comment at top of `<body>`.
- [ ] **Step 2:** Hero: copy only `<section class="hero …" data-enter>` from `assets/layout/hero-<id>.html`; replace every word and picture (portrait or lead screenshot as `fetchpriority="high"`, never lazy).
- [ ] **Step 3:** Sections per `.taste-skill/plan.md`, each `main > section` with one `.wrap`, h2 first, `--h: 1|2`; screenshots as `<img srcset="…-800.webp 800w, …-1600.webp 1600w" width height loading="lazy" decoding="async" alt="<project> home page">`; project links `target="_blank" rel="noopener"`; tool icons named with `data-icon` then `node <skill>/scripts/icons.mjs scan index.html --out assets/icons --colour`.
- [ ] **Step 4:** Contact: starter `booking-form` with fields first name, last name, email (`type="email"`), message — all `required`, each `<label for>` above its field; `action="mailto:tan.lenhut97@gmail.com?subject=Portfolio%20enquiry" method="post" enctype="text/plain"`; no `data-endpoint`, no page script on submit, no success line. Email printed beside it as a `mailto:` link, plus "Thủ Đức, Hồ Chí Minh".
- [ ] **Step 5:** Mount the dealt moment(s) by copying from `assets/moments/_demo/in-page-service.html`, exactly as `moments.md` says.
- [ ] **Step 6:** Footer: name, `© 2026`, credits line from `node <skill>/scripts/photos.mjs credits` only if a stand-in photo is used.
- [ ] **Step 7:** Delete the old files listed above; `grep -rn "styles.css\|main.js\|particles\|smtpjs\|SecureToken\|animate.css\|vanilla-tilt\|font-awesome" --exclude-dir=.git --exclude-dir=docs .` → no hit.
- [ ] **Step 8:** `node <skill>/scripts/shoot.mjs --url index.html --w 1440 --out shots/1440.png --profile .taste-skill/chrome-check`, copy the hero tile to `share.jpg` (≤ 300 KB).

### Task 6: Checks and gate

**Files:**
- Modify: `index.html` (fixes only)
- Create: `.taste-skill/waivers.json` (rule-9 contact hits only, reason "owner's own contact, spec 2026-12-12")

- [ ] **Step 1:** Run, one at a time, foreground, 10-minute timeout:
  - `node <skill>/scripts/copy-lint.mjs index.html --kind service`
  - `node <skill>/scripts/consistency.mjs index.html --widths 1440,1024,820,768,390 --rhythm-widths 1440,820,768,390 --profile .taste-skill/chrome-check --page service --category "full-stack web development" --primary "Send a message"`
  - `node <skill>/assets/layout/check.mjs --url index.html --profile .taste-skill/chrome-check --sizes 1440x900,1024x768,820x1180,768x1024,390x844 --shots shots/layout`
  - `node <skill>/scripts/perf.mjs index.html --profile .taste-skill/chrome-check`
  - `shoot.mjs` at 1024, 820, 768, 390 into `shots/`
- [ ] **Step 2:** Fix every FAIL; waive only the contact rule-9 hits. Read every screenshot against the skill's checklist (section 5), including Vietnamese glyphs.
- [ ] **Step 3: Review Focus checks** with `python3 -m http.server <free port>` + `playwright-cli`:
  - `find "tan.lenhut97@gmail.com"` → visible next to the form.
  - Fill the form with message `a & b?` + newline + `line 2`, submit; `requests`/navigation shows a `mailto:tan.lenhut97@gmail.com` URL whose body holds all four fields and both lines intact; console 0 errors.
  - At 390: `eval "document.documentElement.scrollWidth - innerWidth"` → `0`.
- [ ] **Step 4:** `node <skill>/scripts/gate.mjs index.html` until the last line is `GATE: PASS` (three rounds at most; else report open FAILs to Q).

### Task 7: Prune unused kit, final verification

**Files:**
- Delete: kit folders under `assets/` the page never loads.

- [ ] **Step 1:** With the local server, `playwright-cli goto` at 1440 and 390, scroll to the bottom, `requests --static` → list every `assets/<folder>/` requested. Also `grep -o 'assets/[a-z]*/' index.html assets/system.js | sort -u`.
- [ ] **Step 2:** Delete kit folders in neither list (expected candidates: `photos/`, `objects/`, `scenes/`, `effects/`, `components/`; keep any folder `system.js` may import). Never edit a kept kit file.
- [ ] **Step 3: Verify:** `node <skill>/scripts/gate.mjs index.html` → `GATE: PASS` again; console 0 errors at 1440 and 390; total transfer at 1440 ≤ 1.5 MB (`playwright-cli --raw eval` summing `transferSize`); `du -sh assets` reported.
- [ ] **Step 4:** Spec acceptance criteria 1–9 walked one by one with the evidence line for each; `git status` and `git diff --stat` reviewed for out-of-scope files.
- [ ] **Step 5: Commit (only on Q's go):** stage by path — `index.html favicon.png share.jpg .gitignore assets/system.css assets/system.js assets/<kept kit folders> assets/img assets/icons docs/superpowers/` and the deletions; message `feat: redesign portfolio with taste-skill kit`.
