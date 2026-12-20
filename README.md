# EventHive — Event & Ticket Booking Database

## Project Overview
EventHive is a PostgreSQL database project for an event management and ticket booking platform.  
It stores users (attendees and organizers), events, and bookings, and answers practical reporting questions such as full booking history, which events have never been booked, which upcoming tech events still have available seats, and how much revenue popular events have earned.

The project demonstrates relational database design (primary keys, foreign keys, constraints, and cardinality) together with four core SQL reporting techniques: joins, existence checks, filtering, and grouped aggregation.

---

## Design Considerations
- The database consists of three tables: `users`, `events`, and `bookings`.
- Both `attendee` and `organizer` roles can book tickets, but an organizer can only book tickets for events organized by someone else.
- A user can book the same event more than once, and an event can be booked by many users (M:N attendance modeled through `bookings`).
- Roles (`attendee`, `organizer`) and booking statuses (`confirmed`, `cancelled`) use `CHECK` constraints so valid values are enforced at the database level.
- Different events are allowed to share the same `title` (identified uniquely by `id`).
- `total_seats` must be positive, and `available_seats` starts equal to `total_seats` and always stays between `0` and `total_seats`.
- `price` and `total_price` use `NUMERIC(10, 2)` and cannot be negative. Each booking stores `total_price` at the time of booking so later event price updates do not change past booking totals.
- Cancelling a booking restores seats to `available_seats` while keeping the cancelled row in booking history; cancelled bookings are excluded from ticket sales and revenue.
- Passwords are stored as hashes, never in plain text.
- Every table has an auto-generated `id` primary key and automatic `created_at` and `updated_at` timestamps (`updated_at` is refreshed whenever a row changes).

---

## Database Tables

### Users Table (`users`)
Stores all registered accounts (both attendees and organizers).

Attributes:
- `id` — Primary Key, auto-generated (`INT GENERATED ALWAYS AS IDENTITY`)
- `name` — Required (`VARCHAR(255)`)
- `email` — Required, Unique (`VARCHAR(255)`)
- `password` — Required, hashed (`VARCHAR(255)`)
- `role` — Required, `attendee` or `organizer`, default `attendee` (`VARCHAR(20)`)
- `created_at`, `updated_at` — Auto timestamps (`TIMESTAMPTZ`)

---

### Events Table (`events`)
Stores events created and managed by organizers.

Attributes:
- `id` — Primary Key, auto-generated (`INT GENERATED ALWAYS AS IDENTITY`)
- `title` — Required, duplicates allowed (`VARCHAR(255)`)
- `description` — Required (`TEXT`)
- `category` — Required (`VARCHAR(100)`)
- `date` — Required, event start date and time (`TIMESTAMPTZ`)
- `location` — Required (`VARCHAR(255)`)
- `total_seats` — Required, greater than 0 (`INT`)
- `available_seats` — Required, between 0 and `total_seats` inclusive (`INT`)
- `price` — Required, 0 or more, two decimal places (`NUMERIC(10, 2)`)
- `organizer_id` — Foreign Key referencing `users(id)`, required (`INT`)
- `created_at`, `updated_at` — Auto timestamps (`TIMESTAMPTZ`)

---

### Bookings Table (`bookings`)
Stores every ticket booking made by a user for an event, linking `users` and `events`.

Attributes:
- `id` — Primary Key, auto-generated (`INT GENERATED ALWAYS AS IDENTITY`)
- `event_id` — Foreign Key referencing `events(id)`, required (`INT`)
- `attendee_id` — Foreign Key referencing `users(id)`, required (`INT`)
- `tickets_booked` — Required, at least 1 (`INT`)
- `total_price` — Required, 0 or more, two decimal places, fixed at booking time (`NUMERIC(10, 2)`)
- `status` — Required, `confirmed` or `cancelled`, default `confirmed` (`VARCHAR(20)`)
- `created_at`, `updated_at` — Auto timestamps (`TIMESTAMPTZ`)

---

## Table Relationships

| Relationship | Forward | Reverse | Meaning |
|---|:---:|:---:|---|
| User → Events (organizes) | 1:N | N:1 | An organizer can run zero or more events. Each event belongs to one organizer. |
| User → Bookings (makes) | 1:N | N:1 | A user can make zero or more bookings. Each booking belongs to one user. |
| Event → Bookings (receives) | 1:N | N:1 | An event can receive zero or more bookings. Each booking is for one event. |
| Users ↔ Events (attendance) | M:N | M:N | A user can attend many events and an event can have many attendees. This M:N relationship is resolved through the `bookings` table (`attendee_id` and `event_id`), separate from the organizer relationship. |

---

## ERD
[EventHive Database ERD](https://viewer.diagrams.net/?tags=%7B%7D&lightbox=1&viewer-ui=modern&highlight=0000ff&edit=_blank&layers=1&nav=1&title=eventhive-erd.drawio&dark=auto#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1P6CPWNY2O-5cGTtVvhKpJDuRsy2sa4ht%26export%3Ddownload)

---

## queries.sql Explanation

All four PostgreSQL queries are written in `queries.sql` in order and labeled `-- Query 1` through `-- Query 4`.

---

### Query 1: Booking History (`INNER JOIN`)
**Requirement:**  
Return the booking ID, attendee's name, event ID, event title, ticket quantity, original booking total, and status for every booking (including cancelled ones), ordered by booking ID ascending.

**Explanation:**  
`bookings` is joined to `users` on `u.id = b.attendee_id` and to `events` on `e.id = b.event_id` using `INNER JOIN`. Because both foreign keys are required, every booking matches one attendee and one event. No status filter is applied so cancelled bookings remain in the history, and `ORDER BY b.id ASC` sorts from lowest to highest booking ID.

---

### Query 2: Events with No Booking History (`NOT EXISTS`)
**Requirement:**  
Find events that have never received a booking (including events whose only bookings were cancelled), ordered by event ID ascending.

**Explanation:**  
For each event in `events`, the correlated subquery inside `NOT EXISTS` checks whether any row in `bookings` references `e.id`. If even a single booking exists (confirmed or cancelled), the event is excluded. Only events with zero rows in `bookings` are returned, sorted by `e.id ASC`.

---

### Query 3: Available Tech Events (`WHERE`, `AND`, `ORDER BY`)
**Requirement:**  
Find `tech` events that have at least one available seat and start on or after `2027-02-01 09:00:00+06`, sorted by start time ascending and then event ID ascending.

**Explanation:**  
Three conditions are combined with `AND` in `WHERE`: `e.category = 'tech'`, `e.available_seats > 0`, and `e.date >= TIMESTAMPTZ '2027-02-01 09:00:00+06'` (inclusive of the exact cutoff time). Results are ordered by `e.date ASC, e.id ASC`.

---

### Query 4: Ticket Sales and Revenue (`WHERE`, `GROUP BY`, `HAVING`, `COUNT`, `SUM`)
**Requirement:**  
Report only events with more than two confirmed bookings, showing event ID, title, confirmed booking count, total tickets sold, and revenue from confirmed bookings, keeping events with duplicate titles separate, ordered by highest revenue first and smaller event ID on ties.

**Explanation:**  
`WHERE b.status = 'confirmed'` filters out cancelled bookings before grouping. `GROUP BY e.id, e.title` groups rows per event ID so two events sharing the same title stay separate. `COUNT(b.id)` counts confirmed bookings, `SUM(b.tickets_booked)` sums seats sold, and `SUM(b.total_price)` sums original booking totals. `HAVING COUNT(b.id) > 2` keeps only events with more than two confirmed bookings, and `ORDER BY revenue DESC, e.id ASC` sorts by revenue descending with event ID as tie-breaker.

---

## Key Features
- Normalized three-table schema (`users`, `events`, `bookings`) with primary keys, foreign keys, and `CHECK` constraints
- Separate modeling of event organization (`1:N`) and event attendance (`M:N` via `bookings`)
- Booking price snapshot preserved at booking time
- SQL reports using `INNER JOIN`, `NOT EXISTS`, `WHERE`/`AND`, `GROUP BY`, `HAVING`, `COUNT`, and `SUM`
- Verified in PostgreSQL against the sample dataset (5 users, 7 events, 15 bookings)

---

## Viva Video
[EventHive Viva Video](https://drive.google.com/drive/folders/1Apqyb-KfdiI23GsSv0T9n_8bcoTwa7gT?usp=sharing)

---

## Conclusion
EventHive models a practical event and ticket booking platform in PostgreSQL with three related tables, database-level integrity rules, and four reporting queries covering joins, existence checks, filtering, and grouped revenue aggregation.
