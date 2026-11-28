# Design

<!-- impeccable:design-schema 1 -->

## World

Conventional academic website in the al-folio × Hugo Academic family, executed with care: white page, portrait card beside the biography, dated news list, publications with venue badges, structured sections. One creative device only: a fine-line drawing of a lithium-ion battery equivalent circuit (Thevenin model: OCV(SOC) source, R0, two RC pairs, terminal voltage), drawn on a faint dot grid like engineering paper, in the cover banner above the profile card and in inner page headers. It is the model at the heart of his research. Chosen by the user over a bolder concept; no other ornament.

## Color

Restrained: neutrals plus one blue accent. Light theme by default (readers at desks and on phones in daylight); dark theme follows the system setting or the header toggle.

| Token | Light | Dark | Role |
| --- | --- | --- | --- |
| `--bg` | `#ffffff` | `#0f1419` | page |
| `--surface` | `#f6f8fa` | `#161b22` | alternate sections, cards on hover |
| `--text` | `#1f2328` | `#e6edf3` | body text |
| `--muted` | `#59636e` | `#9aa5b1` | meta, dates, authors |
| `--border` | `#d1d9e0` | `#30363d` | rules, card outlines |
| `--accent` | `#1a5fb4` | `#6ea8fe` | links, badges, circuit lines |
| `--accent-strong` | `#134a8e` | `#9ec5ff` | link hover |
| `--accent-soft` | `#e9f1fc` | `#16263d` | badge and tag fills |

## Typography

- Headings, name, section titles: **Source Serif 4** (variable, optical size on), weight 600, tracking normal.
- Body and interface: **Source Sans 3** (variable), 17 px base, line-height 1.65, measure 65–72ch.
- Numbers in dates and years use tabular figures.
- Scale: section titles clamp(1.6rem → 2.1rem); name clamp(2.4rem → 3.4rem); body 1.0625rem; meta 0.875rem.

## Layout

- Content width 1320 px with fluid gutters; prose capped at ~78ch, grids use the full width.
- Section heading row on top (title + short intro left, "see all" link right), content full width below; multi-column grids on wide screens (themes 3 columns, selected publications 2, team 2, career timeline + side panel).
- No repeated content: the name lives only in the profile card, research interests only in Research, degrees only in Career, contact only in the footer, media items only in News (filterable).
- Sections separated by generous space and a 1 px rule; alternate sections may use `--surface`.
- Profile header: portrait card (photo or initials, name, role, affiliation, icon links, citation line) on the left, biography + interests + degrees on the right.

## Components

- **Venue badge**: small rounded box (`--accent-soft` fill, `--accent` text, 600 weight, uppercase abbreviation) before each selected publication.
- **News list**: date column (tabular, muted) + one-line headline with link; category as small text tag.
- **Publication entry**: title (600), authors (muted, professor's name bold), venue in italic + year, compact outline buttons (DOI, HAL).
- **Project card**: 1 px border, 12 px radius, acronym in serif accent color, programme/role/period tags, summary, link; hover raises a soft offset shadow.
- **Timeline**: vertical 2 px line with accent dots, period in tabular figures.
- **Icon links**: monochrome inline SVG glyphs (email, Google Scholar, ORCID, LinkedIn, ResearchGate, HAL), 40 px hit area.
- **Partner card** (industry section): media strip on top (16:7). With a photo: the photo, the logo on a small white plate in the top-right corner, caption and credit on a dark gradient. Without: the logo alone, large and centred on a plain white panel (so PNG logos with a white background blend in). Below: company name in serif, period in tabular figures, entity line, sector tag, one-sentence collaboration, domain link. Logos are the partners' official files (added on request), always on a white cartouche so they read in both themes.
- **Collaboration formats**: icon tile + title + one line, four columns on wide screens; a bordered contact strip with one primary button closes the section.
- **Teaching**: the professor's intro (serif, ~66ch) beside a bordered "Programmes and roles" panel; topic chips under the intro; courses as bordered cards (level and school tags); student projects in the facility-style callout.
- Buttons and inputs: 8 px radius, 1 px border, accent fill for primary.

## Photo sliders (added on request)

- **News slider ("À la une")**: bordered card at the top of News; photo left, headline panel right (stacked on mobile); arrows, dots, pause button, swipe, keyboard; auto-advance 7 s, off with reduced motion. News without a photo get a typographic poster (outlet name on the circuit grid).
- **Gallery filmstrip**: dark film band (#15181d) with perforation rows, 4:3 frames with captions, snap scrolling, drag, arrows; click opens a native `<dialog>` lightbox.

## Partner logo band (added on request)

Under the partner cards: logos on white cartouches travel slowly to the left along a bus bar drawn across a dotted panel; current pulses run the other way on the wire. A logo passing the middle "switches on": full colour (otherwise greyscale), 8 % larger, accent border, terminals filled and haloed. Pauses on hover, keyboard focus and with its pause button; with reduced motion it is a static, scrollable row with the colour shown on hover. The editor can switch it off, change the speed, keep logos in colour, and add extra logos without a card.

## Motion

Two authored moments, both electrical: current flowing through the circuit drawing, and the partner logo band (see above). The circuit flow is a dash offset along the wires, slow, infinite but subtle. Everything else is short color and shadow transitions. `prefers-reduced-motion` stops both.

## Don'ts

- No other decorative devices (no stripes, hatching, gradients, glass, emoji icons).
- No stock photos or AI-generated imagery; the portrait is the professor's own upload, otherwise initials.
- No gray body text below 4.5:1 contrast.
