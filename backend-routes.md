## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `listings`
- `POST /api/listings` - creates a listing
- `GET /api/listings` - receive all relevant listings
- `GET /api/listings/:id` - receive specified listing
- `PATCH /api/listings/:id` - edit a listing
- `DELETE /api/listings/:id` - remove a listing

### `bookings`
- `GET /api/bookings` - receive all bookings for user
- `POST /api/listings/:listing_id/bookings` - book a listing
- `PATCH /api/bookings/:id` - edit a booking
- `DELETE /api/bookings/:id` - cancel a booking

### `reviews`
- `GET /api/listings/:listing_id/reviews` - receive all reviews for a listing
- `POST /api/listings/:listing_id/reviews` - create a review for a listing
- `PATCH /api/listings/:listing_id/reviews/:review_id` - edit a review
- `DELETE /api/listings/:listing_id/reviews/:review_id` - delete a review