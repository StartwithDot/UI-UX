# C2.2 – Semantic Colour Roles (Kerala PSC Redesign)

> **What is this file?**
> In `C2.1`, we created our colour palette (tokens like `neutral-50` and `primary-500`).
> In `C2.2`, we assign each colour a **job name (called a role)**—such as `page background`, `interactive default`, or `error text`.
> **Rule:** Never write raw hex codes (like `#FFFFFF`) in the role tables below—only use token names from `C2-1-colour-system.md`.

---

## 1. Backgrounds & Surfaces (Layers on the Screen)

These roles control the page background and the cards/boxes that sit on top of it.

| Role Name (The Job) | Token from `C2.1` | What sits behind it? | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- |
| `page background` | `neutral-50` | — | `1.13:1` vs pure white | The main background behind every screen |
| `surface` | `neutral-50` | `page background` | Needs border or white token | Cards, notification boxes, and form containers |
| `surface raised` | `neutral-50` | `surface` | Needs border or shadow | Dropdown menus, sticky bars, and pop-up modals |

---

## 2. Borders & Outlines (Lines & Boxes)

Non-text boundaries and outlines must have at least **3:1** contrast against the background so users can clearly spot inputs and dividers.

| Role Name (The Job) | Token from `C2.1` | Sits on top of | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- |
| `border default` | `neutral-200` | `surface` | `3.54:1` (`>= 3:1` Pass) | Subtle divider lines and resting input box outlines |
| `border strong` | `primary-400` | `surface` | `6.26:1` (`>= 3:1` Pass) | Active input field outlines when typing |

---

## 3. Text Roles (Words Users Read)

Readable text must have at least **4.5:1** contrast against its background so candidates can read it easily on mobile screens outdoors.

| Role Name (The Job) | Token from `C2.1` | Sits on top of | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- |
| `text primary` | `neutral-900` | `surface` | `12.36:1` (`>= 4.5:1` Pass) | Main headings, form labels, and body paragraphs |
| `text secondary` | `neutral-400` | `surface` | `6.01:1` (`>= 4.5:1` Pass) | Helper text, dates, category numbers, and hints |
| `text disabled` | `neutral-100` | `interactive disabled` | `2.26:1` (Inactive limit) | Faded label inside a button you cannot click yet |

---

## 4. Primary Accent, Interactive Buttons & Keyboard Focus

Our civic blue primary ramp serves as our **single accent system** (one accent only, per `C2.1` rules). These roles control primary action buttons (like **"Apply Now"**), active links/highlights, and the outline shown when navigating with the keyboard `Tab` key.

| Role Name (The Job) | Token from `C2.1` | Sits on top of | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- |
| `interactive default` | `primary-500` | `surface` | `10.88:1` (with white label) | Main action button background (e.g., "Apply Now") |
| `interactive hover` | `primary-600` | `surface` | `11.86:1` (with white label) | Slightly darker blue when hovering over a button |
| `interactive pressed` | `primary-700` | `surface` | `12.90:1` (with white label) | Darkest blue while actively tapping/clicking |
| `interactive disabled` | `neutral-50` | `surface` | Low contrast (inactive) | Muted fill for a disabled "Submit" button |
| `focus ring` | `primary-300` | `page background` & button | `4.03:1` vs page (`>= 3:1` Pass) / `2.39:1` vs button (`< 3:1` without gap) | Keyboard `Tab` outline around buttons and inputs (use 2px offset gap) |

### Optional Accent Helper Roles (Using Primary Civic Blue Ramp)

If you need subtle accent highlights (such as active navigation badges, selected tabs, or text links) without introducing a second hue:

| Role Name (The Job) | Token from `C2.1` | Sits on top of | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- |
| `accent text` | `primary-400` | `surface` | `6.26:1` (`>= 4.5:1` Pass) | Text links (e.g., "View Notification PDF") and active nav labels |
| `accent surface` | `primary-50` | `surface` | `1.29:1` (Tint only) | Soft civic-blue tint behind selected filters or active cards |
| `accent border` | `primary-200` | `surface` | `2.67:1` vs `neutral-50` (`3.02:1` vs `#ffffff`) | Highlight border on selected cards or active tabs |

---

## 5. Status Messages (Error, Success, Warning & Info)

Each status pairs a **very light background tint** (`surface`) with a **dark, high-contrast text colour** (`text`) so alerts are easy to read.

| Status Group | Role Name (The Job) | Token from `C2.1` | Paired Background | Contrast Check | Plain-English Use in Kerala PSC |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Error** | `error text` | `semantic-error-text` | `error surface` | `5.91:1` (`>= 4.5:1` Pass) | Error text under a failed photo upload |
| **Error** | `error surface` | `semantic-error-surface` | `surface` | `1.09:1` (Tint only) | Light red background box behind an error alert |
| **Error** | `error border` | `semantic-error-text` | `surface` | `5.91:1` (`>= 3:1` Pass) | Red outline around an invalid upload or input field |
| **Success** | `success text` | `semantic-success-text` | `success surface` | `6.77:1` (`>= 4.5:1` Pass) | Confirmation text when an action succeeds |
| **Success** | `success surface` | `semantic-success-surface` | `surface` | `1.05:1` (Tint only) | Light green background box for confirmations |
| **Warning** | `warning text` | `semantic-warning-text` | `warning surface` | `6.84:1` (`>= 4.5:1` Pass) | Deadline warnings and photo rule cautions |
| **Warning** | `warning surface` | `semantic-warning-surface` | `surface` | `1.04:1` (Tint only) | Light amber background box for caution alerts |
| **Info** | `info text` | `semantic-info-text` | `info surface` | `8.01:1` (`>= 4.5:1` Pass) | OTR instructions and general notice text |
| **Info** | `info surface` | `semantic-info-surface` | `surface` | `1.09:1` (Tint only) | Light blue background box for informational callouts |

---

## 6. Real-Life Kerala PSC Flow Checks

1. **Error text below the photograph upload field:**
   - `error text` (`semantic-error-text`) on `error surface` (`semantic-error-surface`) hits **5.91:1** (and **6.47:1** on pure white), passing the **4.5:1** rule for small text.
   - Always show a clear text explanation (dimensions, file size, name/date strip rule) alongside the red colour so colour-blind users also understand what went wrong.
2. **Disabled "Submit" button:**
   - `text disabled` (`neutral-100`) on `interactive disabled` (`neutral-50`) has **2.26:1** contrast. Disabled controls are exempt from the 4.5:1 rule, and this low ratio clearly signals that the button is inactive until required fields are filled.
3. **Keyboard focus ring on "Apply Now" (`primary-300`):**
   - `focus ring` (`primary-300`) achieves **4.03:1** against `page background` (`neutral-50`) and **4.56:1** against pure white, clearing the **3:1** requirement against the background.
   - Directly touching the `primary-500` button fill, `primary-300` vs `primary-500` is **2.39:1** (`< 3:1`), so always render the focus ring with a **2px outer gap (`outline-offset: 2px`)** over `page background` (`neutral-50`) so the ring maintains `4.03:1` separation from the background.

---

## 7. Gaps Found (To Improve Later)

- **Missing pure white surface token:** `C2.1` started at `neutral-50` (`#f1f1f1`) and did not include a `neutral-0` (pure white) token. Right now `page background`, `surface`, and `surface raised` all share `neutral-50`, so cards rely on `border default` (`neutral-200`) to stand apart until a white token is added.
- **Focus ring direct-edge contrast & mid-step error border:** `primary-300` passes `3:1` against `page background` (`4.03:1`), but scores `2.39:1` if touching `primary-500` directly without an outer offset gap. Also, `C2.1` did not include a medium crimson step (around `3:1`) specifically for borders, so `error border` currently reuses `semantic-error-text`.