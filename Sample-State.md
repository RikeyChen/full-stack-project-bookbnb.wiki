```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "awesomeemail@email.com",
        firstName: "Bob",
        lastName: "Builder"
      }
    },
    listings: {
      1: {
        id: 1,
        userId: 1,
        name: "Best spot in the bay!",
        description: "Cozy home in the sunset district of San Francisco.",
        price: 79,
        numBedrooms: 4,
        maxGuests: 5,
        numBeds: 4,
        numBathrooms: 2.5,
        kitchen: true,
        heating: true,
        wifi: true,
        pets: false,
        parking: false,
        tv: true,
        streetAddress: "1234 5th Street",
        city: "San Francisco",
        zipCode: "90041",
        lat: 37.775785,
        lng: -122.445979
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        spotId: 1,
        body: "Best place ever!",
        rating: 5,
        createdAt: "2018-12-05"
      }
    },
    bookings: {
      1: {
        id: 1,
        userId: 1,
        spotId: 1,
        checkInDate: 2018-12-05,
        checkOutDate: 2018-12-10,
        numGuests: 4
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    bookingsForm: ["Start date is required"]
    bookingsForm: ["End date is required"]
  },
  session: { currentUserId: 1 }
}
```