## HTML

* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - Sign Up Page
* `GET /api/users/:userId` - User Show Page

### `session`
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `business`
* `GET api/business` - Returns all relevant businesses (filtered by search)
* `GET /api/business/:id` - Returns a business page
* `POST /api/business/` - Creates a business page
* `PATCH /api/business/:id` - Edits a business page

### `reviews`
* `POST /api/business/:business_id/review` - Post a review for a business
* `PATCH /api/business/:business_id/update` - Edit a review for a business
* `DELETE /api/business/:business_id/:review_id` - Delete a review for a business