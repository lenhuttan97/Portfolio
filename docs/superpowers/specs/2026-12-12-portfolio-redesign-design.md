# Portfolio redesign — design

Date: 2026-12-12 · Status: implemented (commit 4ec0033) · Process: SDD full

## Intent and why

A personal site that tells a recruiter or a freelance client, within one screen, who Lê Nhựt Tân
is (full-stack developer, Java Spring + React), lets them see real work, and lets them make
contact.

The current page (checked in a browser on 2026-12-12) fails at all three:

- The contact form does nothing: `https://smtpjs.com/v3/smtp.js` is blocked
  (`net::ERR_BLOCKED_BY_ORB`), and submit throws `Uncaught ReferenceError: Email is not defined`.
  The SmtpJS `SecureToken` also sits in client code.
- At 390px wide the page overflows by 472px, the nav is cut off, the portrait is squashed into a
  thin oval and project screenshots are stamp-sized.
- First load is 10617 KB (three project PNGs at 2.5–3.9 MB each). Poppins is declared but never
  loaded. The skills background is hotlinked from `services.meteored.com`. The HTML has broken
  nesting, link targets use curly quotes (`target=”_blank”`), there is dead JS, and `.DS_Store`
  is tracked.

## Audience

Both recruiters (skills, projects, experience) and freelance clients (services, projects,
contact). Projects and skills lead; services come second.

## Goals

- Redesign the whole UI. The current look, structure and effects are not kept.
- Keep the existing content. Copy is rewritten in English, with typos fixed.
- Keep a contact form, without SMTP or any third-party sender.
- Work well on phones, tablets and desktops.
- Load fast.

## Non-goals

- A framework, bundler or any build step.
- A backend or mail-sending service.
- New content: new projects, a CV, an experience timeline.
- A Vietnamese version, a blog.

## Anti-goals

- The page looks like a template or "AI-made".
- It breaks on phones.
- A working demo or source link is lost.
- A form that silently does nothing.

## Constraints

- Static HTML, CSS and JS served as-is from GitHub Pages (repo `lenhuttan97/Portfolio`), with
  `index.html` at the root.
- Built with taste-skill (`design-taste-frontend`). Page kind: `service`, site-kind `other`.
  That means: photographs and screenshots, flat grounds, real icons, one hero entrance plus one
  or two dealt moments, and the hover layer. No particles, tilt, orbit or shader effects.
- taste-skill house rule 9 (no real contacts) is overridden for the owner's own contact: the
  real email and district are kept. The phone number is dropped.
- The taste-skill kit may be copied into the repo. `.taste-skill/` and `shots/` stay out of git.
- Work happens directly on `main`. Commits only when the owner asks.

## Approaches

| Approach | Trade-off | Decision |
|---|---|---|
| A. taste-skill run | Automated browser checks at 4 widths and a finish gate; kit files added to the repo; clean company-site style, flat grounds, no showy effects | **Picked** by the owner |
| B. Hand-written HTML/CSS/JS | Free style, could keep the dark animated look; no automated checks; breaks the owner's public-website rule | Not picked |
| C. Restyle on the current structure | Least work, but not a redesign | Dropped |

## Content

Rewritten copy, same facts.

- **Hero.** Name, one plain line on what he does, actions "View projects" and "Contact", and the
  portrait `assets/av.png`.
- **Projects (lead section).** Each one gets a screenshot, stack icons, and its demo and source
  links (existing URLs, unchanged):
  - *The News Pages*: React and Redux, news from newsapi.org, deployed on Render.
    Demo `https://the-news-6412.onrender.com`, source `https://github.com/lenhuttan97/the-news-pages`,
    screenshot `assets/project3.png`.
  - *UI Shop*: HTML, CSS and JS, cut from a PSD design.
    Demo `https://lenhuttan97.github.io/suntech/`,
    source `https://github.com/lenhuttan97/fontend-SUNTECH/tree/main/full-CSS`,
    screenshot `assets/project2.png`.
  - *Google News clone*: React and Redux, newsapi.org, deployed on GitHub Pages.
    Demo `https://lenhuttan97.github.io/google-news/home`,
    source `https://github.com/lenhuttan97/google-news`, screenshot `assets/project1.png`.
    Renamed from the second "the news pages" so the two projects are told apart (Claude's call,
    from the repo name).
- **Skills.** The 9 existing tools, shown with their real icons, grouped as:
  Frontend (HTML, CSS, JavaScript, React, Redux), Backend (Java, Spring),
  Database (PostgreSQL, Oracle).
- **Services.** The 3 existing services, each with a short description (they have none today):
  Design & Front-end Development, Back-end Development, Website Performance Optimization.
- **About.** Rewritten from the current three paragraphs. Keeps "3 years".
- **Contact.**
  - Email `tan.lenhut97@gmail.com` as a `mailto:` link.
  - Area "Thủ Đức, Hồ Chí Minh".
  - Form fields: first name, last name, email, message.
  - Submit validates the fields, then opens the visitor's mail app through a `mailto:` URL with
    the subject and all fields filled in. If no mail app opens, the visitor still sees the email
    address to write to by hand.
- **Footer.** Name, year, and one licence-credits line if any stand-in asset is used.

## Acceptance criteria

1. No horizontal overflow and no empty visual at 1440, 1024, 768 and 390 px wide.
2. Console shows 0 errors on load and on form submit. A favicon is present.
3. Form: required fields and `type="email"` are validated in the browser. A valid submit opens a
   `mailto:` URL holding every field. No request goes to `smtpjs.com`, and no `SecureToken`
   remains anywhere in the working tree.
4. First load is at most 1.5 MB. Images are compressed (WebP or JPG), and images below the fold
   use `loading="lazy"`.
5. External links use `target="_blank" rel="noopener"`. All demo and source URLs are kept.
6. Accessibility: every input has a tied label, images have meaningful `alt`, keyboard focus is
   visible, and `prefers-reduced-motion` is honoured.
7. Markup nests correctly. The page has a meta description, Open Graph tags and a favicon.
8. taste-skill `gate.mjs` passes.
9. Repo hygiene:
   - `.DS_Store` is untracked.
   - `.gitignore` covers `.DS_Store`, `.taste-skill/` and `shots/`.
   - Unused files are removed: `js/anime.min.js`, `js/particles.min.js`, `assets/particles.json`,
     and `assets/br1.jpg` if unused.
   - Unused CDNs are dropped: animate.css, vanilla-tilt, and Font Awesome if unused.

## Left to the builder

Palette, fonts, exact section order within the audience priority above, the dealt moments, and
the layout of each section — all as taste-skill deals them.

## Calls made by Claude (check these)

- The second "the news pages" project is renamed "Google News clone".
- Skill groups: Frontend / Backend / Database, as listed above.
- Open Graph image: the compressed hero portrait or the lead project screenshot; absolute URLs use
  `https://lenhuttan97.github.io/Portfolio/` (the default GitHub Pages URL for this repo).
- Copy for About and the three service descriptions is written by Claude from the existing facts
  only; no new claims.
- Source images (`av.png` 649x696, project screenshots about 2846x1636) are resized and compressed
  to meet the 1.5 MB budget; the originals are replaced in the repo.

## Known risk outside this work

The SmtpJS token stays in git history after it is removed from the code. The owner should rotate
that SMTP password.
