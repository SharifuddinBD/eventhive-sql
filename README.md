# EventHive Event Booking System

## Project Overview
EventHive is a PostgreSQL database project for an event booking platform.  
It stores users, events and bookings, and answers practical questions such as which events have never been booked, which tech events still have seats, and how much each popular event has earned.
 
The project shows relational design (primary keys, foreign keys, constraints) together with the four core SQL query types: joins, existence checks, filtering and grouping. There is no backend, only the database and the SQL reports.
 
---
 
## Design Considerations
- The database has three tables: users, events and bookings.
- One organizer can run many events, and each event belongs to one organizer.
- One user can book the same event more than once, and one event can have many attendees.
- Roles and booking statuses use ENUM types, so only the allowed values (attendee or organizer, confirmed or cancelled) can be saved.
- A booking keeps its total price as it was at the time of booking. A later change to the event's ticket price does not change old bookings.
- The number of available seats always stays between zero and the total seats.
- A new event starts with all seats available.
- Cancelling a booking gives its seats back, and the booking stays in the history.
- An organizer cannot book their own event.
- Passwords are stored as hashes, never as plain text.
- Every table has `created_at` and `updated_at` timestamps that fill in automatically, and `updated_at` refreshes whenever a row changes.
- SQL keywords are written in UPPERCASE and every table has a short alias to keep the queries readable.
 
---

## Database Tables

### Users Table
Stores the people who use EventHive.

Attributes:
- id (Primary Key, auto-generated)
- name (required)
- email (Unique, required)
- password (required, hashed)
- role (attendee or organizer, default attendee)
- created_at, updated_at

---

### Events Table
Stores the events that organizers create.

Attributes:
- id (Primary Key, auto-generated)
- title (required, not unique because different events can share a title)
- description (required)
- category (required)
- date (required, date and time of the event)
- location (required)
- total_seats (greater than 0)
- available_seats (between 0 and total_seats)
- price (0 or more, two decimal places)
- organizer_id (Foreign Key referencing Users)
- created_at, updated_at

---

### Bookings Table
Stores every time a user books tickets for an event. It links users and events.

Attributes:
- id (Primary Key, auto-generated)
- event_id (Foreign Key referencing Events)
- attendee_id (Foreign Key referencing Users)
- tickets_booked (at least 1)
- total_price (0 or more, fixed at booking time)
- status (confirmed or cancelled, default confirmed)
- created_at, updated_at

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events | 1:N | N:1 | A user (organizer) can run zero or more events. Each event has one organizer. |
| User → Bookings | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events | M:N | M:N | A user can attend many events and an event can have many attendees. The bookings table sits in the middle and holds the extra data such as tickets, total price and status. |

---

