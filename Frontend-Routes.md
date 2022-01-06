## Components Always Rendered (Header):
* `<Root />`
  * `<App />`
    * `<Nav />`
      * `<NavLinks />`
      * `<SearchBar />`
      * `<Cart />`

## Frontend Routes
* `/`
  * `Splash` `(FeaturedProductsIndex)`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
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