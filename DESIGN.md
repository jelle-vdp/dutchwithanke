---
name: Dutch with Anke
description: A warm, rounded teacher's page on limestone and sand, a deep brown header and band, terracotta marks, and saffron pill buttons for every action.
colors:
  terracotta: "#b4462a"
  terracotta-deep: "#93361e"
  terracotta-darker: "#7a2c18"
  saffron: "#f3c03a"
  saffron-hover: "#e5ad1c"
  limestone: "#faf5ec"
  sand: "#f1e7d6"
  blush: "#f6dfd3"
  paper: "#ffffff"
  cream: "#fff6ea"
  deep-brown: "#2b1d15"
  ink: "#22180f"
  muted: "#5e4d3e"
  muted-on-dark: "#cdbfae"
  line: "#dccdb6"
  error: "#a12b1a"
typography:
  display:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.2rem, 5.5vw, 3.5rem)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.7rem, 3.5vw, 2.4rem)"
    fontWeight: 800
    lineHeight: 1.08
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 700
    lineHeight: 1.08
    letterSpacing: "-0.015em"
  pull-quote:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.7rem, 3vw, 2.5rem)"
    fontWeight: 800
    lineHeight: 1.15
    letterSpacing: "-0.025em"
  price:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "2.4rem"
    fontWeight: 700
  body:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  lead:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "0.92rem"
    fontWeight: 700
  wordmark:
    fontFamily: "Bricolage Grotesque, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.3rem, 1.9vw, 1.6rem)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.03em"
rounded:
  field: "10px"
  panel: "12px"
  card: "16px"
  card-lg: "20px"
  portrait: "28px"
  pill: "999px"
  round: "50%"
spacing:
  gutter: "14px"
  card-gap: "20px"
  card-pad: "24px"
  card-pad-lg: "28px"
  column-gap: "48px"
  page-pad: "20px"
  section: "72px"
  wrap: "1040px"
components:
  button-primary:
    backgroundColor: "{colors.saffron}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "14px 26px"
  button-primary-hover:
    backgroundColor: "{colors.saffron-hover}"
  button-ghost:
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "14px 26px"
  button-ghost-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  button-nav:
    backgroundColor: "{colors.saffron}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 18px"
  badge:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.muted}"
    rounded: "{rounded.pill}"
    padding: "6px 14px"
  package-tag:
    backgroundColor: "{colors.terracotta-deep}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: "4px 12px"
  level-tag:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.pill}"
    padding: "3px 12px"
  chip:
    backgroundColor: "{colors.sand}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "8px 14px"
  chip-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  input:
    backgroundColor: "{colors.sand}"
    textColor: "{colors.ink}"
    rounded: "{rounded.field}"
    padding: "12px 14px"
  card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "24px"
  card-package:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card-lg}"
    padding: "28px"
  card-review-feature:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card-lg}"
    padding: "clamp(28px, 4vw, 48px)"
  card-level:
    backgroundColor: "{colors.sand}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card-lg}"
    padding: "22px"
  step-number:
    backgroundColor: "{colors.terracotta-deep}"
    textColor: "{colors.paper}"
    rounded: "{rounded.round}"
    size: "44px"
  topbar:
    backgroundColor: "{colors.terracotta}"
    textColor: "{colors.cream}"
    padding: "8px 16px"
  nav-bar:
    backgroundColor: "{colors.deep-brown}"
    textColor: "{colors.cream}"
    height: "64px"
  nav-link:
    textColor: "{colors.muted-on-dark}"
---

# Design System: Dutch with Anke

## Overview

**Creative North Star: "The Warm Kitchen Table"**

A friendly, rounded teacher's page for people who understand Dutch but do not yet dare to speak it. The reading happens on warm limestone and sand that alternate section by section; a deep brown header and one deep brown band (the trial and the packages) give the page its weight; terracotta appears as a thin strip, a ring, a line and small marks, never as a large field. Every action is a saffron pill with ink text.

Density is relaxed and readable for A2–B1 readers: a 17px Hanken Grotesk body, short measures, 72px section padding, a 1040px container. Forms are soft: pill buttons, chips and badges; 16–20px cards; round step numbers and round icon emblems. The system is flat; containers separate from their ground by tone, sometimes with a single warm hairline. Icons are small round-capped SVG line drawings: check, star and plus/minus painted through CSS masks, arrows inline, and Zoom, WhatsApp and Instagram marks drawn from an inline sprite with a 2px stroke in `currentColor`.

**Key Characteristics:**
- Limestone and sand grounds alternating per section; deep brown header and one deep brown band.
- Saffron pill buttons with ink text for every action; a ghost pill beside it for the secondary path.
- Rounded everything: pills (999px), cards (16–20px), circles for step numbers and check emblems.
- Flat surfaces: tonal contrast and 1px warm hairlines, no elevation shadows.
- Small SVG line icons (masks and a 2px-stroke sprite), mostly terracotta-deep; no glyph icons, no kicker or eyebrow labels.

## Colors

A warm, earthen palette: one fired-clay hue in three depths, one sunlit accent, and creams and browns that never go cool or gray.

### Primary
- **Terracotta** (`terracotta`): the topbar strip above the header, the 3px outline ring on the trial and featured package cards, the vertical line linking the method steps (at 45% opacity), the dashed frame of an empty photo slot, the scrollbar thumb.
- **Deep Terracotta** (`terracotta-deep`): small solid marks: step numbers, check emblems in "Herken je dit", package tags, star ratings, check and plus/minus icons, the Zoom badge icon and contact-list icons, the featured review's pull quote, the copy button's text and border, the method line's emphasis.
- **Darker Terracotta** (`terracotta-darker`): text on blush (empty photo-slot caption) and the copy button's hover.

### Secondary
- **Saffron** (`saffron`, hover `saffron-hover`): the fill of every primary action button (trial, package enquiries, WhatsApp send, the header's "Gratis proefles"), the "Anke" half of the wordmark, the Zoom line icon on the deep brown band, and the text-selection highlight.

### Neutral
- **Limestone** (`limestone`): the page ground; sections without a tint.
- **Sand** (`sand`): the alternate section ground (hero, method, reviews, contact), plus the fill of containers that sit on limestone (recognition rows, level cards, FAQ items) and of inputs, chips and the message preview.
- **Blush** (`blush`): the fill of a photo slot that has no image yet.
- **Paper** (`paper`): cards on sand and on deep brown (reviews, packages, form), hero badges; also the text color on terracotta-deep and ink fills.
- **Cream** (`cream`): all text on deep brown and terracotta (header, band, topbar); the focus outline on those grounds.
- **Deep Brown** (`deep-brown`): the sticky header and the trial-and-packages band.
- **Ink** (`ink`): body text, focus outlines on light grounds, ghost-button border, selected chips, level tags.
- **Muted** (`muted`): secondary text, list text inside cards, badge text, footer.
- **Muted on Dark** (`muted-on-dark`): header nav links and the band's subtext.
- **Warm Line** (`line`): 1px card, badge, chip and field borders; the footer rule.
- **Error** (`error`): field and form error text and the invalid-field ring.

### Named Rules
**The Warm Ground Rule.** The cream, limestone and sand grounds are a deliberate palette choice for this world, not a default; the detector's `cream-palette` rule is ignored on purpose in `.impeccable/config.json`. Keep grounds warm; never swap in cool grays or a pure white page.

**The Saffron Means Act Rule.** A saffron fill always means "do this": a button that leads to the trial or the WhatsApp message. Saffron never fills badges, tags, panels or decoration; the only non-button uses are the wordmark's "Anke", a line icon on deep brown, and the selection highlight.

**The Terracotta Line Rule.** Terracotta is drawn, not poured: a thin strip, a ring, a connecting line, a dashed frame, small round marks. It does not fill sections or large cards.

## Typography

**Display Font:** Bricolage Grotesque (with Helvetica Neue, Arial)
**Body Font:** Hanken Grotesk (with system-ui)
**Label Font:** Hanken Grotesk at 700; there is no monospace.

**Character:** A friendly, slightly quirky grotesque at heavy weights for headings and the wordmark, paired with Hanken Grotesk, a plain, open grotesque for everything read, so learners can read slowly in a second language.

### Hierarchy
- **Display** (800, clamp 2.2–3.5rem, 1.08): the hero heading only.
- **Headline** (800, clamp 1.7–2.4rem, 1.08): section headings, in sentence case.
- **Title** (700, 1.25rem, 1.08): card, step and package headings; the "Daarna kies je een pakket" bridge sets it at 1.4rem.
- **Pull quote** (800, clamp 1.7–2.5rem, 1.15, -0.025em, balanced wrap): the one student sentence lifted from the featured review, in deep terracotta inside curly quotes.
- **Price** (700, 2.4rem): package prices and "Gratis".
- **Body** (400, 17px, 1.6): all running text; hero text up to 56ch, band subtext 56ch, notes 70ch.
- **Lead** (400, 1.15rem): hero paragraphs and the method line.
- **Label** (700, 0.92rem): form labels, legends, the preview label; buttons and summaries use the body face at 700.
- **Wordmark** (800, clamp 1.3–1.6rem, -0.03em): "Dutch with Anke" in the header, "Anke" in saffron.

### Named Rules
**The No Kicker Rule.** No small label sits above a heading to announce it: no kickers, eyebrows, section numbers or uppercase tracked overlines. A heading starts its section. The kickers were removed from this build on purpose; do not reintroduce them.

**The No Mono Rule.** Labels and data are Hanken Grotesk or Bricolage; no monospace and no uppercase tracking.

## Layout

One 1040px container with 20px side padding; sections pad 72px top and bottom (hero 64/72). Section grounds alternate sand and limestone, with one deep brown band late in the page; the order is topbar, header, hero (sand), recognition (limestone), method (sand), about (limestone), reviews (sand), levels (limestone), trial and packages (brown band), FAQ (limestone, 760px measure), contact (sand), footer on limestone above a warm hairline.

Grids: hero is text plus portrait (1.2fr / .8fr, 48px gap); about is photo plus text (.8fr / 1.2fr); contact is copy plus form (.9fr / 1.1fr). Card collections use auto-fit grids (recognition rows min 380px with 14px gaps, level cards min 300px with 22px, packages min 280px with 20px). The trial card is a two-column card (1.5fr / .7fr) with the price and button in the narrow column. Reviews open with one wide featured review (pull quote .9fr / full text 1.1fr, 24px 56px gap), followed by a masonry of CSS columns (at least 280px each, up to three, 18px gap). Method steps are a 760px vertical list.

Responsive: two-column splits collapse to one at 820px (portrait capped at 320px, about photo at 340px); the featured review stacks at 820px too; the trial card stacks at 720px, where the header also hides its text links and keeps the wordmark and the saffron "Gratis proefles" pill; the review masonry drops columns as width runs out. The header is sticky; anchored sections carry a 110px scroll margin.

## Elevation & Depth

Flat. Depth comes from tonal grounds (limestone, sand, deep brown) and containers that take a different tone from their section, sometimes with a 1px warm line. There are no elevation shadows.

### Shadow Vocabulary
- **Step ring** (`box-shadow: 0 0 0 6px` sand): a solid ring around each step number that interrupts the connecting line. Masking, not elevation.
- **Invalid ring** (`box-shadow: 0 0 0 1px` error): thickens the border of an invalid field. State, not elevation.

### Named Rules
**The Contrast Ground Rule.** A container never shares its section's ground: sand containers on limestone (recognition rows, level cards, FAQ items, borderless), white containers on sand, deep brown and limestone (form, packages, reviews, with a 1px warm line where the ground is light).

## Shapes

Soft and rounded throughout. Every button, badge, tag, chip and the copy button is a full pill (999px). Step numbers and check emblems are circles. Cards, recognition rows, reviews and photo slots use 16px; package cards, level cards, the form, the trial card and the featured review use 20px; the hero portrait 28px; FAQ items, the message preview and the WhatsApp fallback panel 12px; inputs 10px.

Borders are 1px warm lines; the ghost button uses a 2px ink border; the featured package and trial card take a 3px terracotta outline. Dashed borders mean "not final yet" and appear in two places only: a 2px terracotta dash around a photo slot that has no image yet (filled blush with a darker-terracotta caption; the dash disappears once the image is in), and a 1px warm-line dash around the WhatsApp message preview, the draft the visitor is about to send.

Icons are small SVG line drawings with round caps and joins. Check, star and plus/minus are CSS masks over a solid color; arrows are inline `currentColor` SVG; the Zoom camera, WhatsApp bubble and Instagram marks come from one inline sprite (`<use>`), stroked at 2px in `currentColor` and sized 1.15em beside text (22px in the contact list).

## Components

### Buttons
- **Shape:** full pill (999px).
- **Primary:** saffron fill, ink text, Hanken Grotesk 700 at 1rem, 14px 26px padding. Hover darkens to saffron-hover and lifts 1px. Full width as the WhatsApp send button (led by the WhatsApp icon in ink) and in the trial card.
- **Ghost:** transparent with a 2px ink border and ink text, same size; hover fills ink with white text. Used next to the primary in the hero for the secondary path ("Bekijk de pakketten").
- **Nav:** the small saffron pill in the header (8px 18px).
- **Copy (utility):** transparent pill with a 1px terracotta-deep border and text, 8px 16px; hover deepens to darker terracotta.
- **Focus:** 3px ink outline, 3px offset; cream outline on deep brown and terracotta.

### Chips
- **Badge:** white pill with a 1px warm line, muted text at 0.88rem; a row of four facts under the hero buttons. A badge may lead with a terracotta-deep line icon (the Zoom badge).
- **Package tag:** terracotta-deep pill, white 700 text at 0.78rem, pinned across the top edge of the featured package card.
- **Level tag:** ink pill with white 700 text at 0.82rem, giving the CEFR range on each level card.
- **Choice chip:** sand pill with a 1px warm line, 8px 14px; checked inverts to ink fill with white text; keyboard focus draws a 3px ink outline.

### Cards / Containers
- **Corner Style:** 16px for generic cards and reviews, 20px for package, level and form cards.
- **Background:** white on sand and deep brown; sand on limestone (see The Contrast Ground Rule).
- **Shadow Strategy:** none (see Elevation & Depth).
- **Border:** 1px warm line on light grounds; none for sand containers; 3px terracotta outline for the trial and featured package.
- **Internal Padding:** 24px generic and review cards, 28px packages and form, 22px level cards, clamp 28–48px the featured review.

### Inputs / Fields
- **Style:** sand fill, 1px warm line, 10px radius, 12px 14px padding, labels in Hanken Grotesk 700 at 0.92rem above.
- **Message preview:** a sand panel with a 1px dashed warm line and 12px radius showing the WhatsApp text as it will be sent.
- **Focus:** 3px ink outline, 3px offset.
- **Error:** border and 1px ring in error, message in 700 error text below.

### Navigation
A terracotta topbar strip (cream text, 0.95rem, underlined cream link with an arrow) sits above a sticky deep brown bar, 64px tall, with an 8% cream bottom hairline. Wordmark in cream with "Anke" in saffron; plain-word links in muted-on-dark at 0.95rem that turn cream on hover; the saffron nav pill at the right. Below 720px only the wordmark and the pill remain.

### Check List
Each "Herken je dit" item is a sand row (16px radius, 18px 20px padding) led by a 34px terracotta-deep circle holding a cream check mask. Inside package cards, list items carry a 16px terracotta-deep check mask instead of bullets.

### Method Steps
A numbered vertical list: 44px terracotta-deep circles with white Bricolage 700 numbers, each ringed in the section's sand so the 3px terracotta connecting line (45% opacity) appears to pass behind them. Title and muted text sit to the right.

### Reviews
One featured review leads: a white 20px card with a warm line, the student's key sentence on the left as a deep-terracotta pull quote in curly quotes, and the stars, full text and name on the right. Below it the other reviews flow as a masonry of white 16px cards (1px warm line, 24px padding, text at 0.98rem in ink): five terracotta-deep stars as a repeated star mask, the text, then name and month in 700. A muted note names the source platforms. No slider, arrows or dots.

### Icon Line
Zoom, WhatsApp and Instagram marks sit inline before their text, stroked at 2px. Color follows the ground: terracotta-deep on light grounds (Zoom badge, contact list, where they grow to 22px), saffron on the deep brown band, ink inside the saffron WhatsApp button, muted in the footer links.

### FAQ
Native details elements as stacked 12px-radius items (sand on limestone, borderless), 16px 20px padding, 10px apart; the question in 700 with a terracotta-deep plus mask at the right that turns to a minus when open.

### Photo Slot
A 16px-radius frame (16:10, or 4:5 for the about photo) that crops a photo to cover. Without a photo it shows the blush fill, a 2px dashed terracotta border and a darker-terracotta caption naming the expected file.

## Do's and Don'ts

### Do:
- **Do** keep the page warm: limestone (#faf5ec) and sand (#f1e7d6) grounds alternating per section, deep brown (#2b1d15) for the header and the packages band.
- **Do** make every action a saffron pill with ink text, and the secondary path an ink-bordered ghost pill.
- **Do** round things: pills for controls and tags, 16–20px for cards, circles for numbers and emblems.
- **Do** give a container a different ground from its section (sand on limestone, white on sand or brown).
- **Do** draw icons as small round-capped SVG line shapes (check, star, arrow, plus/minus masks; Zoom, WhatsApp, Instagram from the sprite at a 2px stroke), mostly terracotta-deep.
- **Do** start each section with its heading.

### Don't:
- **Don't** put a kicker, eyebrow, overline or section number above a heading.
- **Don't** add elevation shadows; separate with tone and 1px warm lines.
- **Don't** use saffron for badges, tags, panels or decoration.
- **Don't** fill sections or large cards with terracotta; it is a strip, ring, line or small mark.
- **Don't** use emoji or text glyphs as icons.
- **Don't** use a dashed border except for an empty photo slot or the draft message preview.
- **Don't** use monospace or uppercase tracked labels.
