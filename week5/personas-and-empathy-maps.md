# User Personas and Empathy Maps

**System:** Campus Library Book Search and Reservation System

## 1. Purpose
User-centered design starts by stating clearly who the users are and what is assumed about them. Unstated assumptions are the most common source of usability problems. This report records those assumptions, then makes them concrete through two personas and their empathy maps.

## 2. User Assumptions

### 2.1 Technical Proficiency

| Area | Assumption | Design implication |
|---|---|---|
| General IT skill | Most users are comfortable with social media, messaging and online shopping, but are not experts. | Use familiar patterns. Avoid technical terms such as "query" or "metadata". |
| Search skill | Users type short, natural keywords (a title, an author or a course topic) and rarely use advanced search. | Provide a single search box with forgiving matching and spelling suggestions. |
| Account management | Users rarely change settings and may forget how to do it. | Keep account settings simple and clearly labelled. |
| Learning effort | Users will not read a manual. | The interface must be learnable by exploration, with short helper text. |

### 2.2 Device Usage

| Area | Assumption | Design implication |
|---|---|---|
| Primary device | Students use smartphones; faculty use laptops and occasionally phones. | Design mobile-first and ensure the layout scales to desktop. |
| Connectivity | Campus Wi-Fi can be slow or unstable; students may use mobile data. | Keep pages light, show loading feedback and avoid heavy images. |
| Context of use | Short sessions of 1 to 3 minutes between classes, often while walking or standing in a queue. | Minimise steps. Make primary actions reachable with one thumb. |

### 2.3 Domain Knowledge

| Area | Assumption | Design implication |
|---|---|---|
| Library vocabulary | Users understand "book", "author" and "reserve", but may not know terms such as "call number", "ISBN" or "interlibrary loan". | Use plain language and explain library-specific terms. |
| Library rules | Users do not know loan periods, holding times or fines. | Show rules at the moment they matter (for example, under the Reserve button). |
| Process knowledge | Users know a book must be collected after reservation, but not where or by when. | Display the pickup location and deadline clearly. |

### 2.4 Other Constraints
- Users are often under academic time pressure (assignments and exams).
- Some users have limited English proficiency, so short, clear wording is essential.
- Accessibility: text must be readable at small sizes and colour must not be the only way to convey status.

## 3. Primary Persona

### Ayesha Khan, the Busy Undergraduate

| Attribute | Detail |
|---|---|
| Age | 20 |
| Role | Undergraduate student, fifth semester, BS Computer Science |
| Location | Lives in a university hostel on campus |
| Device | Mid-range Android smartphone; laptop used only in the lab |
| Tech skill | Medium. Uses social media, online learning platforms and food-delivery apps daily. |
| Library use | Visits 2 to 3 times a week, usually before assignments and exams |

**Background:** Ayesha has limited time between classes and a tight budget, so she prefers to borrow textbooks instead of buying them. She has been frustrated by arriving at the library and finding that the book she needs is already issued.

**Goals**
- Find a required textbook quickly and check that a copy is available.
- Reserve the book from her phone so that it is waiting for her.
- Request books the library does not have, without having to visit the desk.

**Frustrations**
- Unclear availability, which leads to wasted trips.
- Slow or confusing library systems.
- Missing a pickup deadline and losing her reservation.

**Needs from the system:** speed, clear availability, short flows, mobile-friendly layout, reminders.

**Quote:** "I just want to know if the book is there before I walk to the library."

### Empathy Map: Ayesha

| Quadrant | Details |
|---|---|
| **Says** | "Is this book available right now?" / "Why is this search so slow?" / "I do not have time to stand in the queue." / "Can I reserve it from my hostel?" |
| **Thinks** | "If it is checked out, I need another option today." / "I hope the reservation is really confirmed." / "I must collect it before it is given to someone else." / "This system should work like the apps I already use." |
| **Does** | Searches by title on her phone between classes. Scans results quickly without reading every detail. Reserves the first available copy. Takes a screenshot of the confirmation. Visits the library only after receiving confirmation. |
| **Feels** | Anxious about deadlines. Irritated by unclear status. Relieved when a reservation succeeds. Discouraged when the system gives no help after a failed search. |

**Pains:** wasted trips, unclear status, hidden options.
**Gains:** certainty, saved time, a simple confirmation she can trust.

## 4. Secondary Persona

### Dr. Imran Malik, the Course Instructor

| Attribute | Detail |
|---|---|
| Age | 38 |
| Role | Assistant Professor, teaches two undergraduate courses |
| Location | Lives off campus and commutes daily |
| Device | Laptop in the office; smartphone for quick checks |
| Tech skill | Medium to high, but has little patience for slow or cluttered systems |
| Library use | A few times per semester, mainly for reference books and course materials |

**Background:** Dr. Malik recommends textbooks to his students and wants to be sure the library holds enough copies. Because he uses the system rarely, he tends to forget how it works between visits.

**Goals**
- Check whether recommended books are in the library and how many copies exist.
- Request additional titles for the course.
- Keep his contact details and notification preferences up to date.

**Frustrations**
- Features that are hard to find when used only occasionally.
- Unclear status of a request once it has been submitted.
- Too many steps for simple actions.

**Needs from the system:** visibility of rarely used functions, clear request tracking, simple settings, consistency.

**Quote:** "I only use it a few times a semester, so it has to be obvious every time."

### Empathy Map: Dr. Malik

| Quadrant | Details |
|---|---|
| **Says** | "Where do I request a book that is not in the catalogue?" / "Has my request been approved?" / "How many copies do we have?" / "I do not remember how I did this last time." |
| **Thinks** | "My students need these books before the exam." / "If the system is not clear, I will just email the librarian." / "Requests should not disappear into a void." / "My notification settings should be simple." |
| **Does** | Searches on a laptop with several tabs open. Looks for a way to request a missing book. Checks his email for updates. Contacts library staff directly when the system fails him. |
| **Feels** | Impatient with extra clicks. Confident with familiar tasks, but uncertain with rare ones. Satisfied when he gets immediate confirmation and a status he can track. |

**Pains:** hidden rare functions, no visible status, repeated learning.
**Gains:** transparency, control and a feeling that his request is being handled.

## 5. Comparison of the Two Personas

| Aspect | Ayesha (primary) | Dr. Malik (secondary) |
|---|---|---|
| Main device | Smartphone | Laptop |
| Frequency of use | High | Low |
| Most important task | Search and reserve | Request a missing book |
| Key need | Speed and certainty | Visibility and status tracking |
| Biggest risk | Wasted trips and missed deadlines | Forgetting how rare functions work |

## 6. Design Implications
1. Design primarily for mobile and make sure the same screens work on a laptop.
2. Make availability immediately visible, with colour and text (link to friction point F1 in Week 4).
3. Promote rare but important actions, such as requesting a book, so that infrequent users can find them (F4).
4. Show clear status and deadlines after every transaction (F3, F6).
5. Keep settings simple and combined into one place (F7, F8).
6. Use plain language and short helper text throughout.

## 7. Next Step
The assumptions and personas in this report will be tested in Week 6 through a participatory design session with real users.
