# Week 4: Evaluation of Designs via Task-Centered Walk-Through

| | |
|---|---|
| **Objective** | Evaluate low-fidelity wireframes using a structured task walk-through. |
| **System** | Campus Library Book Search and Reservation System |
| **Method** | Cognitive (task-centered) walk-through with four core questions |
| **Deliverable** | Completed walk-through evaluation log with interface friction points and UI fixes |

## The Four Core Questions
1. Will the user try to achieve the right effect?
2. Will the user notice that the correct action is available?
3. Will the user associate the correct action with the intended effect?
4. If the correct action is performed, will the user see progress?

## Low-Fidelity Wireframes

**Task 1: Search and reserve a book (core routine)**

| Library home | Search results | Book details | Confirmation |
|---|---|---|---|
| <img src="wireframes/task1-screen1-library-home.png" width="170"> | <img src="wireframes/task1-screen2-search-results.png" width="170"> | <img src="wireframes/task1-screen3-book-details.png" width="170"> | <img src="wireframes/task1-screen4-confirmation.png" width="170"> |

**Task 2: Request a book the library does not hold (rare)**

| No results | Request form | Request submitted |
|---|---|---|
| <img src="wireframes/task2-screen1-no-results.png" width="170"> | <img src="wireframes/task2-screen2-request-form.png" width="170"> | <img src="wireframes/task2-screen3-request-submitted.png" width="170"> |

**Task 3: Update profile and reminders (administrative)**

| My account | Edit profile | Changes saved |
|---|---|---|
| <img src="wireframes/task3-screen1-my-account.png" width="170"> | <img src="wireframes/task3-screen2-edit-profile.png" width="170"> | <img src="wireframes/task3-screen3-changes-saved.png" width="170"> |

## Results at a Glance

| Answer | Count | Share |
|---|---|---|
| Yes | 30 | 75% |
| Partial | 9 | 22.5% |
| No | 1 | 2.5% |
| Total questions | 40 | 100% |

The core routine task performs well. The only "No" occurs in the rare task, where the option to request a book is hard to see.

## Friction Points and Fixes (summary)

| ID | Friction point | Severity (1 to 3) | Fix |
|---|---|---|---|
| F1 | Availability looks the same for all books | 2 | Colour-coded badges and an "Available now" filter |
| F2 | "Reserve" may be confused with "Borrow" | 2 | Helper text about the holding period |
| F3 | Pickup deadline is easy to miss | 3 | Highlighted deadline and reminder option |
| F4 | Request option is hidden on "No results" | 3 | Primary "Request this book" button |
| F5 | Required fields unmarked, title not pre-filled | 2 | Required markers and a pre-filled title |
| F6 | Request tracking not noticeable | 1 | Status timeline |
| F7 | Profile and notifications split | 1 | One combined entry |
| F8 | Save button out of view | 2 | Sticky Save button and unsaved-changes indicator |

## Contents
The full question-by-question analysis is in [walkthrough-evaluation-log.md](walkthrough-evaluation-log.md).
