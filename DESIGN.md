# DESIGN.md — AI Benar Advisory site

Source of truth for any agent building pages on the advisory site
(aibenar.dev/AI-Benar-Advisory/). Read this before writing CSS.
Values are taken from the live `styles.css` tokens. The advisory
site shares the home site's ledger palette, with a wider wrap and
its own type pairing: it is the shopfront, the home site is the
record.

## 1. Visual theme and atmosphere

A calm professional practice, not a SaaS landing page. Paper, ink,
ruled lines, deep ledger green, restrained brass. The visitor is
often a compliance lead or founder deciding whether to trust this
practice with AI governance; the design must read as evidence and
care, never hype. No purple gradients, no frosted glass, no stock
heroes, no countdown timers or popups.

Tagline, keep verbatim: "True to the rules. Right for your users."
Descriptor: "Independent AI compliance and governance for the EU,
Vietnam, South Korea and ASEAN." (Site copy also covers the UK and
the Arab Gulf; keep market claims exactly as the live pages state
them, never broader.)

## 2. Colour palette and roles

- `--paper:#f7f8f6` page background
- `--surface:#ffffff` raised surfaces
- `--band:#eef1ee` alternating section band
- `--ink:#15231f` primary text
- `--muted:#52615b` secondary text
- `--line:#dbe2dd` hairline rules and borders
- `--ledger:#1b5e4f` primary brand green: links, primary actions
- `--brass:#c9a227` accent only: focus rings, one highlighted
  figure or price per view
- `--brass-soft:#f3ead0` pale brass wash for callouts

Dark mode mirrors these tokens (see styles.css). Brass is a
highlighter, not a paint colour (Von Restorff).

## 3. Typography

- Headings: "Source Serif 4" (self-hosted), Georgia fallback.
- Body: "Public Sans" (self-hosted), system sans fallback.
- Prices and figures: tabular numbers, stated plainly with what
  is included. Published prices are part of the design: the
  visitor should never have to hunt for them (Pareto).

## 4. Component styling

- Radius 14px on cards and panels; 1px `--line` borders; no soft
  drop shadows, no blur.
- One primary action per view: the free 20-minute call. Secondary
  actions are text links. The booking call ends every page
  (peak-end rule); small print never does.
- Focus: brass outline, always visible.
- EU flag appears with its non-affiliation disclaimer as a small
  asterisk footnote at the bottom of About. Keep both together.

## 5. Layout principles

- Wrap max 1120px. Reading text narrower than the wrap.
- Serial position: offer and proof first (what it is, who it is
  for, evidence), prices visible, booking call last.
- Progressive disclosure: summary first, detail on the page or one
  click away; never a wall of legal text above the fold.
- New content replaces something; pages do not grow by accretion
  (Parkinson's law). Keep keyword-rich copy; do not trim
  descriptions for brevity alone (SEO is a design requirement).

## 6. Depth and elevation

Flat. Bands and rules create structure; shadows do not.

## 7. Do's and don'ts

Do: lead with the EU AI Act transparency duties using the words
"chatbot" and "label"; state limits plainly ("not legal advice"
where the live copy does); British English; short "/" sister-site
addresses.

Don't: overclaim ("every rule", "AI done right" and similar dead
taglines stay dead); claim the extension detects a specific
undisclosed chatbot; urgency tricks, fake scarcity, exit popups;
emoji as icons; github.io addresses in links.

## 8. Responsive behaviour

Single column under ~40rem; price tables stack; tap targets at
least 44px. Respect `prefers-reduced-motion` and
`prefers-color-scheme`.

## 9. Agent prompt guide

When asked to build or change a page: use these tokens, check the
result against the 20 UX laws, end on the booking call, keep
prices visible, and keep every market and capability claim exactly
as evidenced on the live site. If a change needs a new colour,
font or claim, stop and ask.
