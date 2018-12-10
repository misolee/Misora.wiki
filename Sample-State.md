# Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "miso@gmail.com",
        firstName: "Miso",
        lastName: "Lee",
        birthDate: "Aug/1/1991"
      }
    },
    products: {
      1: {
        id: 1,
        name: "Tatouage Couture Liquid Matte Lip Stain",
        color: [
          "Rouge Tatouage - vibrant pink red",
          "Crazy Tangerine - electric orange",
          "Rose Ink - bright pink"
        ],
        size: ".20 oz / 6 mL",
        price: 37.00,
        type: "Lip",
        brandId: 1,
        whatItIs: "A lightweight lip stain with a revolutionary...",
        whatItDoes: "This formula gives lips matte tattoo-like...",
        whatElseYouNeedToKnow: "This product is an Allure Best of Beauty award winner.",
        howToUse: [
          "Use the tip of the applicator to line the lips as you would with a pencil.",
          "Turn it on its side and brush Tatauage onto your lips."
        ],
        ingredients: "Water, Dimethicone, Octyldodecanol, Isododecane, Butylene Glycol, Alcohol.",
        imageUrl: "sephora.com/img"
      }
    },
    basketsItems: {
      1: {
        id: 1,
        productId: 1,
        quantity: 3
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        title: "Good",
        body: "I recommend this product",
        rating: 5
      }
    },
    brands: {
      1: {
        id: 1,
        name: "YVES SAINT LAURENT"
      }
    }
  },
  ui: {
    loading: true/false
  },
  session: {
    currentUser : {
      id: 1,
      email: "miso@gmail.com",
      firstName: "Miso",
      lastName: "Lee",
      birthDate: "Aug/1/1991"
    },
    basketItemsId: [1, 2]
  },
  errors: {
    signIn: ["invalid username or password"]
  }
}
```