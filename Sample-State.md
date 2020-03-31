```
{
  entities: {
    users: {
      1: {
        id: 1,
        email: "user1@robinhood.com",
        tradeIds: [1,2]
      },
      2: {
        id: 2,
        email: "user2@robinhood.com",
        tradeIds: [3,4]
      },
      3: {
        id: 3,
        email: "user3@robinhood.com",
        tradeIds: [5,6]
      }
    },
    stocks: {
      1: {
        id: 1,
        display_name: "Apple",
        ticker_name: "AAPL"       
      },
      2: {
        id: 2,
        display_name: "PayPal",
        ticker_name: "PYPL"  
      },
    },
    trades: {
      1: {
        id: 1,
        user_id: 3,
        stock_id: 1,
        quantity: 2,
        price: 10.00,
        total: 20.00,
      },
      2: {
        id: 2,
        user_id: 2,
        stock_id: 2,
        quantity: 5,
        price: 20.00,
        total: 100.00,
      },
    },
    watches: {
      1: {
        id: 1,
        stockId: 1,
        userId: 2,
      },
      2: {
        id: 2,
        stockId: 2,
        userId: 2,
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Unable to log in with provided credentials."],
    buyForm: ["Not Enough Buying Power"],
    sellForm: ["Not Enough Shares"],
  },
  session: { currentUserId: 2 }
} 