# Backend Routes

## HTML

* `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`

* `GET /api/users` - display users
* `GET /api/users/:id` - show user
* `POST /api/users` - create user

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

* `POST /api/reservations` - create reservation
* `PATCH /api/reservations/:id` - edit reservation
* `DELETE /api/reservations/:id` - delete reservation

### `reviews`

* `POST /api/reviews` - create review
* `PATCH /api/reviews/:id` - edit review
* `DELETE /api/reviews/:id` - delete review