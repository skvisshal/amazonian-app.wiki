# `HTML`
* `GET` `/` StaticPagesController#root

# `API Endpoints`
## `users`
* `GET` `/api/users/:id` - return an user profile page
* `POST` `/api/users` - create an user - sign up

## `session`
* `POST` `/api/session` - create a session - log in
* `DELETE` `/api/session` - end session - log out

## `products`
* `GET` `/api/products` - return all products
* `GET` `/api/products/:id` - return product show page

## `departments`
* `GET` `/api/departments` - return all departments
* `GET` `/api/departments/:id` - return department show page

## `reviews`
* `GET` `/api/reviews` - return all review for a product
* `POST` `/api/reviews/:id` - create a review for that product
* `PATCH` `/api/reviews/:id` - edit review for that product
* `DELETE` `/api/reviews/:id` - delete the review

## `cart_items`
* `GET` `/api/cart_items` - return all items in cart
* `POST` `/api/cart_items/:id` - add an item to the cart
* `PATCH` `/api/cart_items/:id` - update quantity of that item in the cart
* `DELETE` `/api/cart_items/:id` - remove an item from the cart

## `orders`
* `GET` `/api/orders` - return all orders
* `POST` `/api/orders/:id` - add a new order to user