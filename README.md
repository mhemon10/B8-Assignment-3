
# B8A3 - EventHive Database Design & SQL Queries

## Project Overview

EventHive is an event management and ticket booking system. This assignment focuses on designing a relational database using PostgreSQL and generating reports using SQL queries.

## Database Tables

### 1. Users
Stores information about attendees and organizers.

- id (Primary Key)
- name
- email (Unique)
- password
- role
- created_at
- updated_at

### 2. Events
Stores information about events created by organizers.

- id (Primary Key)
- title
- description
- category
- date
- location
- total_seats
- available_seats
- price
- organizer_id (Foreign Key)
- created_at
- updated_at

### 3. Bookings
Stores ticket booking information.

- id (Primary Key)
- event_id (Foreign Key)
- attendee_id (Foreign Key)
- tickets_booked
- total_price
- status
- created_at
- updated_at

## Table Relationships

- Users to Events: One-to-Many (1:N)
- Users to Bookings: One-to-Many (1:N)
- Events to Bookings: One-to-Many (1:N)
- Users to Events through Bookings: Many-to-Many (M:N)

## SQL Queries

| Query | Description |
|-------|-------------|
| Query 1 | Booking History |
| Query 2 | Events with No Booking History |
| Query 3 | Available Tech Events |
| Query 4 | Ticket Sales and Revenue |

## SQL Concepts Used

- INNER JOIN
- NOT EXISTS
- WHERE
- AND
- GROUP BY
- HAVING
- COUNT
- SUM
- ORDER BY



## Entity Relationship Diagram (ERD)

[ERD Link](https://drawsql.app/teams/mh-emon/diagrams/eventhive)

## Viva Video

[Viva Video](PASTE_VIVA_VIDEO_LINK_HERE)

## Conclusion

This assignment helped me understand relational database design using PostgreSQL. I learned how to define primary keys, foreign keys, and constraints to maintain data integrity.

By writing and testing SQL queries, I gained practical experience with joins, filtering, grouping, and aggregate functions. I also learned how to analyze booking history, event availability, ticket sales, and revenue in the EventHive system.
