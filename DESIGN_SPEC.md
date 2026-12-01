# Purple Glass V2 — Design Specification

## Frame
- Widget grid: 4 columns × 1 row
- Canvas ratio: 400 × 100
- Premium purple glassmorphism, clean and compact
- Palette: deep violet #24113F, purple #7136B8, lavender #B98CFF, white #FFFFFF
- Main text white; secondary text #D9C9EF

## Composition
- Left 42%: large live clock with date beneath.
- Right 58%: weather icon, temperature and condition; battery icon and live percentage.
- Thin translucent divider between time and information groups.
- Soft white glow beneath the weather and battery blocks, not around the glyphs or text.

## Layering guidance
1. Translucent deep-violet rounded rectangle, corner radius about 30/400 canvas units.
2. Thin low-opacity lavender highlight near the top edge.
3. Subtle vertical divider.
4. Clock and date on the left.
5. Weather and battery content on the right.
6. Two soft white low-opacity glow accents below weather and battery content.

## Readability
- Keep the time as the strongest element.
- Temperature and battery percentage should remain legible at 4×1.
- Avoid extra labels if they crowd the row.
- Glow must be blurred and subtle, never opaque white circles.

## Export checklist
- Set launcher widget area to 4×1.
- Configure a weather provider in KWGT.
- Verify battery percentage and date/time on-device.
- Export from KWGT as .kwgt and test re-importing.
