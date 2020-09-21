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
* `GET api/businesses` - Returns all businesses
* `GET /api/businesses/:business_id` - Returns a business page
* `GET /api/businesses/search?` - Returns businesses that are relevant based on the search (the `?` marks the beginning of the query string)
* `GET /api/businesses/filters` - Returns filters available for the user to check off to narrow their search of businesses.
* `POST /api/businesses/` - Creates a business page
* `PATCH /api/businesses/:business_id` - Edits a business page

### `reviews`
* `GET /api/businesses/:business_id/reviews` - Returns all the reviews associated with a business
* `POST /api/businesses/:business_id/reviews` - Post a review for a business
* `PATCH /api/reviews/:review_id` - Edit a review for a business
* `DELETE /api/reviews/:review_id` - Delete a review for a business