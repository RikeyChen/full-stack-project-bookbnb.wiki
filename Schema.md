## `users`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`email     `      | string    | not null, indexed, unique
`first_name     ` | string    | not null
`last_name      ` | string    | not null
`email     `      | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

  - index on email, unique: true
  - index on session_token, unique: true
  - users can have many listings (ie. users can be hosts)
  - users can have many bookings(trips)


---
<br><br>

## `listings`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name   `         | string    | not null
`host_id   `      | string    | not null, indexed
`description`     | text      | not null
`price        `   | integer   | not null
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
`city	         `  | string    | not null, indexed
`zip_code	     `  | string    | not null, indexed
`country	     `  | string    | not null, indexed
`lat	     `      | decimal   | not null
`lng	     `      | decimal   | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

  - index on user_id, unique: true
  - index on city, zip_code, country
  - a listing belongs_to a host
  - a listing has many bookings
  - has unavailable_dates through bookings
  - has an average_rating through reviews

---
<br><br>

## `reviews`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`author_id   `    | integer   | not null, indexed
`listing_id `     | integer   | not null, indexed
`body         `   | text      | not null
`rating       `   | integer   | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---

- index on author_id
- index on listing_id
- belongs to a listing
- belongs to an author(guest)
- timestamps show how long ago the review was posted

<br><br>

## `bookings`
 Column Name      | Data type | Details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`guest_id   `     | integer   | not null, indexed, unique
`listing_id    `  | integer   | not null, indexed
`checkin_date`    | date      | not null
`checkout_date`   | date      | not null
`num_guests`      | date      | not null
`created_at   `   | string    | not null
`updated_at   `   | string    | not null

---
 - belongs to a listing
 - belongs to a guest
 - num_guests can't be more than spots.max_guests

<br><br>

# Potential/Bonus Features
<p> This section is for schema-related changes that may arise from bonus features/ideas that Airbnb has but is not required on the MVPs. These may be implemented after the core MVP features have been added.</p>
- users can have many liked spots