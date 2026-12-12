# Task C1.1: Type Scale

## Figma / Penpot Link
* **File:** `SPRINT-1 UX1` (Page: `Week 1`)
* **View-only link:** https://www.figma.com/design/BBhiQ4mWTOFVZHrIIYhO6Y/SPRINT-1-UX1?node-id=0-1&t=mr99Tm656iAzpTgH-1

## Base Size & Ratio Rationale
* **Base body size (`17px`):** Chosen over the `16px` minimum because Kerala PSC applicants often use budget phones and lower-quality displays in bright light, so a larger base size keeps the text readable.
* **Scale ratio (`1.25`):** Chosen as a clear, consistent modular ratio across mobile screens without generating overly large display sizes that are not needed in this flow.

## Type Scale Steps (Unused Steps Removed)
* **Note:** Unused larger steps (`65px`, `52px`, `41px`, `33px`) from the raw generator were removed because they are not needed in this flow. Remaining sizes are rounded to whole pixels and saved as Figma Text Styles.

| Step Name | Font Size | Line Height | Role in the Kerala PSC Flow |
| :--- | :--- | :--- | :--- |
| `h2` (`screen-title`) | `27px` | `35px` (`1.3`) | Main screen or page headings |
| `h3` (`section-heading`) | `21px` | `29px` (`1.4`) | Section titles and card headings |
| `body` | `17px` | `26px` (`1.55`) | Form labels, instructions, and body copy |
| `body-sm` | `14px` | `21px` (`1.5`) | Helper/hint text, notes, and captions |

## Malayalam Legibility Test (`അപേക്ഷ സമർപ്പിക്കുക`)
* **Test font & phrase:** Tested `അപേക്ഷ സമർപ്പിക്കുക` across the kept steps using **Noto Sans Malayalam** in narrow text boxes so the phrase wrapped onto multiple lines.
* **Observations & Malayalam mode adjustments:**
  * `[27px / h2]`: Wrapped onto the next line with slight crowding on tall Malayalam marks; adjusted line height to `36px` (`1.33`) as a **Malayalam mode** adjustment rather than a global change.
  * `[21px / h3]`: Wrapped onto a second line cleanly without clipping.
  * `[17px / body]`: Wrapped across lines with slight crowding between stacked/joined Malayalam characters; adjusted line height to `28px` (`1.65`) as a **Malayalam mode** adjustment.
  * `[14px / body-sm]`: Wrapped across lines with slight crowding between lines; adjusted line height to `23px` (`1.65`) as a **Malayalam mode** adjustment rather than a global change.