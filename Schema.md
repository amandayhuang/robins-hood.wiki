### `users`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| email | string | unique, indexed |
| password_digest | string | |
| session_token | string | unique, indexed
| created_at | datetime |
| updated_at | datetime |

### `stocks`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| display_name | string | |
| ticker_name | string | unique, indexed |
| created_at | datetime 
| updated_at | datetime

### `trades`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| user_id | integer | foreign key, indexed |
| stock_id| integer | foreign key, indexed |
| type (buy or sell) | string
| quantity | integer
| price | float
| total | float
| created_at | datetime
| updated_at | datetime

### `stock_prices`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| stock_id | integer | foreign key, indexed |
| price | float |
| start_date | datetime
| end_date | datetime
| created_at | datetime
| updated_at | datetime

### `funds`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| type (in, out) | string
| amount | float
| created_at | datetime
| updated_at | datetime

### `balance_change` (sum represents a user's available cash)
| column_name | type | constraints | 
| ------ | ------- | ------- |
| id | integer | primary key |
| balanceable_id (funds or trades) | integer | foreign key, indexed |
| balanceable_type (funds or trades) | string
| amount | float
| created_at | datetime
| updated_at | datetime