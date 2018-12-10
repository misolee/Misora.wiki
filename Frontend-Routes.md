* `Root`
  * `App`
    * `NavBar`
      * `/`
        * `Home`
      * `/login`
        * `SessionForm`
      * `/signup`
        * `SessionForm`
      * `/users/:userId`
        * `Profile`
      * `/baskets/:basketId`
        * `BasketIndex`
          * `BasketIndexItem`
          
    * `Main`
      * `/products`
        * `ProductsIndex`
          * `ProductsIndexItem`
      * `/product/:productId`
        * `ProductShow`
          * `ReviewsIndex`
            * `ReviewsIndexItem`
      * `/product/:productId/reviews/new`
        * `ReviewForm`

    * `Footer`