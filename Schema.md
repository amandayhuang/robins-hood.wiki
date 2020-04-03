### `users`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | not null, primary key |
| email | string | not null, unique, indexed |
| first_name | string |  |
| last_name | string |  |
| password_digest | string | not null |
| session_token | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `stocks`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| display_name | string | not null |
| ticker_name | string | not null, unique, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `trades`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | not null, primary key |
| user_id | integer | not null, foreign key, indexed |
| stock_id| integer | not null, foreign key, indexed |
| type (buy or sell) | string | not null |
| quantity | integer | not null |
| price | float | not null |
| total | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `stock_prices`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | primary key |
| stock_id | integer | foreign key, indexed |
| price | float | not null |
| start_date | datetime | not null |
| end_date | datetime | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `funds`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | not null, primary key |
| type (in, out) | string | not null
| amount | float | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |

### `balance_changes` 
sum represents a user's available cash
| column_name | type | constraints | 
| ------ | ------- | ------- |
| id | integer | not null, primary key |
| balanceable_id (funds or trades) | integer | not null, foreign key, indexed |
| balanceable_type (funds or trades) | string | not null |
| amount | float | not null |
| created_at | datetime | not null |
| updated_at | datetime  | not null |

### `watches`
| column_name | type | constraints |
| ------ | ------- | ------- |
| id | integer | not null, primary key |
| stock_id | integer | not null, foreign key |
| user_id | integer | not null, foreign key |
| deleted | boolean | not null, default false |
| created_at | datetime | not null |
| updated_at | datetime | not null |



