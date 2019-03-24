# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
## `users`
* `GET /api/users/:id` - user profiles
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

## `spots`
* `GET /api/spots` - return spots (filtered by `data`/`params`)
* `GET /api/spots/:id` - return spot
* `POST /api/spots` - create a spot listing
* `PATCH /api/spots/:id` - edit a spot listing
* `DELETE /api/spots/:id` - remove a spot listing

## `bookings`
* `GET /api/bookings` - return bookings (filtered by `current_user`/`spot_id`)
* `POST /api/spots/:id/bookings` - create a booking for a spot
* `PATCH /api/bookings/id` - edit a booking
* `DELETE /api/bookings/:id` - cancel a booking

## `reviews`
* `GET /api/reviews` - return reviews (filtered by `spot_id`)
* `POST /api/spots/:id/reviews` - create a review for a spot
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

## `messages`
* `GET /api/messages` - return messages (filtered by `data`/`params`)
* `POST /api/messages` - create a message