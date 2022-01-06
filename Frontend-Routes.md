## Components Always Rendered (Header):
* `Root`
  * `App`
    * `NavBar`
      * `<Sub NavBar>`
      * `<User Auth>`
      * `Cart`
    * `Main`
## Not Logged In ?
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/`
  * `Splash` `FeaturedProducts`
* `/products`
  * `ProductsIndex`
* `/products/:id`
  * `ProductShow`

## If Logged In ?
* `/`
  * `Splash` `FeaturedProducts`
* `/products`
  * `ProductsIndex`
* `/products/:id`
  * `ProductShow`
* `/reviews/new`
  * `ReviewForm`
* `/reviews/:id`
  * `ReviewShow`
* `/reviews/:id/edit`
  * `ReviewEditForm`
* `/cart`
  * `CartIndex`
  * `CartIndexItem`
* `/orders`
  * `OrderIndex`
* `/orders/:id`
  * `OrdersShow`