# Backend Routes

## HTML
  * `GET  / StaticPagesController#root`

## API Endpoints

### `Users`
  * `POST /api/users` - Sign Up

### `Session`
  * `POST /api/session` - Log In
  * `DELETE /api/session` - Log Out

### `Products`
  * `GET /api/products` - returns all products
  * `GET /api/products/:id` - returns a product

### `Reviews`
  * `GET /api/products/:product_id/reviews` - returns all reviews
  * `POST /api/products/:product_id/reviews/new` - new review form
  * `GET /api/products/:product_id/reviews/:id` - returns a review
  * `PATCH /api/products/:product_id/reviews/:id/edit` - edit a review
  * `DELETE /api/products/:product_id/reviews/:id` - delete a review

### `Brand`
  * `GET /api/brands/:brand_id` - returns all  products listed under this brand