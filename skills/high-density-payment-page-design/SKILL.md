---
name: high-density-payment-page-design
description: Design or redesign dense pricing, payment, checkout, upgrade, subscription, comparison, or high-information-density product pages without reducing content. Use when the user wants a page to fit above the fold, feel calmer, avoid card overload, move secondary copy into hover/tooltips/rotating copy/compact controls, compare free and paid plans together, add smooth card motion, support light/dark modes, or preserve all original text while changing how information is presented.
---

# High-Density Payment Page Design

## Goal

Preserve the user's content while reducing visible clutter. Turn a crowded payment or comparison page into a layered interface where the buyer sees the essential decision surface first, and can reveal richer explanation only when needed.

## Core Principle

Do not solve density by deleting value. Solve it by changing disclosure:

- Always visible: product name, one-line promise, plan names, prices, core comparison rows, payment state, primary actions.
- Contextual: long explanations, plan positioning, edge-case details, reassurance copy, methodology notes.
- Rotating or compact: value propositions that matter but do not need to be read at once.
- Bottom or secondary: language, region, theme, legal, payment-method support, market notes.

## Workflow

1. Inventory all content before editing.
   Classify each text block as `decision-critical`, `supporting`, `reassurance`, `control`, or `legal`. Keep all content, but decide whether it should be always visible, hover-revealed, rotated, or moved to the footer/control strip.

2. Compress the top area first.
   Make the main title centered and preferably one line on desktop. Put the long hero/supporting copy into a compact rotating message rail. Use thin top/bottom lines or an unframed band instead of another card when the area is only carrying text.

3. Replace many small text blocks with layered disclosure.
   Use hover tooltips, compact reels, accordions, or carousel-like text when content is valuable but not needed all at once. Keep the full original text in the reveal layer. Do not make every module a card.

4. Put free and paid plans into one comparison set.
   Treat the free plan as a normal comparison card when it helps remove a separate free-plan section. Its button may be disabled and purely informational, but the card should sit with the paid plans so users can compare in one scan.

5. Keep card surfaces simple.
   For pricing cards, keep plan name, price, and comparison rows visible. Move long plan descriptions and plan positioning into a card-level hover tooltip. If the user says the whole card should reveal the description, bind the tooltip to `.pricing-card`, not just the header.

6. Avoid tooltip noise.
   Do not attach tooltips to every comparison row by default. Row-level tooltips make dense pages feel twitchy. Prefer one card-level tooltip for the plan story, and only add row-level tooltips when a row is genuinely ambiguous.

7. Make compact controls discoverable but quiet.
   Replace dot pagination with left/right controls when a reel has only a few messages and dots take space. Put arrows at the rail edges, low opacity by default, and reveal them on hover/focus.

8. Move utility controls down.
   Put language, region, and theme toggles in the bottom/control strip unless they are part of the primary purchase decision. In light mode, verify inactive toggle text remains dark enough; never let inactive controls inherit white text from dark mode.

9. Add motion only when it supports confidence.
   Use sequential lazy reveal from top to bottom and left to right. For cards, use a subtle game-card hover: lift about 6-10px, scale about 1.01-1.025, optionally add small tilt and pointer-follow light. Use lerp/damping for smoothness. After reveal animations finish, remove reveal attributes or transition delays so hover transforms are not blocked.

10. Preserve buyer trust.
   Disabled states must look intentionally disabled, not broken. Free/current-plan buttons can be non-clickable. Payment/legal/security notes should remain available, but can live in a quiet footer line.

## Layout Rules

- Fit the primary desktop page into the first viewport when the user requests no scrolling; validate with `scrollHeight <= innerHeight`.
- Use line-height and spacing to make dense text breathable instead of making everything larger.
- Prefer one clear comparison grid over separate stacked sections.
- Use cards for plans or repeated items only; avoid wrapping every sentence in a card.
- Keep primary action buttons aligned across cards.
- Make long copy available through hover/focus or compact rotation, but do not hide purchase-critical facts.
- If text is truncated visually, ensure the full text is accessible through hover/focus or another explicit reveal.

## Pricing Card Pattern

Use this information hierarchy for dense pricing cards:

1. Plan name, enlarged.
2. Price, enlarged.
3. Period or unit price.
4. Compact comparison rows.
5. CTA or disabled/current-plan button.
6. Full plan explanation as card-level hover/focus tooltip.

Good defaults:

- Free plan: include in the same grid; disabled CTA such as "Current free" or "Included".
- Recommended plan: subtle highlight, not a separate oversized section.
- Savings badges: small and top-right; avoid letting badges steal space from the plan name.
- Long plan subtitles: hide from the card surface and include in the card-level tooltip.

## Rotating Copy Pattern

Use a compact reel for supporting value copy:

- Height around one text line plus padding on desktop.
- One active message visible at a time.
- Full message available on hover/focus tooltip if truncated.
- Left/right arrows at rail edges, semi-hidden until hover/focus.
- Auto-rotate only when the rail is not hovered or focused.
- Avoid decorative bars, colored side rails, or extra boxed treatments unless they add clarity.

## Light And Dark Mode Checks

Always verify both themes after changes:

- Inactive locale/theme buttons must be readable in light mode.
- Active and inactive states should both use dark text on light backgrounds unless the active background is truly dark.
- Disabled buttons must remain visibly disabled in both themes.
- Shadows should soften in light mode; do not carry heavy dark shadows unchanged.

## Validation Checklist

Before finishing, run a real browser check when possible:

- Desktop viewport such as 1366x768: `scrollHeight <= innerHeight` if one-screen fit is requested.
- Title stays one line if that was requested.
- All plan cards are visible and aligned.
- Hovering anywhere on a pricing card shows the plan description if card-level disclosure is intended.
- Comparison rows do not show accidental tooltips.
- Reel arrows exist, dots are removed if replaced, and full reel copy is accessible.
- Card hover transform is non-identity in computed style after reveal finishes.
- Light mode toggle text is readable, especially inactive language/region buttons.
- Take dark and light screenshots for visual QA.
