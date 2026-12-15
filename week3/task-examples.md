# Concrete Task Examples

**System:** Campus Library Book Search and Reservation System
**Basis:** The goals and hierarchy identified in the Week 2 task analysis

## Overview

| Task | Type | Who and how often | Why it matters |
|---|---|---|---|
| Task 1: Search for a textbook and reserve it | Core routine | Any student, several times per semester | It is the main purpose of the system, so it must be fast and error-free. |
| Task 2: Request a book that the library does not hold | Rare or occasional | A few users per month | It is the fallback when the main task fails, and rarely used functions are easily overlooked. |
| Task 3: Update contact details and reminder settings | Administrative or setup | Once per semester | Wrong contact details mean missed reservation and due-date notices. |

---

## Task 1: Core Routine Task

### Task Example
Ayesha is a fifth-semester student. Her database systems course starts a mid-term assignment tomorrow, and the recommended textbook is "Database System Concepts" by Silberschatz. She does not want to buy it. Between two classes she opens the library system on her phone, searches for the title, checks that a copy is available and reserves it so that it will be waiting for her at the issue desk this evening.

### Task Definition

| Element | Description |
|---|---|
| Initial state | Ayesha is logged in and is on the library home screen. She is using a smartphone. |
| User goal | Reserve a copy of "Database System Concepts" and know when and where to collect it. |
| Triggering event | A course assignment requires the textbook. |
| Success criteria | A confirmation screen shows the reservation ID and the pickup deadline, and the reservation appears under "My Reservations". |
| Failure conditions | The user reserves the wrong edition, reserves a copy that is not available, or misses the pickup deadline. |
| Estimated duration | Less than two minutes. |

### Step-by-Step User Expectation Matrix

| Step | User action | What the user expects to see or happen | Possible problem |
|---|---|---|---|
| 1 | Types "database systems" in the search box and presses Search. | A list of matching books appears within a few seconds. | The user enters a long phrase or a misspelling and receives no results. |
| 2 | Scans the result list for the correct title and author. | Each book shows its title, author and whether it is available. | The availability status is hard to see, so an unavailable book is chosen. |
| 3 | Taps "View details" on "Database System Concepts". | A page opens with the cover, edition, shelf location and number of copies. | The user cannot tell which edition is the right one. |
| 4 | Presses the Reserve button. | The system holds a copy and gives immediate feedback. | The user is unsure whether "Reserve" means the same as "Borrow". |
| 5 | Reads the confirmation. | A message shows the reservation ID, the collection place and the deadline. | The deadline is overlooked and the reservation expires. |

---

## Task 2: Rare or Occasional Task

### Task Example
Dr. Imran Malik teaches a machine learning elective. He wants to recommend "Quantum Machine Learning" to his students and searches for it, but the library has no copy. Instead of giving up, he wants to submit a request for the library to purchase it and to know that his request has been received.

### Task Definition

| Element | Description |
|---|---|
| Initial state | The user is logged in and has just searched for "quantum machine learning", which returned no results. He is using a laptop. |
| User goal | Submit a purchase request for the missing book and receive confirmation. |
| Triggering event | A search returns "No results found" for a book the user needs. |
| Success criteria | A confirmation screen shows a request ID and tells the user how he will be notified. |
| Failure conditions | The user cannot find the request option, abandons the task, or submits an incomplete request. |
| Estimated duration | Three to four minutes. |

### Step-by-Step User Expectation Matrix

| Step | User action | What the user expects to see or happen | Possible problem |
|---|---|---|---|
| 1 | Reads the "No results found" message and looks for what to do next. | A clear suggestion or button offering a way to request the book. | The request link is small or hidden, so the user leaves. |
| 2 | Selects "Request this book". | A request form opens, with the searched title already filled in. | The user has to retype information. |
| 3 | Enters the author, the optional ISBN and the reason for the request. | Required fields are clearly marked and errors are explained at once. | It is unclear which fields are mandatory. |
| 4 | Presses "Submit request". | The system confirms that the request has been sent. | The user is not sure whether the submission worked. |
| 5 | Reads the confirmation and the next-step information. | A request ID is shown, with an explanation of how and when he will hear back, and a way to track the request. | There is no way to follow the request, so the user emails the librarian instead. |

---

## Task 3: Administrative or Setup Task

### Task Example
At the start of the new semester Ayesha has a new mobile number and a new university email address. She wants the library to send her reservation and due-date reminders to the new details, and she wants to switch off SMS messages but keep email reminders on.

### Task Definition

| Element | Description |
|---|---|
| Initial state | Ayesha is logged in and is on the library home screen. Her old contact details are stored in the system. |
| User goal | Update her email and mobile number and set her reminder preferences. |
| Triggering event | A change of contact details at the start of the semester. |
| Success criteria | The new details and preferences are saved, a confirmation message appears, and the updated values are shown on screen. |
| Failure conditions | The user changes the details but does not save them, edits the wrong setting, or cannot find the settings page. |
| Estimated duration | Two to three minutes. |

### Step-by-Step User Expectation Matrix

| Step | User action | What the user expects to see or happen | Possible problem |
|---|---|---|---|
| 1 | Opens "My Account" from the home screen. | An account page with clearly named settings options. | Profile and notification settings are separate, and the user does not know which to open. |
| 2 | Opens the profile and notification settings. | A page showing the current email, mobile number and reminder switches. | Current values are not displayed, so the user is unsure what will change. |
| 3 | Types the new email address and mobile number. | The fields accept the new values and flag invalid formats immediately. | The error message does not explain what is wrong. |
| 4 | Turns SMS reminders off and keeps email reminders on. | The switches change clearly between on and off states. | It is unclear whether switches take effect at once or only after saving. |
| 5 | Presses "Save changes" and reads the confirmation. | A message says the profile was updated and shows the new values. | The Save button is below the visible area, so the user leaves without saving. |

---

## Coverage of the Week 3 Requirements

| Requirement | How it is met |
|---|---|
| Core routine task | Task 1 |
| Rare or occasional task | Task 2 |
| Administrative or setup task | Task 3 |
| Initial state, user goal and success criteria | Given in the task definition table of each task |
| Step-by-step user expectation matrix | Given for every task |

## Link to the Next Week
These three tasks are the basis of the low-fidelity wireframes and the cognitive walk-through in Week 4.
