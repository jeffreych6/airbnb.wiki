# Backend Routes

## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `listings`

* `GET /api/listings` - display listings
* `GET /api/listings/:id` - show listing
* `POST /api/listings` - create listing
* `PATCH /api/listings/:id` - edit listing
* `DELETE /api/listings/:id` - delete listing

### `reservations`

* `GET /api/reservations/:id` - view reservation
* `POST /api/reservations` - create reservation
* `PATCH /api/reservations/:id` - edit reservation
* `DELETE /api/reservations/:id` - delete reservation

### `reviews`

* `GET /api/reviews` - display reviews
* `POST /api/reviews` - create review
* `PATCH /api/reviews/:id` - edit review
* `DELETE /api/reviews/:id` - delete review