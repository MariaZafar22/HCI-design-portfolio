# Week 2: Task-Centered Process & Task Analysis

**Target System:** Campus Library Book Search & Reservation System
**Technique:** Hierarchical Task Analysis (HTA)

---

## 1. Introduction

This report applies Task Analysis to the **Campus Library Book Search & Reservation System**, an online portal where students and staff search the catalogue, check availability and reserve books for pickup. The aim is to identify user goals and break the workflow into a hierarchy of tasks, sub-tasks and actions, and to document the user assumptions and technical skills the system requires.

## 2. Users and Goals

| Item | Description |
|---|---|
| **Primary users** | Undergraduate and postgraduate students |
| **Secondary users** | Faculty and research staff |
| **Context of use** | On campus or at home, on a laptop or smartphone, often under time pressure (assignments, exams) |
| **Top-level goal (0)** | Find a required book and reserve it for pickup |
| **Supporting goals** | Check whether a book is available, join a waitlist, manage or cancel a reservation |

## 3. Hierarchical Task Analysis (HTA)

![HTA Diagram](HTA_Diagram.png)

### 3.1 Task Hierarchy

| No. | Task / Sub-task | Type |
|---|---|---|
| **0** | **Search and reserve a book** | Goal |
| **1** | **Access the system** | Task |
| 1.1 | Open the library portal (browser or app) | Action |
| 1.2 | Log in with university ID and password | Action |
| **2** | **Search for the book** | Task |
| 2.1 | Choose search type (basic / advanced) | Decision |
| 2.2 | Enter title, author, ISBN or keyword | Action |
| 2.3 | Submit the search | Action |
| 2.4 | Refine results with filters (category, year, availability) | Action |
| **3** | **Evaluate results** | Task |
| 3.1 | Review the results list | Cognitive |
| 3.2 | Open the book details page | Action |
| 3.3 | Check availability, number of copies and shelf location | Cognitive |
| **4** | **Reserve the book** | Task |
| 4.1 | Click Reserve / Hold (or Join Waitlist if unavailable) | Action |
| 4.2 | Select pickup branch and date | Action |
| 4.3 | Review and confirm the reservation | Action |
| 4.4 | Receive confirmation (on screen / e-mail) | Feedback |
| **5** | **Manage the reservation** (optional) | Task |
| 5.1 | View "My Reservations" | Action |
| 5.2 | Cancel or modify the reservation | Action |
| 5.3 | Collect the book from the library desk | Action |

### 3.2 Plans

| Plan | Description |
|---|---|
| **Plan 0** | Do 1, then 2, 3 and 4 in order. If no relevant result is found, repeat 2.2 to 2.4. If the book is unavailable at 3.3, join the waitlist at 4.1. Do 5 when needed. |
| **Plan 1** | Do 1.1, then 1.2. If login fails, retry or use "Forgot password", then repeat 1.2. |
| **Plan 2** | Do 2.1, 2.2, 2.3. If there are too many results, do 2.4 and repeat 2.3. |
| **Plan 3** | Do 3.1, 3.2, 3.3. If the book is not suitable, return to 3.1 and pick another result. |
| **Plan 4** | Do 4.1, 4.2, 4.3, 4.4 in order. |
| **Plan 5** | Do 5.1, then either 5.2 (cancel / modify) or 5.3 (collect). |

## 4. User Assumptions

1. The user has a valid university ID and password and an active library account.
2. The user knows at least one detail of the book (title, author, ISBN or subject).
3. The user is not blocked by fines, overdue books or a reservation limit.
4. The user expects search results to be accurate, quick and sorted by relevance.
5. The user expects availability status to be shown clearly (Available / Checked out / Reserved).
6. The user expects instant confirmation after reserving, with a pickup deadline.
7. The user understands basic library terms such as ISBN, hold, waitlist and branch.
8. The user has a stable internet connection and a supported device.

## 5. Prerequisite Technical Skills

| Skill | Level required |
|---|---|
| Using a web browser or mobile app | Basic |
| Typing and entering text in forms | Basic |
| Logging in and managing a password | Basic |
| Using search boxes and filters | Basic to intermediate |
| Understanding catalogue information (call number, shelf location, status) | Basic |
| Reading on-screen confirmations and e-mail notifications | Basic |

No programming or advanced technical knowledge is required.

## 6. Possible Errors and Exceptions

| Task | Possible problem | Suggested system support |
|---|---|---|
| 1.2 | Wrong or forgotten password | Clear error message, "Forgot password" link |
| 2.3 | No results found | "Did you mean...?" suggestions, spelling correction |
| 2.4 | Too many results | Sort and filter options, relevance ranking |
| 3.3 | All copies checked out | Show expected return date and waitlist option |
| 4.1 | Reservation limit reached | Explain the limit and how to free a slot |
| 4.3 | Accidental confirmation | Allow easy cancellation in step 5.2 |

## 7. Design Implications

- Keep search always visible and support auto-suggestions.
- Show availability directly in the results list to avoid extra clicks.
- Keep the reservation process short (maximum 3 steps after clicking Reserve).
- Give clear feedback and a confirmation e-mail after reservation.
- Make "My Reservations" easy to reach from every page.

## 8. Conclusion

The HTA shows that the main goal of searching and reserving a book breaks down into five tasks and 17 sub-tasks, supported by clear plans for repeating or skipping steps. Documenting the assumptions and required skills shows that the system should be usable by any registered student with basic computer knowledge, and the error analysis points to specific design improvements.
