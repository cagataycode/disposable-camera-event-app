# Progress

## Where things stand (2026-12-08)

Step 1, requirements v1, is in progress. The draft is `requirements-v1.md` at the
project root. `flow.md` is the earlier draft; the parts that are out of date are marked.

- Functional: 5 actions (create event, QR code, join, take photos, deliver photos after
  the event).
- Business rules: 5 (all inputs filled, photos hidden until the end, at most 12 members,
  27 shots per member, photos only within the event's time).
- Data: event, user and photo. Under review one thing at a time, photo first.
- Non-functional: empty.
- No v1 / later lists in the draft yet.

## Next action

Answer the photo questions below, then the user questions, then the event questions.

## Decisions log

| Date | Decision | Reason given |
|---|---|---|
| 2026-12-08 | Every member gets 27 shots, whatever the event size. | Not given yet. |
| 2026-12-08 | An event has at most 12 members, and the organizer is one of them. | Not given yet (see open question 11). |
| 2026-12-08 | One event has at most 324 photos; one photo belongs to exactly one event (one-to-many). | Follows from 12 members × 27 shots. |
| 2026-12-08 | "User" and "member" both mean an organizer or an attendee. | Not given yet. |
| 2026-12-08 | A person who scans the code of a full event can't join and sees an error saying the event is full. | Not given yet. |
| 2026-12-08 | Two people sharing one phone count as one member. | No reason to care; depends on what the 12-member limit is for. |
| 2026-12-08 | A photo records who took it by the user's uuid, not the username. | The uuid identifies exactly one user; the username can be looked up through it. |
| 2026-12-08 | A photo's time is when it arrives at the server, not the phone's time. | Its only use is the end-of-event check. Not written yet: why arrival time is the better trade-off for that check. |
| 2026-12-08 | A photo is accepted only between the event's start and end time. | Not given yet. |

## Later list (not in v1)

- Recognising a person who re-joins an event.
- Metadata inside the image file (location, camera time).
- Removing a member and passing their remaining shots on. To confirm: the answer to
  "is granted ever different from 27?" was "no".

## Open questions (for the user to decide)

### Photo

1. Photo details are planned "in the event table". A row holds one value per column, and
   one event has up to 324 photos. How many sets of photo details would that row hold?
2. `takenAt`: the Data line says "moment the user takes the photo", but the decision is
   arrival time. The business rule checks `takenAt`, while the check only needs the
   event's start and end. Is `takenAt` still needed? If so, does the name fit an
   arrival time?
3. A photo taken at 21:59 arrives at 22:03, after a 22:00 end. Is it rejected? Does the
   shot count as used?
4. The Drive link is one per event but stored on every photo. Does it describe a photo
   or an event? The delivery step also needs writing without naming a tool: after the
   event ends, what can a member do with the photos?

### User

5. "Number of photos granted" is always 27 if removing members isn't in v1. What does
   storing it per user add?
6. "Number of photos taken" can be counted from the stored photos. If both are stored,
   what happens when they disagree?
7. Each user stores one event id. Can a user ever be in a second event?
8. The Data section says "attendee's username", but "user" now covers organizers too.

### Event

9. The event stores the organizer's uuid and username. If the organizer is a user, the
   username is stored twice. Does the event need it?
10. 12 and 27 are the same for every event. What does storing them on each event add?

### Scope and rules

11. Why 12 members? (This decides whether a shared phone matters.)
12. The `flow.md` user rules (unique uuid, one event at a time, time conflicts between
    events): v1 or later?
13. Without recognition, a member who closes the tab and opens the link again looks like
    a new member. Is that acceptable in v1?
14. The full-event rule is written, but the action (rejecting the join, showing the
    error) isn't in Functional.
15. Non-functional is empty. It comes from numbers: how many, how fast, how long, who
    can see what.
16. Which other disposable camera behaviours does v1 copy? Facts are in
    `docs/research-disposable-cameras.md`.
