> **[Claude, 2026-12-08]** `requirements-v1.md` is the current version. Notes marked [Claude] show where this file is out of date.

# user types

1. organizer
   organizes the event
2. attendee
   attends the organized events

> **[Claude]** Decided 2026-12-08: "user" and "member" both mean an organizer or an attendee.

# user rules

0. each user has a unique uuid. two attendees with the same username are different people.
1. organizer can host one event at the same time.
2. attendee can attend one event at the same time.
3. attendee cannot be an organizer if they are conflicting with the current event times.
4. organizer cannot be an attendee if they are conflicting with the current event times.

# event rules

1. every event has a start and finish date
2. every event has certain amount of capacity for attendees
3. every event has certain amount of storage that we can store photos
4. photos will be hidden until the end of the event.

# Flow

1. organizer opens the app
2. clicks to create event
3. organizer is prompted to select event details
   :
   - "what's the name for the event?" (text field)
   - "who is organizing it?" (for organizer's username, text field)
   - "how many attendees are expected?" (number)
   - "how many pictures per attendee can take" (number 27 | 12 | 6)
   - "when does the event starts/ends" (date and time)

   > **[Claude]** Out of date: v1 fixes 12 members per event (organizer included) and 27 shots per member, so the questions about expected attendees and pictures per attendee no longer apply.

4. organizer clicks submit and app shows them a QR code that they can share with attendees.
5. attendees join the the event via QR code, pick a username and they can take photos from the event app.
6. at the end of the event, these photos will be uploaded to a google drive file, sharing the link with the organizer and the attendees.

# Capacity and Storage

## Event Specs

1. number of users in an event = 12
2. number of shots = 27
3. organizer is one of the 12.

> **[Claude]** Decided 2026-12-08:
>
> - Every member gets 27 shots; "photos granted" is never different from 27. So removing a member, and passing their remaining shots to the next person, are not in v1.
> - Recognising a person who re-joins: later list.
> - Two people sharing one phone count as one member; that's fine.

_what happens under the hood?_

- a photo is a file, sequence of bytes.
- database table holds rows of values: numbers ,text, dates.
- database grows by the size of every photo
- every backup will copy every photo
- everytime is photo shown to user, the database server spends time reading and sending those bytes instead of answering queries.
- bytes should go to a file store: a folder on server's disk.

# questions

**Say an organizer creates Saturday's event on Monday. On Tuesday, can they create an event for Sunday? Does an event that hasn't started yet count as going on?**

they can, event starts when the start date comes. they cannot create another event on those days conflicting with the current event times.

**Is it a date only, or a date and a time?**

date and time

**Does it apply to the organizer too?**

yes, absolutely.

**For rule 2: what must always be true about the number of attendees and the capacity? What happens to someone who scans the code when that condition would break?**

if an event reached the maximum capacity, it should simply reject the users trying to join via QR code. if maximum capacity reached, and the storage isn't enough, we should upgrade their storage under the hood, so they don't lose any data at the end of the event.

**Rule 3 is new. Step 3 asks for pictures per attendee, but rule 3 talks about storage per event. Is that the same limit written twice, or two different limits? Is storage counted in photos or in megabytes?**

pictures per attendee is a number, storage per event is in MB. attendees pictures' counted by photos, in storage it's counted in MB.

**When the same person scans a QR code next week, the app has no idea which uuid belongs to the person holding the phone.**

QR and anything regarding joining the event expires after the event ends. so after the event, no one can access to the event app's camera and it's features except the google drive links.

**Also: can attendees join before the event starts, or only between start and finish? Your answer decides what rule 2 means for attendees.**

they can join, but they can have access whenever the event starts.

**Step 3 doesn't ask for storage. Where does the MB number come from?**

we will store the information on database. which will be discussed later.

---

### A. What kind of number is each one? For capacity, shots per attendee and MB, decide whether each is:

- chosen by someone (who, and when?)
- measured by the system as photos arrive
- calculated from other numbers
  1.

#### Step 3 asks for two of them and not the third. Does that match your answers?

### B. Can storage actually run out? If capacity and shots per attendee are both fixed, what is the largest number of photos one event can ever hold? To turn that into MB, one more value is needed. What is it, and does your app control it, or does the phone? To check, take three photos of different scenes on your phone and compare their file sizes.

### C. Your auto-upgrade rule. If the storage limit is always raised when it's reached, what does it stop from happening? Apply your non-functional test: remove the MB limit. Does the system behave any differently? Then decide whether it is a business rule or a non-functional figure (volume or cost).

### D. Where are the bytes, and when? Step 6 uploads the photos to Google Drive when the event ends.

- Between a shot and the end of the event, is the photo on the phone or on your server?
- If the attendee closes the browser or the battery dies, what happens to their shots?
- After the upload, does your copy stay? For how long?
- Whose Drive account's space does the upload use?

### E. Capacity, using the per-functionality check. When an 11th person scans the code for a full 10-person event, what must the database already have stored so the app can say no? Ask the same for an attendee trying a 13th shot when the limit is 12. Two more things to decide: does the organizer count toward capacity, and does a shot that failed to upload count as used?
