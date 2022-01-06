```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: 'albertoyoungdev@gmail.com',
        name: 'Alberto Young'
      }
      2: {
        id: 2,
        email: 'johndoe@gmail.com',
        name: 'John Doe'
      },
      3: {
        id: 3,
        email: 'jamesbond007@gmail.com',
        name: 'James Bond'
      }
    },
    products: {
      1: {
        id: 1,
        name: 'xbox one',
        description: '256gb series s model',
        price: 259.99
      }
      2: {
        id: 2,
        title: 'hydro flask',
        description: '16 oz skinny bottle',
        price: 29.99
      }
      3: {
        id: 3,
        title: 'blue bell adult dog food',
        description: '40lb bag',
        price: 59.99
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        productId: 2,
        headline: 'best water bottle on the market',
        body: 'Keeps my water cold for days',
        rating: 5,
        createdAt: October 1, 2021
      },
      2: {
        id: 2,
        userId: 1,
        productId: 3,
        headline: 'Made my dog sick',
        body: 'Will never buy this product again',
        rating: 1,
        createdAt: October 21, 2021
      }
    },
    cartItems: { 
      1: { 
        id: 1,
        productId: 1,
        userId: 1,
        quantity: 1
      },
      2: { 
        id: 2,
        productId: 1,
        userId: 2,
        quantity: 1
      }
    }
  },
  ui: {
    filters: {
      query: 'dog',
      department: 'pet supplies'
    }
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signup: ["Invalid username/password combination"]
    reviewSubmit: ["Invalid review"],
  },
  session: { 
    id: 1 
  }
}
```