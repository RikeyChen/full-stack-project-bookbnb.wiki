## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up
- `GET /api/users/:id` - receive user profile with info on bookings (optional/bonus)

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `listings`
- `GET /api/listings` - receive all relevant listings
- `GET /api/listings/:id` - receive specified listing
- `POST /api/listings` - creates a listing (optional/bonus)
- `PATCH /api/listings/:id` - edit a listing (optional/bonus)
- `DELETE /api/listings/:id` - remove a listing (optional/bonus)

### `bookings`
- `POST /api/listings/:listing_id/bookings` - book a listing
- `PATCH /api/bookings/:id` - edit a booking (optional/bonus)
- `DELETE /api/bookings/:id` - cancel a booking (optional/bonus)

### `reviews`
- `GET /api/listings/:listing_id/reviews` - receive all reviews for a listing
- `POST /api/listings/:listing_id/reviews` - create a review for a listing
- `PATCH /api/listings/:listing_id/reviews/:review_id` - edit a review (optional/bonus)
- `DELETE /api/listings/:listing_id/reviews/:review_id` - delete a review (optional/bonus)