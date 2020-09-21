## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Sign Up Page
* `GET /api/users/:id` - User Show Page

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `business`
* `GET api/businesses` - Returns all relevant businesses (filtered by search)
* `GET /api/businesses/:id` - Returns a business page
* `POST /api/businesses/` - Creates a business page
* `PATCH /api/businesses/:id` - Edits a business page

### `reviews`
* `GET /api/businesses/:business_id/reviews` - Returns all the review associated with a business
* `POST /api/businesses/:business_id/reviews` - Post a review for a business
* `PATCH /api/reviews/:review_id` - Edit a review for a business
* `DELETE /api/reviews/:review_id` - Delete a review for a business