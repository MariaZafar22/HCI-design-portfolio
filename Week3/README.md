# Week 3: Development of Concrete Task Examples

**Target System:** Campus Library Book Search & Reservation System (same system analysed in Week 2)

---

## 1. Introduction

This document develops three concrete, real-world task examples for the Campus Library System. Each example uses a named user, a specific situation and realistic data, and is mapped to an **initial state**, a **user goal** and **success criteria**. Each example also has a **step-by-step user expectation matrix** that shows what the user does, what the user expects to happen, and what the system must do to meet that expectation. These examples will guide interface design and later usability evaluation.

## 2. Overview of the Three Task Examples

| # | Task Example | Category | Frequency | Primary User |
|---|---|---|---|---|
| 1 | Find and reserve a textbook for pickup | Core Routine Task | Several times per week | Student |
| 2 | Request a book that the campus library does not own (inter-library loan) | Rare / Occasional Task | Once or twice per semester | Final-year student |
| 3 | First-time account setup and notification preferences | Administrative / Setup Task | Once at start, then rarely | New student |

---

## 3. Task Example 1: Core Routine Task

### 3.1 Scenario

**Ayesha Khan**, a 5th-semester BS Computer Science student, has an Operating Systems quiz on Friday. It is Tuesday evening and she is at her hostel using her smartphone. She needs the textbook *Operating System Concepts* by Silberschatz and wants to collect a copy from the main library tomorrow morning before her 10:00 AM class.

### 3.2 Task Mapping

| Element | Description |
|---|---|
| **Initial State** | Ayesha is logged in on her phone. She has no active reservations. Her account has no fines. The library has 3 copies of the book, 1 of them available at the Main Library. |
| **User Goal** | Reserve one copy of *Operating System Concepts* and collect it tomorrow morning. |
| **Success Criteria** | (1) The correct book and edition are reserved. (2) Pickup branch is Main Library and pickup date is tomorrow. (3) A confirmation appears on screen and arrives by e-mail. (4) The reservation appears in "My Reservations" with a pickup deadline. (5) The whole task takes under 2 minutes. |

### 3.3 Step-by-Step User Expectation Matrix

| Step | User Action | User Expectation | Required System Response |
|---|---|---|---|
| 1 | Opens the library app and sees the home screen | A search box is immediately visible and she is already logged in | Prominent search bar on the home screen, session retained |
| 2 | Types "operating system concepts" in the search box | Suggestions appear while typing, even if she makes a spelling mistake | Auto-suggest list with matching titles |
| 3 | Taps the search button | Relevant results appear within 2 seconds, with the exact book at the top | Results sorted by relevance, each showing title, author, edition and availability status |
| 4 | Scans the results and notices two editions (9th and 10th) | Can tell the editions apart and see which one is available | Edition, year and "Available (1 copy)" label visible in the list |
| 5 | Taps the 10th edition to open details | Sees the number of copies, shelf location and branch | Details page with availability by branch and call number |
| 6 | Taps the "Reserve" button | The button is clear and easy to tap; no need to search again | Single prominent Reserve button |
| 7 | Chooses "Main Library" and tomorrow's date for pickup | Default branch is her usual one; only valid dates are selectable | Pre-filled branch, date picker with unavailable dates disabled |
| 8 | Reviews the summary and taps "Confirm" | A short summary with book, branch, date and deadline is shown before final confirmation | Review screen with Confirm and Back options |
| 9 | Sees the confirmation message | Clear success message with pickup deadline, plus an e-mail copy | On-screen confirmation, e-mail sent, reservation added to "My Reservations" |

**Possible deviation:** If the only copy is taken by someone else while Ayesha is confirming, she expects a clear message and an offer to join the waitlist instead of a generic error.

---

## 4. Task Example 2: Rare / Occasional Task

### 4.1 Scenario

**Bilal Ahmed**, a final-year student, is writing his thesis on machine learning for medical imaging. He needs the book *Deep Learning for Medical Image Analysis* (ISBN 978-0128104088), which his campus library does not own. His supervisor suggested he request it through inter-library loan. Bilal has never done this before, so he is unsure where the option is located. He is using a laptop in the library lounge.

### 4.2 Task Mapping

| Element | Description |
|---|---|
| **Initial State** | Bilal is logged in on a laptop. A search for the book returned "No results found in campus library". He has no previous inter-library requests. |
| **User Goal** | Submit an inter-library loan request for the book and be told when it will arrive. |
| **Success Criteria** | (1) The request is submitted with correct book details. (2) Bilal receives a request ID and an estimated delivery time (e.g. 7–10 working days). (3) The request appears under "My Requests" with status "Submitted". (4) He does not need to contact library staff for help. |

### 4.3 Step-by-Step User Expectation Matrix

| Step | User Action | User Expectation | Required System Response |
|---|---|---|---|
| 1 | Searches for the book and gets "No results found" | The system explains what to do next instead of ending at an empty page | Message: "Not in our library. Request it from another library" with a visible link |
| 2 | Clicks "Request from another library" | Because this is unfamiliar, he expects a short explanation of the service, cost and delivery time | Info panel explaining inter-library loan, usual delivery time and fees |
| 3 | Starts the request form | Fields are explained and as much as possible is pre-filled from his profile and his search | Pre-filled name, ID and search text; helper text under each field |
| 4 | Enters title, author and ISBN | The system accepts the ISBN and checks it, or warns if it looks wrong | ISBN format validation with a clear inline message |
| 5 | Selects the reason (thesis / research) and needed-by date | Options are simple dropdowns; he is told if his needed-by date is unrealistic | Dropdown for reason, date warning if earlier than estimated delivery |
| 6 | Reviews the request and submits | A summary lets him check everything and edit if he made a mistake | Review screen with Edit and Submit options |
| 7 | Sees the confirmation | Request ID, estimated arrival and next steps are clearly shown | Confirmation page with request ID, estimated delivery and e-mail copy |
| 8 | Opens "My Requests" later | Sees the current status (Submitted, Processing, Arrived) | Status tracking page with notifications when the status changes |

**Possible deviation:** If a free e-book version already exists through the library's digital subscriptions, Bilal expects the system to suggest it before he submits the request.

---

## 5. Task Example 3: Administrative / Setup Task

### 5.1 Scenario

**Sara Malik** is a newly admitted student in her first week. She received a temporary password from the university. She wants to log in to the library portal for the first time, set a secure password, check her profile details and make sure she is notified by SMS and e-mail when a reserved book is ready, so she does not miss the pickup deadline.

### 5.2 Task Mapping

| Element | Description |
|---|---|
| **Initial State** | Sara has a university ID and a temporary password. Her account is active but has never been used. Her profile contains the e-mail and phone number from her admission form. Notification settings are on default (e-mail only). |
| **User Goal** | Secure her account, confirm her contact details and enable SMS and e-mail alerts, with the Main Library as her default pickup branch. |
| **Success Criteria** | (1) The temporary password is replaced with a strong new password. (2) Profile contact details are verified and correct. (3) Notification preferences show SMS and e-mail enabled. (4) Default pickup branch is saved as Main Library. (5) Sara receives a confirmation that the changes were saved. |

### 5.3 Step-by-Step User Expectation Matrix

| Step | User Action | User Expectation | Required System Response |
|---|---|---|---|
| 1 | Logs in with her ID and temporary password | A successful login that clearly asks her to set a new password | Redirect to "Change Password" with an explanation |
| 2 | Enters a new password and confirms it | Guidance on password rules and a strength indicator before she submits | Live rules checklist and strength meter, show/hide password option |
| 3 | Submits the new password | Immediate confirmation, and she stays logged in | Success message and automatic continuation to the profile page |
| 4 | Opens "My Profile" | Her name, ID, e-mail and phone are shown and can be edited | Profile page with editable contact fields |
| 5 | Corrects her phone number | The new number is validated, and she is asked to verify it | Format validation and one-time code verification |
| 6 | Opens "Notification Settings" | Sees clear choices for each alert type (reservation ready, due date, fines) | Toggle switches for e-mail and SMS per alert type |
| 7 | Turns on SMS for "Reservation ready" and "Due date reminder" | The toggles change immediately and show their state clearly | Visible on/off state, no hidden steps |
| 8 | Selects "Main Library" as the default pickup branch | The setting is remembered for all future reservations | Dropdown of branches with Main Library saved as default |
| 9 | Taps "Save changes" | A clear message that settings were saved, and a way to review them later | Confirmation message, summary of saved settings, confirmation e-mail |

**Possible deviation:** If Sara leaves the page without saving, she expects a warning about unsaved changes.

---

## 6. Comparison of the Three Tasks

| Aspect | Task 1 (Core) | Task 2 (Rare) | Task 3 (Setup) |
|---|---|---|---|
| Frequency | Very often | Rarely | Once / occasionally |
| User knowledge | Expert, knows the system | Novice for this feature | New user |
| Main design priority | Speed and efficiency | Guidance and clarity | Security and confidence |
| Typical device | Smartphone | Laptop | Laptop or phone |
| Key risk | Wasted time, wrong edition | Abandoning the request | Wrong settings, missed alerts |

## 7. Design Implications

- **Core task:** minimise steps, use defaults (preferred branch), and show availability directly in results.
- **Rare task:** provide in-context explanations, pre-filled forms and clear status tracking, because users cannot be expected to remember the process.
- **Setup task:** use clear labels, validation, strong feedback and confirmation, because mistakes affect all later tasks.
- Every task needs clear error messages and a visible next step when something goes wrong.

## 8. Conclusion

The three task examples cover the full range of use of the Campus Library System: a fast routine task, an unfamiliar occasional task and a configuration task. Each has defined initial states, goals and success criteria, and each expectation matrix lists what the user expects at each step and what the interface must provide. These can be used directly for interface design and for evaluating prototypes in later weeks.
