```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
        }
    },
    reviews: {
        reviewId: {
            reviewData,
        }
    },

    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
    }
}
```
