# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns user and user's reviews(through association)
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `businesses`
* `GET /api/biz/:id` - returns business and business's reviews(through association)

### `reviews`
* `POST /api/biz/:biz_id/reviews` create new review for a business
* `DELETE /api/reviews/:review_id` delete a review
* `PATCH /api/reviews/:review_id` update a review

### `search`
* `GET /api/search` - returns businesses filtered by location and search term.