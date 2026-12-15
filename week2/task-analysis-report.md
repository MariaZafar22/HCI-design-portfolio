# Hierarchical Task Analysis Report

**System:** Campus Library Book Search and Reservation System
**Method:** Hierarchical Task Analysis (HTA)
**Diagram:** hta-diagram.png

## 1. Selected System and Context
The Campus Library Book Search and Reservation System lets students and staff search the library catalogue, check whether a book is available and reserve it for pickup at the library desk. It is used on campus and off campus, usually in short sessions between classes.

## 2. User Goals
| ID | User goal | Frequency | Importance |
|---|---|---|---|
| G1 | Find a book and reserve it for pickup | High | High |
| G2 | Request a book the library does not hold | Low | Medium |
| G3 | Keep contact details and reminders up to date | Low | Medium |

The detailed analysis below focuses on the main goal, G1. Goals G2 and G3 are developed as task examples in Week 3.

## 3. Hierarchical Task Analysis

### 3.1 Goal Hierarchy

| No. | Task or action | Type |
|---|---|---|
| 0 | Find and reserve a book | Overall goal |
| 1 | Log in to the library portal | Sub-goal |
| 1.1 | Open the library portal | Action |
| 1.2 | Enter student ID and password | Action |
| 1.3 | Press Login | Action |
| 2 | Search for the book | Sub-goal |
| 2.1 | Enter title, author or keywords | Action |
| 2.2 | Apply filters such as subject or availability (optional) | Action |
| 2.3 | Submit the search | Action |
| 3 | Review the results | Sub-goal |
| 3.1 | Scan titles and authors | Cognitive action |
| 3.2 | Check the availability status | Cognitive action |
| 3.3 | Open the book details | Action |
| 4 | Reserve the book | Sub-goal |
| 4.1 | Verify edition and shelf location | Cognitive action |
| 4.2 | Press the Reserve button | Action |
| 4.3 | Confirm the reservation if asked | Action |
| 5 | Record the confirmation | Sub-goal |
| 5.1 | Note the reservation ID | Cognitive action |
| 5.2 | Note the pickup deadline | Cognitive action |

### 3.2 Plans (Order and Conditions)

| Plan | Rule |
|---|---|
| Plan 0 | Do 1, then 2, 3, 4 and 5 in order. Skip 1 if the user is already logged in. If no copy is available at 3.2, return to 2 and search again, or end the task. |
| Plan 1 | Do 1.1, 1.2 and 1.3 in order. |
| Plan 2 | Do 2.1. Do 2.2 only if the result list is too large. Then do 2.3. |
| Plan 3 | Do 3.1 and 3.2. If a copy is available, do 3.3. Otherwise repeat the search. |
| Plan 4 | Do 4.1, 4.2 and 4.3 in order. |
| Plan 5 | Do 5.1 and 5.2 in any order. |

## 4. User Assumptions

| Area | Assumption |
|---|---|
| Users | University students and staff who are familiar with basic web and mobile applications. |
| Device | Mainly smartphones; sometimes laptops. |
| Connectivity | Campus Wi-Fi or mobile data of variable quality. |
| Motivation | Users want to finish quickly and are not interested in learning the system. |
| Knowledge of the book | Users know the title, the author or the course topic, but rarely the ISBN. |
| Account | Every user already has a valid student or staff ID and password. |
| Library rules | Users do not know the holding period or the pickup procedure in advance. |

## 5. Prerequisite Technical Skills

| Skill | Required level |
|---|---|
| Using a web browser or mobile application | Basic |
| Typing keywords into a search field | Basic |
| Using filters and sorting | Basic to moderate |
| Managing a login (remembering ID and password) | Basic |
| Understanding the status words "Available" and "Checked out" | Basic |
| Reading a confirmation message and noting a deadline | Basic |

## 6. Observations and Design Implications

| No. | Observation from the analysis | Design implication |
|---|---|---|
| 1 | Step 3.2 (check availability) is a critical decision point, and everything after it depends on it. | Make availability the most visible piece of information on the result screen. |
| 2 | The user must remember a deadline at step 5.2 with no help from the system. | Show the deadline prominently and offer a reminder. |
| 3 | Login (step 1) adds effort before the user's real goal begins. | Keep the user signed in and allow browsing before login. |
| 4 | Filters in step 2.2 are optional but important when the result list is long. | Provide simple, visible filters. |
| 5 | If no copy exists, the HTA gives the user no path forward (Plan 0 ends or repeats the search). | Add an alternative path, such as requesting the book (developed in Week 3). |

## 7. Conclusion
The task analysis shows that the main user goal can be completed in five sub-goals and fewer than twenty actions. The highest-risk points are the availability check, the deadline, and the dead end when no copy exists. These findings drive the task examples in Week 3 and the walk-through in Week 4.
