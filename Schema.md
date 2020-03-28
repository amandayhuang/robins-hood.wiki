# Schema

users
id
email
password_digest
session_token
created_at
updated_at

stocks
id
display_name
ticker_name
created_at
updated_at

trades
id
user_id
stock_id
type (buy or sell)
quantity
price
total
created_at
updated_at

stock_prices
id
stock_id
price
start_date
end_date
created_at
updated_at
