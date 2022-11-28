```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: jeffreycheng,
        email: jeffreych6@gmail.com
      },
      2: {
        id: 2,
        username: jordancheng,
        email: jordancheng7@gmail.com
      },
    },
    listings: {
      1: {
        id: 1,
        author_id: 1,
        title: "Cottage with Pond Views",
        description: "1 bedroom, 1.5 baths, and a covered porch complete with waterfront views"
      },
      2: {
        id: 2,
        author_id: 1,
        title: "Architectural Wonder in the Woods",
        description: "Enjoy a weekend or a few days eco-friendly retreat in an architectural, geometric masterpiece"
      },
    },
    reservations: {
      1: {
        id: 1,
        guest_id: 2,
        listing_id: 1,
        starting_date: 2023-05-04,
        ending_date: 2023-05-07
      },
    },
    reviews: {
      1: {
        id: 1,
        guest_id: 2,
        listing_id: 1,
        rating: 5,
        review: "Jeffrey was excellent to work with and very responsive. Beautiful and unique house!"
      },
    },
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: { currentUserId: 2 },
}
```