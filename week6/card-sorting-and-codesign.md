# Participatory Design Session: Card Sorting and Co-Design Requirements

**System:** Campus Library Book Search and Reservation System
**Session format:** Remote, written co-design session through a messaging application
**Date:** December 2026
**Participants:** University students who use the library (responses reported as Participant A)
**Technique:** Open card sort, plus a written sketch description of the home screen

## 1. Purpose and Research Questions
1. How do real users group library functions and content?
2. What labels do users naturally give to those groups?
3. What should appear first on the home screen?
4. Which functions are confusing, duplicated or missing?
5. Do the baseline structure and the personas from Week 5 hold up with real users?

## 2. Method
Each participant received the same written scenario: search for a book, reserve it, and request it if the library does not hold it. They were given 20 function cards and asked to (1) sort the cards into three to five groups and name each group, (2) say what should appear at the top of the home screen and what should be hidden in the menu, (3) point out anything confusing or missing, and (4) name the first thing they look for and the most important feature. No hints were given about where cards belong. Participation was voluntary, and responses are reported under participant labels with no names.

## 3. Card Set

| No. | Card |
|---|---|
| 1 | Search by title or author |
| 2 | Advanced search (subject, year, language) |
| 3 | Check book availability |
| 4 | Reserve a book |
| 5 | View my reservations |
| 6 | Cancel a reservation |
| 7 | Request a book the library does not have |
| 8 | Track my book request |
| 9 | Borrowing history |
| 10 | Due dates and renewals |
| 11 | Fines and payments |
| 12 | Update my email and phone number |
| 13 | Notification and reminder settings |
| 14 | Library opening hours |
| 15 | Contact a librarian |
| 16 | Help and frequently asked questions |
| 17 | New arrivals |
| 18 | Recommended books for my course |
| 19 | Digital books and journals |
| 20 | Library rules and policies |

## 4. Baseline Structure (designer's proposal, kept hidden until after the sort)

| Menu group | Cards |
|---|---|
| Find Books | 1, 2, 3, 17, 18, 19 |
| My Reservations | 4, 5, 6, 7, 8 |
| My Account | 9, 10, 11, 12, 13 |
| Help and Information | 14, 15, 16, 20 |

## 5. Card Sorting Results

### 5.1 Groups Created by Participant A

| Group name given by participant | Cards | Participant's reason |
|---|---|---|
| Search and Discover | 1, 2, 17, 18, 19 | All of these are about finding things, so they should be in one place. |
| My Books | 3, 4, 5, 6, 7, 8, 9, 10 | Everything about books the user has borrowed, reserved or requested belongs together. |
| Fees and Fines | 11 | Kept separate because it is the most stressful item and should be easy to notice. |
| My Account | 12, 13 | Personal details and notifications. |
| Help and Library Info | 14, 15, 16, 20 | Hours, librarian, FAQ and rules are not needed every day, so they share one group. |

### 5.2 Comparison with the Baseline Structure (Participant A)

| Card | Participant A group | Baseline group | Result |
|---|---|---|---|
| 1 Search by title or author | Search and Discover | Find Books | Match |
| 2 Advanced search | Search and Discover | Find Books | Match |
| 3 Check availability | My Books | Find Books | Difference |
| 4 Reserve a book | My Books | My Reservations | Match |
| 5 View my reservations | My Books | My Reservations | Match |
| 6 Cancel a reservation | My Books | My Reservations | Match |
| 7 Request a missing book | My Books | My Reservations | Match |
| 8 Track my request | My Books | My Reservations | Match |
| 9 Borrowing history | My Books | My Account | Difference |
| 10 Due dates and renewals | My Books | My Account | Difference |
| 11 Fines and payments | Fees and Fines | My Account | Difference |
| 12 Update contact details | My Account | My Account | Match |
| 13 Notification settings | My Account | My Account | Match |
| 14 Opening hours | Help and Library Info | Help and Information | Match |
| 15 Contact a librarian | Help and Library Info | Help and Information | Match |
| 16 Help and FAQ | Help and Library Info | Help and Information | Match |
| 17 New arrivals | Search and Discover | Find Books | Match |
| 18 Recommended for my course | Search and Discover | Find Books | Match |
| 19 Digital books and journals | Search and Discover | Find Books | Match |
| 20 Library rules | Help and Library Info | Help and Information | Match |

A card counts as a match when the participant's group holds the same cards as the baseline group, even if the group name differs.

**Agreement of Participant A with the baseline:** 16 of 20 cards (80%).
**Cards that differ:** 3 (availability), 9 (history), 10 (due dates), 11 (fines).

### 5.3 Summary of Findings
- The baseline structure was largely confirmed. The Find Books, Help and Account groups matched, and all cards about reservations and requests were kept together.
- Borrowing history and due dates were placed with the user's own books rather than with account settings. Participants see them as part of "what I have", not "who I am".
- Fines and payments were separated into their own group because the participant considers them the most stressful item.
- Checking availability was not seen as a separate function from reserving. The participant expects to see availability in the search result and to reserve from the same place.
- Requesting a book and tracking the request were seen as one function.

## 6. Co-Design Results: Home Screen

The participant described the home screen as follows.

```
+--------------------------------------+
|  [ Search by title or author...    ] |   Large search bar, first element
|                                      |
|  [Check Availability] [Reserve]      |   Three quick-action buttons
|  [My Due Dates]                      |
|                                      |
|  (Menu)                              |   Hidden: contact details, notifications,
|                                      |   opening hours, FAQ, rules
+--------------------------------------+
```

- **Placed first:** a large search bar, followed by three quick actions: Check Availability, Reserve and My Due Dates.
- **Moved into the menu:** update contact details (12), notification settings (13), opening hours (14), FAQ (16) and rules (20), because they are not daily tasks.
- **Core expectation:** if a book is available the user reserves it, and if it is not available the user requests it, in no more than two clicks.

## 7. User Feedback Log

| No. | Participant | Observation | Type | Design implication |
|---|---|---|---|---|
| 1 | A | Availability and reserve should not be separate options. Search results should show availability and a Reserve button. | Feedback | Combine them in the result list and the book details screen. |
| 2 | A | Requesting a book and tracking the request look like the same function. | Feedback | Provide one "Requests" area with a status view. |
| 3 | A | Fines were put in a group of their own because they cause the most worry. | Unexpected behaviour | Keep fines clearly visible and separate from account settings. |
| 4 | A | Rules and policies are never opened by users and should sit in the menu. | Feedback | Place rules under Help and Library Info. |
| 5 | A | A barcode or QR scan should allow a user to find and reserve a book on the shelf. | Feature preference | Consider as a later enhancement. |
| 6 | A | A waitlist should notify the user when a checked-out book returns. | Feature preference | Add a waitlist option on unavailable books. |
| 7 | A | A reminder one day before the due date is needed, otherwise fines occur without warning. | Feature preference | Add due-date reminders in notification settings. |
| 8 | A | A dark mode is wanted for night-time reading. | Feature preference | Offer a dark theme. |
| 9 | A | The most important feature is availability and reserve, reachable in two clicks. | Priority | Make this the primary path of the home screen. |

**Statement from the participant on priority:** "If these two things are not possible within two clicks, the app is useless."
**First thing the participant looks for:** the search function.

## 8. Synthesised Co-Design Requirements

| ID | Requirement | Source | Priority |
|---|---|---|---|
| R1 | The home screen shall show a large search bar as the first element. | Participant A, Week 4 | High |
| R2 | Below the search bar there shall be three quick actions: Check Availability, Reserve and My Due Dates. | Participant A | High |
| R3 | Availability and a Reserve button shall appear in the search results and on the book details screen, so that reserving takes no more than two clicks. | Participant A, Week 4 (F1, F2) | High |
| R4 | The "No results" screen shall offer a prominent "Request this book" option, and requests shall be tracked in the same area. | Participant A, Week 4 (F4, F6) | High |
| R5 | The menu shall use these groups: Search and Discover, My Books, Fees and Fines, My Account, Help and Library Info. | Participant A | High |
| R6 | Fines and payments shall have their own clearly visible entry. | Participant A | Medium |
| R7 | The system shall send a reminder one day before a due date. | Participant A | High |
| R8 | Unavailable books shall offer a waitlist with a notification when the book returns. | Participant A | Medium |
| R9 | The reservation confirmation shall show a highlighted pickup deadline. | Week 4 (F3) | High |
| R10 | Contact details and notification settings shall be combined in one place with a clear Save button. | Week 4 (F7, F8), Participant A | Medium |
| R11 | The system should support scanning a barcode or QR code to find and reserve a book. | Participant A | Low (later) |
| R12 | The system should offer a dark mode. | Participant A | Low |

### 8.1 Recommended Menu Structure After Co-Design

| Menu group | Cards |
|---|---|
| Search and Discover | 1, 2, 17, 18, 19 |
| My Books (with a Requests view) | 3 to 10 |
| Fees and Fines | 11 |
| My Account | 12, 13 |
| Help and Library Info | 14, 15, 16, 20 |

## 9. Reflection
- **What was confirmed:** the Week 5 assumption that users are short of time and want a fast route from search to reservation. The participant stated this directly as a two-click rule.
- **What was challenged:** the baseline placed borrowing history, due dates and fines under My Account. The participant grouped them with the user's own books, and separated fines.
- **Link to earlier weeks:** the findings agree with the walk-through of Week 4, which found that availability and the request option were not visible enough.
- **Limitations:** the session was written and remote, so there was no live sketching and responses were not observed in real time. This version reports the responses of one participant, so the findings are indicative and should be confirmed with further participants.
- **Next step:** use the recommended menu structure and requirements to build a medium-fidelity prototype.
