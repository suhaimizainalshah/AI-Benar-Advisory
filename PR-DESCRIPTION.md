# Design refinement: Fraunces, the binary countdown, and quieter details

## What changes
- **Fraunces for headings,** the same face as the AI Benar home page, across every page that uses `styles.css`, the crosswalk's gear labels, the contact band's §, and the Article 50 labelling tool. Body text stays in Public Sans. Fraunces is self-hosted (SIL Open Font License, noted in `fonts/LICENSE.txt`).
- **The 1s and 0s now say something.** Read left to right, eight digits at a time, the hero's digits spell today's countdown to the next deadline on the page's timeline, in binary (for example "41 DAYS TO THE NEXT AI DEADLINE: SOUTH KOREA."). It is worked out on the visitor's device from the `datetime` values in "The dates that matter", so it updates itself daily and moves on as each deadline passes. A footer line, "What the 1s and 0s say", reveals it.
- **No coloured bars down one side:** the featured price becomes a soft brass panel; the featured tool keeps its full ledger border without the inset bar; the About facts and the crosswalk's four functions use a gold top rule (as "Who I help" already does); "Latest changes" on the crosswalk becomes a bordered box.
- **No hard offset shadows:** the hero's three outcome markers become gold dots, echoing the dot of be·nar on the home page.
- **Calmer dark mode for the contact band:** deep ledger green with light text and mint buttons, instead of a bright mint block; the § digits stay visible.
- **Shorter gear turn on the crosswalk:** 9 and 6.5 seconds instead of 36 and 26, easing to a stop. Reduced motion is still respected.

## Files
`styles.css`, `app.js`, `index.html`, `crosswalk.html`, `tools/article-50-labelling-helper.html`, `fonts/fraunces-latin.woff2`, `fonts/fraunces-latin-italic.woff2`, `fonts/LICENSE.txt`

The Source Serif 4 font files are no longer used and can be deleted in a later tidy-up.

## Checked
No script errors on the home, crosswalk, privacy, trust and Article 50 pages; Fraunces loads on all of them; the countdown's binary decodes back to its message; no WCAG 2 A or AA issues found by axe in light or dark mode; no sideways scrolling on desktop or a 390 px phone.
