## HTML
→ `GET /StaticPagesController#root`

## API
### `users`
→ `GET /api/users/:id` retrieve user information

→ `POST /api/users` create a new user

### `session`
→ `POST /api/session/` create new session

→ `DELETE /api/session/` destroy session


### `stocks`
→ `GET /api/stocks` retrieve all stocks

→ `GET /api/stocks/:id` return a stock


### `trades`
→ `POST /api/stocks/:id/trades` buy or sell a stock


### `watches`
→ `POST /api/stocks/:id/watches` watch a stock

→ `DELETE /api/stocks/:id/watches` unwatch a stock

### `balance_changes`
→ `GET /api/balance-changes` get balance changes

→ `POST /api/balance-changes` add a balance change