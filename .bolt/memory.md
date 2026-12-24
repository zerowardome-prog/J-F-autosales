# Project memory

## Product intent & audience

- JF Auto Sales — a car dealership website consisting of two self-contained HTML pages (main site + landing page variant).
- Goal this phase: get the existing site running in Bolt via a lightweight Vite environment; user explicitly wants zero redesign — preservation only, with later improvements planned.
- Audience: prospective car buyers contacting the dealership.

## Brand personality & voice

- Not yet inferred; existing design and copy are to remain untouched, so no rebranding should be assumed.

## Visual design & UX direction

- Site is fully self-contained: all CSS and JavaScript are inline within the HTML — no external stylesheets or script files; no build step needed beyond static serving.
- Known interactive elements to preserve: scroll-driven services system, photo/technical view switcher, animations, all images and logos.
- Functional elements: appointment system/form, quick-contact button, Google Maps directions links, SMS "open text message" flow, two dealership phone numbers displayed.
- Responsive behavior matters: live preview must work on desktop and mobile; verify any future edits on both.

## Decisions, constraints & rationale

- Chose Vite purely as a dev server wrapper; no code transformations, bundling changes, or refactoring of the legacy inline structure.
- Root cause of the original failure was missing project scaffolding (no package.json), not broken site code — nothing in the HTML/CSS/JS required fixing.
- Constraint: do not redesign, replace, simplify, or remove any existing content or behavior; all future work is incremental improvement on top of the preserved site.
- Do not restructure the inline-CSS/JS into separate files unless the user asks.

## Open questions & assumptions

- Assumed both HTML pages should remain independent full pages; routing/served entry (which page is default) confirmed as homepage in preview.
- Not yet known: whether user wants the two pages linked, SEO/meta improvements, or which "improvements" they plan next.
- Phone numbers and external integration details (Maps links, SMS flow) are live business data — treat as content to preserve, not modify.