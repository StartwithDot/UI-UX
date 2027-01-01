
# F1.2 — IRCTC Ticket Booking Teardown

**Website:** [IRCTC](https://www.irctc.co.in/eticket/train-search)

**Version:** IRCTC Beta

## 1. User Goal

The user's goal is to search for a train, compare available
options, check seat availability and fare, enter passenger
details, and review the booking before making a payment.

## 2. User Flow

Search → Choose Train → Check Availability → Passenger Details
→ Review Booking → Payment

Different train options were explored during the walkthrough.
The process was stopped at the booking review stage without
making a payment or booking a ticket.

## 3. Screens and Observations

### 01. Train Search

![Train Search](./images/01-train-search.png)

**What works:**

- The booking form groups related journey information together
  and makes the Search Trains button clearly visible.
  (Aesthetic and Minimalist Design)

- The swap button allows passengers to reverse their departure
  and destination stations easily.
  (User Control and Freedom)

**What fails:**

- Terms such as Quota and Concession may be difficult for
  first-time passengers to understand.
  (Match Between the System and the Real World)
   

### 02. Train Selection

![Train Selection](./images/02-train-selection.png)

**What works:**

- Consistent train cards make it easier to compare departure
  times, arrival times and journey durations.
  (Consistency and Standards)

- Users can modify their search directly from the results
  page without restarting the booking process.
  (User Control and Freedom)

**What fails:**

- Class abbreviations such as SL, 3A and 2A may confuse
  first-time passengers when full names are not visible.
  (Match Between the System and the Real World)

---

### 03. Seat Availability and Fare

![Seat Availability](./images/03-seat-availability.png)

**What works:**

- Seat availability, class and fare are displayed together,
  allowing passengers to compare options easily.
  (Recognition Rather than Recall)

- The availability update timestamp informs users how
  recent the displayed seat information is.
  (Visibility of System Status)

**What fails:**

- The update timestamp is small and placed away from the
  availability cards, making it easy to overlook.
  (Visibility of System Status)

---

### 04. Passenger Details

![Passenger Details](./images/04-passenger-details.png)

**What works:**

- The progress indicator displays the current booking
  stage and remaining steps.
  (Visibility of System Status)

- Edit buttons allow passengers to modify individual
  details without restarting the booking process.
  (User Control and Freedom)

- The Calculate Fare button remains disabled when no
  passengers have been added.
  (Error Prevention)

**What fails:**

- Unfamiliar passenger preference options may require
  additional explanations for first-time users.
  (Help and Documentation)

---

### 05. Booking Review

![Booking Review](./images/05-booking-review.png)

**What works:**

- Users can review passenger and journey details before
  proceeding to payment.
  (Error Prevention)

- The payable amount and price breakdown option help
  passengers understand the booking cost.
  (Visibility of System Status)

- The Edit Details button allows passengers to correct
  information before proceeding.
  (User Control and Freedom)

**What fails:**

- Availability codes such as RLWL and WL may be difficult
  for beginners to understand at a glance.
  (Match Between the System and the Real World)

## 4. Key Findings

### Strengths

- Consistent train comparison cards.
- Clear booking progress indicators.
- Availability and fare displayed together.
- Ability to edit information throughout the booking flow.
- Review stage before payment.

### Areas for Improvement

- Simplify unfamiliar railway terminology.
- Provide explanations for unfamiliar booking preferences.
- Improve the visibility of availability update timestamps.

## 5. Learning for Kerala PSC

IRCTC uses a step-by-step progress indicator and a visible
journey summary to guide passengers through the booking flow.
Kerala PSC could adopt this pattern to help candidates track
their application progress and review selected post details
without navigating backwards.

---

**Reference:**
[Jakob Nielsen's 10 Usability Heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
