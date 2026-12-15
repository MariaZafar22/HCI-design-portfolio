# Task-Centered Walk-Through Evaluation Log

**System:** Campus Library Book Search and Reservation System
**Fidelity of designs:** Low-fidelity wireframes (see the wireframes folder)
**Evaluation method:** Task-centered cognitive walk-through
**Rating scale:** Yes = no problem expected, Partial = some users may hesitate or err, No = users are likely to fail at this point

## 1. Task Examples Evaluated (from Week 3)

| Task | Type | User goal | Initial state | Success criterion |
|---|---|---|---|---|
| Task 1 | Core routine | Find a textbook and reserve it for pickup | Student is logged in on the library home screen | A reservation ID and a pickup deadline are displayed |
| Task 2 | Rare / occasional | Request a book that the library does not hold | Student has searched and received no results | A book request is submitted and a request ID is shown |
| Task 3 | Administrative / setup | Update contact details and reminder preferences | Student is logged in on the home screen | Updated details are saved and confirmed on screen |

## 2. Wireframe Index

| Screen | File |
|---|---|
| T1-S1 Library Home | wireframes/task1-screen1-library-home.png |
| T1-S2 Search Results | wireframes/task1-screen2-search-results.png |
| T1-S3 Book Details | wireframes/task1-screen3-book-details.png |
| T1-S4 Reservation Confirmed | wireframes/task1-screen4-confirmation.png |
| T2-S1 No Results Found | wireframes/task2-screen1-no-results.png |
| T2-S2 Book Request Form | wireframes/task2-screen2-request-form.png |
| T2-S3 Request Submitted | wireframes/task2-screen3-request-submitted.png |
| T3-S1 My Account | wireframes/task3-screen1-my-account.png |
| T3-S2 Edit Profile and Notifications | wireframes/task3-screen2-edit-profile.png |
| T3-S3 Changes Saved | wireframes/task3-screen3-changes-saved.png |

## 3. Walk-Through: Task 1 (Search and Reserve a Book)

### Step 1.1: Type a keyword on the home screen and press Search (T1-S1)

| Question | Answer | Justification |
|---|---|---|
| Q1. Will the user try to achieve the right effect? | Yes | The user arrives with the goal of finding a book, and a search is the natural first action. |
| Q2. Will the user notice the correct action is available? | Yes | The search field is the first and largest element on the screen. |
| Q3. Will the user associate the action with the intended effect? | Yes | The placeholder text and the SEARCH button label state the purpose clearly. |
| Q4. Will the user see progress? | Yes | A results screen loads immediately after the search. |

### Step 1.2: Review the results and open the correct book (T1-S2)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | The user wants a copy that can actually be collected, so scanning for the right title is expected. |
| Q2 | **Partial** | Availability is shown as small grey text, identical in style for available and checked-out books. Users may open an unavailable title by mistake. |
| Q3 | Yes | "View details" clearly leads to more information about the book. |
| Q4 | Yes | The book details screen opens with the cover, title and author the user selected. |

### Step 1.3: Press Reserve on the book details screen (T1-S3)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | Once the user sees the book is available, reserving it is the obvious next step. |
| Q2 | Yes | RESERVE is a high-contrast, full-width button. |
| Q3 | **Partial** | Some students expect the word "Borrow" or "Issue". It is also unclear that the book is held for a limited time rather than issued immediately. |
| Q4 | Yes | The confirmation screen follows directly. |

### Step 1.4: Read the confirmation and note the pickup deadline (T1-S4)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | Users expect confirmation after a transaction. |
| Q2 | Yes | The success message and tick icon are prominent. |
| Q3 | Yes | The reservation ID and book title confirm what was done. |
| Q4 | **Partial** | The collection deadline is displayed in small grey text. A user who misses it may lose the reservation without realising why. |

## 4. Walk-Through: Task 2 (Request a Book Not Held by the Library)

### Step 2.1: Recognise that the book is unavailable and find the request option (T2-S1)

| Question | Answer | Justification |
|---|---|---|
| Q1 | **Partial** | After a "No results found" message, many users will assume the library does not have the book and leave, rather than look for a request option. |
| Q2 | **No** | "Request this book" is a small text link at the bottom of the screen, away from the message the user is reading. |
| Q3 | **Partial** | The label is clear, but its styling looks like a footnote rather than an action. |
| Q4 | Yes | The request form opens as soon as the link is pressed. |

### Step 2.2: Complete the request form and submit (T2-S2)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | The form heading states the purpose. |
| Q2 | Yes | The SUBMIT REQUEST button is prominent. |
| Q3 | Yes | The button text matches the intended effect. |
| Q4 | **Partial** | Required fields are not marked, and the search term the user already typed is not pre-filled, which makes the form feel slow and uncertain. |

### Step 2.3: Check the submission and learn how to follow it up (T2-S3)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | Users expect a confirmation and a next step. |
| Q2 | **Partial** | "Track request" is small grey text, so users may not realise they can follow progress. |
| Q3 | Yes | The request ID and the email notice make the outcome clear. |
| Q4 | Yes | A confirmation message with a request ID is displayed. |

## 5. Walk-Through: Task 3 (Update Profile and Reminder Preferences)

### Step 3.1: Find the correct settings area (T3-S1)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | The user knows contact details are changed under the account area. |
| Q2 | Yes | The account menu lists clearly separated items. |
| Q3 | **Partial** | "Profile Settings" and "Notification Settings" are separate entries. Users may not know which one holds their email address, since it relates to both. |
| Q4 | Yes | The selected settings screen opens. |

### Step 3.2: Edit contact details and reminder toggles, then save (T3-S2)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | The screen presents the fields the user came to change. |
| Q2 | Yes | The SAVE CHANGES button is clearly styled. |
| Q3 | Yes | The label describes the action. |
| Q4 | **Partial** | The Save button is at the bottom of a long page, and the toggles give no hint whether they save instantly or only after Save is pressed. |

### Step 3.3: Confirm that the changes were saved (T3-S3)

| Question | Answer | Justification |
|---|---|---|
| Q1 | Yes | Users expect to verify the update. |
| Q2 | Yes | A green confirmation banner appears at the top. |
| Q3 | Yes | The summary lists the new values. |
| Q4 | Yes | The saved values are displayed back to the user. |

## 6. Summary of Results

| Result | Count | Share |
|---|---|---|
| Yes | 30 | 75% |
| Partial | 9 | 22.5% |
| No | 1 | 2.5% |
| Total questions asked | 40 | 100% |

The core routine task (Task 1) performs well. The most serious problem is in the rare task (Task 2), where the only "No" answer occurs because the request option is not visible. This is a typical pattern: rarely used paths receive less design attention and fail first.

## 7. Friction-Point Register and UI Fixes

| ID | Screen | Question | Friction point | Severity (1 low to 3 high) | Proposed UI fix |
|---|---|---|---|---|---|
| F1 | T1-S2 | Q2 | Availability status is small grey text and looks the same for all books. | 2 | Use colour-coded badges (green "Available", red "Checked out") and add an "Available now" filter that is on by default. |
| F2 | T1-S3 | Q3 | "Reserve" may be confused with "Borrow", and the holding period is not explained. | 2 | Add helper text under the button: "Held for you for 48 hours. Collect from the Issue Desk." |
| F3 | T1-S4 | Q4 | The pickup deadline is easy to miss. | 3 | Show the deadline in bold in a highlighted box and offer an "Add reminder" option. |
| F4 | T2-S1 | Q1, Q2, Q3 | The request option is hidden and styled like a footnote. | 3 | Replace the link with a primary button, "Cannot find it? Request this book", placed directly below the "No results" message. |
| F5 | T2-S2 | Q4 | Required fields are unmarked and the search term is not pre-filled. | 2 | Mark required fields with an asterisk, pre-fill the title from the search term, and show inline validation. |
| F6 | T2-S3 | Q2 | The tracking option is not noticeable. | 1 | Show a status timeline: Submitted, Under review, Ordered, Available. |
| F7 | T3-S1 | Q3 | Profile and notification settings are split, which causes uncertainty. | 1 | Merge into one entry, "Profile and Notifications". |
| F8 | T3-S2 | Q4 | The Save button is out of view and the toggle behaviour is unclear. | 2 | Use a sticky Save button and show "Unsaved changes" until the user saves. |

## 8. Planned Design Changes for the Next Iteration
1. Introduce colour-coded availability badges and an "Available now" filter (F1).
2. Add helper text and a highlighted deadline box to the reservation flow (F2, F3).
3. Promote the book request option to a primary button on the "No results" screen (F4).
4. Improve the request form with required-field markers, pre-filled title and a status timeline (F5, F6).
5. Combine profile and notification settings and make the Save button sticky (F7, F8).

## 9. Conclusion
The walk-through showed that the basic search and reservation flow is easy to learn, but the system needs clearer visual feedback and stronger visibility for rarely used functions. The proposed fixes are small changes that address all eight friction points before moving on to higher-fidelity prototypes.
