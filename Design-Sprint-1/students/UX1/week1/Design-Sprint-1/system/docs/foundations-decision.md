# Foundations Decision (S1.2)

- **Decided by:** Adithyan (UX1 — solo core designer)
- **Date:** 2026-12-28
- **Lock rule:** This decision cannot be reopened after Week 2 without a written decision record.

## Chosen Foundations
- **Type scale:** `sprint1` styles (`h1`, `h2`, `h3`, `body`, `small body`) — *reason:* already set up in Figma; verify `h1` wrapping and Malayalam clipping before locking S1.3 tokens.
- **Spacing scale:** 4px/8px stepped scale (`4, 8, 12, 16, 24, 32, 48, 64`) — *reason:* clear separation for grouping vs. decisions on 390px screens.
- **Colour system:** `neutral` 50–900 ramp + `border/default` + `Text/*` roles — *reason:* clean contrast baseline; expand semantic/accent roles before locking S1.3 tokens.

## Rejected Options
- **Unscaled ad-hoc sizes:** Rejected because one-off font sizes break consistency across screens.
- **Evenly spaced gaps (e.g., 4, 8, 12, 16, 20, 24):** Rejected because neighbouring steps are too close to tell apart.

## Open Notes
- Right-edge clipping on `h1` (33px) during the `iPhone 16 - 1` Malayalam check needs layout padding/wrapping verification before S1.3.