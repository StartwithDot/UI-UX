# C1.2 — Spacing Scale

## Base Unit
- **Base unit:** `8px` (`0.5x` half-step multiplier = `4px`)
- **Why:** An `8px` base unit keeps layout decisions consistent and predictable across desktop and mobile, while `0.5x` (`4px`) gives fine-grained control for tight groupings on a `390px` phone screen without creating ambiguous gaps.

## Spacing Steps
`4px, 8px, 12px, 16px, 24px, 32px, 40px, 56px, 72px`

| Token | Formula (`8px` base) | Value | Primary Use |
| :--- | :--- | :--- | :--- |
| `space-1` | `8 × 0.5` | `4px` | Micro-gaps (icon to label, inline helper text spacing) |
| `space-2` | `8 × 1` | `8px` | Tightly coupled lines within a single rule or field group |
| `space-3` | `8 × 1.5` | `12px` | Compact internal padding and closely related items |
| `space-4` | `8 × 2` | `16px` | Standard element spacing and card/container padding |
| `space-5` | `8 × 3` | `24px` | Separation between distinct form or detail groups |
| `space-6` | `8 × 4` | `32px` | Section separation within a single screen |
| `space-7` | `8 × 5` | `40px` | Major block separation on mobile and desktop layouts |
| `space-8` | `8 × 7` | `56px` | Pre-action buffer separating review from high-stakes actions |
| `space-9` | `8 × 9` | `72px` | Top-level section breathing room on larger viewports |

- **Progression check:** Steps grow non-linearly at the upper end (`24 → 32 → 40 → 56 → 72`) so neighboring values remain clearly distinct to the eye rather than looking like accidental variations.

## Mapped to the Kerala PSC Flow
1. **`8px` (`8 × 1`) — Between a photograph/application rule line and its sub-note:** Tight enough that the rule (e.g., name and date requirement on the photo) and its clarification read as one related unit (Gestalt proximity) on both `390px` mobile screens and desktop.
2. **`24px` (`8 × 3`) — Between two distinct detail groups on the check-your-answers / OTR review screen:** Wide enough to separate personal details from qualification or post-selection details without leaving awkward empty space on a mobile viewport.
3. **`56px` (`8 × 7`) — Space above the primary action / final Submit button:** Creates a deliberate visual pause between reviewing provisional details and committing to an application that cannot be deleted or altered once submitted.