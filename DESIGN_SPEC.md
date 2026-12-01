# Purple Glass V2 — Design Specification

## Frame
- Widget grid: 4 columns × 2 rows
- Overall feel: premium glassmorphism; clean, not crowded
- Main palette:
  - Deep violet: #24113F
  - Purple: #7136B8
  - Lavender highlight: #B98CFF
  - White glow: #FFFFFF
  - Main text: #FFFFFF
  - Secondary text: #D9C9EF

## Composition
- Rounded glass panel with a faint violet border.
- Left area: weather icon, temperature, and condition.
- Right area: large percentage value and a small caption.
- Keep the two content groups vertically centered.
- Add a soft white bottom glow under each visual group; glow should fade smoothly and must not obscure text.

## Layering guidance
1. Base: translucent deep-violet rounded rectangle.
2. Glass highlight: low-opacity lavender gradient near the top edge.
3. Border: thin, low-opacity lavender/white stroke.
4. Content: white weather and percentage elements.
5. Glow: soft white radial/gradient accent below the weather icon and percentage value.
6. Optional: very subtle shadow below the full panel.

## Readability
- Use high contrast for temperature and percentage.
- Keep secondary labels smaller but readable.
- Avoid excessive bloom, neon outlines, or dense decoration.

## Export checklist
- Build in KWGT at 4×2.
- Verify weather provider and percentage source on-device.
- Check clipping at different launcher grid sizes.
- Export as a .kwgt preset and test importing it.
