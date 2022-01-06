# `HTML`
* `GET` `/` StaticPagesController#root

# `API Endpoints`
## `users`
* `GET` `/api/users/:id` - returns user's information
* `POST` `/api/users` - creates new user account

## `session`
* `POST` `/api/session` - login
* `DELETE` `/api/session` - logout

## `products`
* `GET` `/api/products` - returns list of products
* `GET` `/api/products/:id` - returns single product
* `GET` `/api/products/search` - returns products based on search criteria

## `departments`
* `GET` `/api/departments` - returns list of departments
* `GET` `/api/departments/:id` - returns single department
* `GET` `/api/departments/search` - returns products based on department

## `reviews`
* `GET` `/api/reviews` - returns list of reviews for an product
* `POST` `/api/reviews/:id` - creates new review
* `PATCH` `/api/reviews/:id` - edits review
* `DELETE` `/api/reviews/:id` - deletes (current logged in user's) review

## `cart_items`
* `GET` `/api/cart_items` - returns (logged in user's) cart items
* `POST` `/api/cart_items/:id` - add/edit quantity of (logged in user's) cart item
* `DELETE` `/api/cart_items/:id` - remove (logged in user's) cart item