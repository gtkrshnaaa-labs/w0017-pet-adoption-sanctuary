# Product Requirements Document: Pawline Pet Adoption Sanctuary

- Repository: `w0017-pet-adoption-sanctuary`
- Concept: Pet adoption sanctuary and rescue profiles
- Owner: gtkrshnaaa
- Status: Implemented (v1)
- Design direction: Joyful rounded friendship-club design with sunshine yellow and sky blue

## 1. Product Summary
Pawline is a design stock pet adoption sanctuary site with animal profiles, adoption process, visit and volunteer guide, and a meet-and-greet list.

## 2. Goals
- Present each adoptable animal with clear temperament and care notes.
- Guide visitors through a careful adoption process.
- Make sanctuary visits and volunteering approachable.
- Deliver a joyful rounded design distinct from all other stock sites.

## 3. Non-Goals
- No user accounts, payments, or backend service in v1.
- No third-party booking, ticketing, or e-commerce API integrations.

## 4. Target Audience
Local families, couples, and solo adopters looking for a thoughtful rescue, plus volunteers and donors.

## 5. Brand and Visual Direction
Soft sky and sunshine palette with coral accents, Fredoka rounded headings, Nunito body copy, chunky pill buttons, speech-bubble cards, and playful paw dots. This repository ships a bespoke `src/styles/site.css` with no shared stock template stylesheet.

## 6. Routes and Information Architecture
| Route | Purpose |
| --- | --- |
| `index.html` | Home with hero, featured items, story band, journal preview, and visit call to action |
| `pages/animals.html` | Meet the residents catalog with search, filters, and pals |
| `pages/animals/<slug>.html` | Eight detail pages with facts, notes, and related items |
| `pages/journal.html` | Journal index |
| `pages/journal/<slug>.html` | Four full journal articles |
| `pages/process.html` | Adoption |
| `pages/visit.html` | Visit |

## 7. Content Model
- Catalog item: id, name, category, price, unit, badge, short copy, description, notes, story, four fact pairs (Species, Age, Good with, Lives at), three detail sections, tint, and Three.js model metadata.

## 8. MVP Features
- Home, catalog, eight detail pages, journal index and four articles, and 2 info pages.
- Live search, category filters, empty state reset, quick look modal with focus trap, favorites, and persistent meet and greet list drawer.
- Eight procedural Three.js renders screenshotted through headless Chromium and optimized to 720px PNGs.
- Automated Playwright coverage and sealed 100/100 visual verification evidence.

## 9. Interaction and State
- Storage prefix: `pet-adoption-sanctuary` for favorites and meet and greet list state in localStorage.
- Modal and drawer trap focus, close on Escape, and restore focus on close.

## 10. Accessibility and Performance
- Semantic landmarks, skip link, visible focus rings, live status region, and zero automated axe violations.
- Images use intrinsic dimensions, lazy loading below the fold, and compressed optimized PNG renders.

## 11. Technical Constraints
- Static HTML, modular CSS, and classic deferred JavaScript through `window.PawlineApp`.
- Works from `file://` and from an unprivileged nginx container with dynamic 50% host resource caps.
- Pinned dependencies: `@axe-core/playwright` 4.14.1, `@playwright/test` 1.65.2, `three` 0.187.0.

## 12. Implementation Status
All PRD routes, data models, interactions, Three.js item renders, automated checks, and sealed verification evidence are implemented in v1. Verification package: `tests/verifications/tasks/task-002-pet-adoption-sanctuary/VERIFICATION.md`.
