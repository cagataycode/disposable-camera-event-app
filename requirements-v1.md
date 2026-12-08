# Requirements

## Functional Requirements

**actions the system performs**

- organizer can create an event
- submitting an event to create should generate a QR on success, it should be shareable.
- when a QR scanned, it should find the relevant event and prompt attendee to type a username.
- if a user part of an event, they can take pictures for that event.
- after the event, system should upload the images to a google drive file and share the link with everyone

## Non-Functional Requirements

**measurable properties of the whole system, rather than actions**

## Business Rules

**conditions the stored data must always satisfy.**

- in order to create an event, all input must be filled.
- photos must be hidden until the end of the event.
- an event can have maximum of 12 members (1 organizer + 11 attendees)
- each member in an event has 27 shots they can take.
- system should check event's start and end time, each photo's `takenAt` should land between the event's time.

## Data

**what must be stored, and which thing each piece describes.**

- backend stores event information
  :
  - uuid for the organizer
  - username for organizer
  - name of the event
  - number of people (fixed, 12)
  - pictures per attendee (fixed, 27)
  - start and end date-time

- backend stores user information after they join an event by scanning a qr and submit their username
  :
  - uuid for the user
  - attendee's username
  - id of the event they joined
  - number of photos granted,
  - number of photos taken ((granted - taken) should show the amount of photos they can still take)

- system needs to store the photos in file system
  :
  - each photo needs
    - event id
    - takenBy -> uuid of the user
    - takenAt -> moment the user takes the photo
    - url to image
    - url to the gd link that the picture is belong to
