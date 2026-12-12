# Accessibility Audit – Findings

## 1. WCAG 2.2.2 and 2.4.7

**Issue: Keyboard Navigation and Focus Visibility**

- When navigating through the page using the keyboard, there is no visible indicator to show which item is currently selected on the screen.
- There is no proper response or visual feedback for users.
- Keyboard navigation is not working properly.

## 2. WCAG 2.1.1 – Keyboard Accessible

- Keyboard navigation is possible, but it is not functioning properly.
- It does not provide proper feedback to the user.
- When navigating or clicking, users cannot identify which page is selected or which page they will be directed to.

**Additional observation:**
- Keyboard focus and navigation need to be reviewed.
- The required contrast ratio for text and focus indicators should be maintained.

---

## 3. WCAG 1.4.3 – Contrast (Minimum)

### 1. Button Contrast

- There are multiple buttons on the page with different colours.
- The text inside these buttons does not meet the standard contrast ratio of 4.5:1.
- Some measured contrast ratios are:
  - 1.37:1
  - 1.88:1
  - and less than two for buttons.
- These values do not meet the required standard contrast ratio.

### 2. Announcements

- The contrast ratio for the announcements heading is approximately 4.49:1.
- However, it still fails to meet the required WCAG AA standard of 4.5:1.
- One body-text element in the comments section passes the contrast test with a ratio of approximately 8.96:1.

### 3. Links page

- Links page large text passes the contrast ratio test contrast is 4.45:1.

### 4. Notifications

- Notifications -> body text ratio is 12.63:1 which passes the test.

### 5. Tips to Applicants

- tips to applicants -> big text ratio is 16.13:1 which passes the test.

---

## 4. WCAG 1.3.1 and 4.1.2

**Issue: Screen Reader Accessibility and Programmatic Information**

- When using a screen reader, the User ID column is announced incorrectly.
- It appears to announce the login column instead.
- The User ID and Password fields are not properly identified.
- The password field is announced as "Password, row 2". [Unclear]

**Status: Fail**

**Proof / Evidence:**

- The fields are static and do not have proper behaviour or meaningful states.
- Screen readers are also unable to read the information properly.
- Some additional information is announced incorrectly by the screen reader.

---

## 5. WCAG 2.5.8 – Target Size (Minimum)

- The search button does not have sufficient clickable space.
- The button's target size needs to be reviewed to meet the WCAG minimum requirements.
- The current dimenions of search is 80*16

---

## 6. OTR Login Page – Form Validation

**Issue: Missing Visual Feedback and Error Indication**

- On the OTR login page, when the login button is clicked without entering the required details, the page does not provide proper visual feedback.
- The input fields do not have a clear colour indicator to identify errors.
- The same appearance is maintained across all the fields, even when information is missing.
- If any login details are missing, the only feedback provided is a small message box.
- There is no clear visual indication of which field requires attention.

---

## 7. WCAG 1.3.1 and 4.1.2

**Issue: Screen Reader Compatibility**

- The screen reader is unable to read the text and information properly.
- It reads some meaningless or incorrect English words instead of the intended content.

**Status: Fail**