```
{
  entities: {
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
        user_id: 1,
        stock_id: 1,
        quantity: 2,
        price: 10.00
      },
      2: {
        id: 2,
        user_id: 1,
        stock_id: 2,
        quantity: 5,
        price: 20.00
      },
    },
    watches: {
      1: {
        id: 3,
        stockId: 1,
        userId: 1,
      },
      2: {
        id: 4,
        stockId: 2,
        userId: 1,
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
  session: { 
    id: 1,
    first_name: amanda,
    last_name: huang,
    email: amanda@robinhood.com,
    tradeIds: [1,2],
    watchIds: [3,4],
    cash_balance: 100.00
  }
} 