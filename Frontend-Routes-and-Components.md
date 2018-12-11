### Main Components/Hierarchy:
- `Root`
  - `App`
    - `NavBar`
    - `Root`
    - `Footer`

### Routes and Rendered Components:
- `/`
  - `Home`

- `/login`
  - `SessionForm`

- `/signup`
  - `CreateUserForm`

- `/listings`
  - `ListingsIndex`
    - `ListingsIndexItem`

- `/listings/:listingId`
  - `ListingShow`
    - `ListingShowDetail`
    - `CreateBookingForm`
    - `ListingReviewForm`
    - `Map`

### Optional/Bonus Routes:
These routes/components are optional and can be added after all MVP items are satsified.
- `/listings/create`
  - `CreateListingForm`

- `/listings/:listingId/edit`
  - `EditListingForm`

- `/bookings`
  - `BookingsIndex`
    - `BookingsIndexItem`
      - `BookingEditForm`