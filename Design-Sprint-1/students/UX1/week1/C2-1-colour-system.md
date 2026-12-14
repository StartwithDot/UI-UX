## 1. Neutral Ramp
- **Generation method:** Generated 10 perceptually uniform lightness stops in [Leonardo](https://leonardocolor.io/theme.html) (`1.13` to `13.86` contrast against `#ffffff`, with the lightest stop mapped to `50` and the `1000` swatch `#2c2c2c` mapped to `900`).
- **Darkest reference (`neutral-900`):** `#2c2c2c`

| Token | Hex | vs `#ffffff` | vs `#2c2c2c` | Allowed Usage |
| :--- | :--- | :--- | :--- | :--- |
| `neutral-50` | `#f1f1f1` | `1.13:1` | `12.36:1` | Surface tint or subtle divider only — never text on `#ffffff` |
| `neutral-100` | `#a2a2a2` | `2.55:1` | `5.47:1` | Subtle container fill or text on `#2c2c2c` — never body text on `#ffffff` |
| `neutral-200` | `#7f7f7f` | `4.00:1` | `3.49:1` | Large text, icons, or UI borders — not small body text |
| `neutral-300` | `#6a6a6a` | `5.41:1` | `2.58:1` | Body text and labels on `#ffffff` (passes 4.5:1 AA) |
| `neutral-400` | `#5b5b5b` | `6.79:1` | `2.06:1` | Body text and secondary copy on `#ffffff` (passes 4.5:1 AA) |
| `neutral-500` | `#4f4f4f` | `8.19:1` | `1.70:1` | Primary/body text and form labels on `#ffffff` (passes 4.5:1 AA) |
| `neutral-600` | `#454545` | `9.59:1` | `1.46:1` | Body text and headings on `#ffffff` (passes 4.5:1 AA) |
| `neutral-700` | `#3c3c3c` | `11.03:1` | `1.27:1` | Headings and body text on `#ffffff` (passes 4.5:1 AA) |
| `neutral-800` | `#343434` | `12.45:1` | `1.12:1` | Headings and high-contrast text on `#ffffff` (passes 4.5:1 AA) |
| `neutral-900` | `#2c2c2c` | `13.97:1` | `1.00:1` | Primary dark text and headings on light/white surfaces (passes 4.5:1 AA) |



## 2. Primary Ramp (10 Steps: `50`–`900`)
- **Source & rationale:** Chosen as a calm, high-trust civic ocean/slate blue anchored around `#2779a7` with `#12415A` (`primary-500`) as the primary brand action shade for Kerala PSC so primary actions stay clear on mobile screens and remain separate from green/amber/red status signals.
- **Generation method:** Generated 10 perceptually uniform lightness stops in [Leonardo](https://leonardocolor.io/), mapped to `primary-50` through `primary-900`, and checked against `#FFFFFF` and `#2c2c2c` in [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).

| Token | Hex | vs `#FFFFFF` | vs `#2c2c2c` | AA Pass (`4.5:1` / `3:1`) | Allowed Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `primary-50` | `#C1D9E6` | `1.46:1` | `9.53:1` | `4.5:1` Fail / `3:1` Fail | Soft tinted surface or banner background only — never text on `#FFFFFF` |
| `primary-100` | `#8EBBD2` | `2.06:1` | `6.78:1` | `4.5:1` Fail / `3:1` Fail | Light accent surface or subtle card fill — never small text on `#FFFFFF` |
| `primary-200` | `#5C9CBE` | `3.02:1` | `4.62:1` | `4.5:1` Fail / `3:1` Pass | UI borders, icons, or large text (`3:1+` on `#FFFFFF`) — not small body text |
| `primary-300` | `#297DAA` | `4.56:1` | `3.06:1` | `4.5:1` Pass / `3:1` Pass | Interactive links, buttons, or labels on `#FFFFFF` (`4.5:1+`) |
| `primary-400` | `#1B5E82` | `7.07:1` | `1.98:1` | `4.5:1` Pass / `3:1` Pass | High-contrast brand text, links, or interactive controls on `#FFFFFF` |
| `primary-500` | `#12415A` | `10.88:1` | `1.28:1` | `4.5:1` Pass / `3:1` Pass | Primary brand anchor — primary buttons, active nav, and key actions on light surfaces |
| `primary-600` | `#113B52` | `11.86:1` | `1.18:1` | `4.5:1` Pass / `3:1` Pass | Strong dark brand text and active/hover states on light surfaces |
| `primary-700` | `#0F354A` | `12.90:1` | `1.08:1` | `4.5:1` Pass / `3:1` Pass | High-contrast brand headings and text on light surfaces |
| `primary-800` | `#0D2F42` | `13.98:1` | `1.00:1` | `4.5:1` Pass / `3:1` Pass | Deep navy text or strong brand accents on light surfaces |
| `primary-900` | `#0C2A3B` | `14.89:1` | `1.07:1` | `4.5:1` Pass / `3:1` Pass | Darkest brand shade for high-contrast text on light surfaces |

---



## 3. Semantic Colours (Four Meaning Pairs)
- **Method:** Selected four semantic pairs (**Success**, **Warning**, **Error**, and **Information**) with light **surface** tints for banners/boxes and dark **text** shades for readable messages (such as error text under the photograph upload field), verified against `#FFFFFF`, `#2c2c2c`, and each matching pair in [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).

| Token | Hex | vs `#FFFFFF` | vs `#2c2c2c` | AA Pass (`4.5:1` / `3:1`) | Allowed Usage |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `semantic-success-surface` | `#ECFDF5` | `1.05:1` | `13.26:1` | `4.5:1` Fail / `3:1` Fail | Success banner/box background fill only — never text on `#FFFFFF` |
| `semantic-success-text` | `#166534` | `7.13:1` | `1.96:1` | `4.5:1` Pass / `3:1` Pass | `6.77:1` on `#ECFDF5` — confirmation text or icons on surface or `#FFFFFF` |
| `semantic-warning-surface` | `#FFFBEB` | `1.04:1` | `13.47:1` | `4.5:1` Fail / `3:1` Fail | Warning banner/box background fill only — never text on `#FFFFFF` |
| `semantic-warning-text` | `#92400E` | `7.09:1` | `1.97:1` | `4.5:1` Pass / `3:1` Pass | `6.84:1` on `#FFFBEB` — caution/deadline text on surface or `#FFFFFF` |
| `semantic-error-surface` | `#FEF2F2` | `1.09:1` | `12.77:1` | `4.5:1` Fail / `3:1` Fail | Error alert box or invalid field tint only — never text on `#FFFFFF` |
| `semantic-error-text` | `#B91C1C` | `6.47:1` | `2.16:1` | `4.5:1` Pass / `3:1` Pass | `5.91:1` on `#FEF2F2` — error text (e.g., under photograph upload field) on surface or `#FFFFFF` |
| `semantic-info-surface` | `#EFF6FF` | `1.09:1` | `12.83:1` | `4.5:1` Fail / `3:1` Fail | Info callout background fill only — never text on `#FFFFFF` |
| `semantic-info-text` | `#1E40AF` | `8.72:1` | `1.60:1` | `4.5:1` Pass / `3:1` Pass | `8.01:1` on `#EFF6FF` — informational notice text on surface or `#FFFFFF` |