## `users`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email     `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

  - index on email, unique: true
  - index on session_token, unique: true
  - users can have many spots (ie. users can be hosts so they can have spots)
  - users can have many bookings(trips)


---
<br><br>

## `spots`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id   `      | string    | not null, indexed, unique
`description`     | text      | not null
`num_bedrooms `   | integer   | not null
`max_guests   `   | integer   | not null
`num_beds     `   | integer   | not null
`num_bathrooms `  | float     | not null
`kitchen       `  | boolean   | not null, default: false
`heating       `  | boolean   | not null, default: false
`wifi          `  | boolean   | not null, default: false
`pets         `   | boolean   | not null, default: false
`parking       `  | boolean   | not null, default: false
`tv            `  | boolean   | not null, default: false
`street_address`  | string    | not null
`city	         `  | string    | not null
`zip_code	     `  | string    | not null
`lat	     `      | decimal   | not null
`lng	     `      | decimal   | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

  - index on user_id, unique: true
  - a spot belongs_to a host
  - a spot has many bookings
  - has unavailable_dates through bookings
  - has an average_rating through reviews

---
<br><br>

## `reviews`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id   `      | integer   | not null, indexed, unique
`spot_id    `     | integer   | not null, indexed
`body         `   | text      | not null
`rating       `   | integer   | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

- index on user_id, unique: true
- index on spot_id
- belongs to a spot
- belongs to a user(guest/renter)
- timestamps show how long ago the review was posted

<br><br>

## `bookings`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`user_id   `      | integer   | not null, indexed, unique
`spot_id    `     | integer   | not null, indexed
`cost         `   | integer   | not null
`start_date`      | date      | not null
`end_date`        | date      | not null
`num_guests`      | date      | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---
 - belongs to a spot
 - belongs to a user
 - num_guests can't be more than spots.max_guests

<br><br>

# Potential/Bonus Features
<p> This section is for schema-related changes that may arise from bonus features/ideas that Airbnb has but is not required on the MVPs. These may be implemented after the core MVP features have been added.</p>
- users can have many liked spots