# EventHive Database

This is my database design for EventHive, an event booking system. Organizers
create events and people book tickets for them. One booking can have more than
one ticket. If a booking is cancelled, its seats go back to the event, but the
booking stays in the history. The project is only the PostgreSQL database
(no backend).

## Tables

- **users**: every account, with name, unique email, hashed password and a role.
  The role is `attendee` by default, or `organizer`.
- **events**: each event has a title, category, date and time, location, total
  seats, available seats, ticket price and the organizer who runs it.
- **bookings**: each booking has the event, the user who booked, number of
  tickets, total price and a status (`confirmed` or `cancelled`).

All three tables have a primary key called `id` and `created_at` / `updated_at`
timestamps.

## Relationships

- One user can organize many events, and each event has one organizer
  (1:N and N:1). The foreign key is `events.organizer_id`.
- One user can make many bookings, and each booking belongs to one user
  (1:N and N:1). The foreign key is `bookings.attendee_id`.
- One event can receive many bookings, and each booking is for one event
  (1:N and N:1). The foreign key is `bookings.event_id`.

Users and events also have a many-to-many (M:N) relationship, because a user can
attend many events and an event can have many attendees. This is handled by the
`bookings` table, which sits between them. The organizer relationship is separate.

The ERD is submitted as a separate link.

## Rules I used in the design

- `total_seats` must be above 0, and `available_seats` must stay between 0 and `total_seats`.
- `price` cannot be negative and has two decimal places. It can be 0 for free events.
- A booking has at least 1 ticket. A user can book the same event more than once.
- `total_price` is saved when the booking is made, so a later price change does not affect old bookings.
- Cancelled bookings are not counted in ticket sales or revenue.
- An organizer cannot book their own event.
- `updated_at` changes automatically whenever a row is updated.

## Queries

`queries.sql` has the four reports in order: booking history, events with no
booking history, available tech events, and ticket sales and revenue.