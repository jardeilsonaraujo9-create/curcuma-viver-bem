# Project memory

## Product intent & audience

- Vite + React web app, likely a marketing/landing page or conversion-focused site (inferred from tracking stack).
- Primary audience appears Brazilian (user communicates in Brazilian Portuguese).

## Brand personality & voice

- User communicates in Brazilian Portuguese; respond in Portuguese unless instructed otherwise.
- Direct, task-oriented requests; values exactness and minimal side effects.

## Visual design & UX direction

- No visual or UX changes inferred this turn.
- Strong constraint: visual appearance and page functionality must not be altered when adding/modifying tracking scripts.

## Decisions, constraints & rationale

- Tracking scripts are centralized in `index.html` `<head>` only; no tracking snippets in `src/` or `public/`.
- Exactly 4 tracking scripts, in order:
  1. Google Ads gtag.js — `AW-11270200926`
  2. Microsoft Clarity — ID `zkyqxu5lpv`
  3. UTMify Google Pixel (obfuscated loader)
  4. UTMify UTM script (obfuscated loader)
- Clarity snippet originally had a typo (extra `]` before `.push`); corrected to functional form while preserving intent.
- Build must pass after script changes.
- Project was clean of prior/duplicate tracking scripts at time of this task.

## Open questions & assumptions

- Assuming single-page Vite React app with one primary `index.html`.
- Exact product/purpose of the site not yet confirmed; inferred from marketing-tracking stack.
- Whether tracking scripts should remain hardcoded in `index.html` vs. injected via a config-driven loader is undecided.