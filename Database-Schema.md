# Postgres Database Schema

### users

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| username | string | indexed, unique, not null |
| pw_digest | string | not null |
| session_token | string | indexed, unique, not null
| theme | string | not null
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

### portfolios

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, indexed, not null, unique |
| cash_available | float | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `user_id, unique: true`
* `user_id` references `users`

### stocks

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| symbol | string | indexed, unique, not null 
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `symbol`

### user_stocks

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| portfolio_id | integer | foreign key, indexed, not null |
| stock_id | integer | foreign key, indexed, not null |
| num_shares | float | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `[:portofolio_id, :stock_id], unique: true`
* `portfolio_id` references `portfolios`
* `stock_id` references `stocks`

### watchlists
| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, not null |
| title | string | not null |

* index on `user_id`
* `user_id` references `users`

### watched_stocks
| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| stock_id | integer | foreign key, not null |
| watchlist_id | integer | foreign key, not null |

* index on `watchlist_id`
* index on `stock_id`
* `watchlist_id` references `watchlists`
* `stock_id` references `stocks`

### messages
| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| content | text | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

### user_messages
| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, indexed, not null |
| message_id | integer | foreign_key, indexed, not null |
| read_status | boolean | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `[:user_id, :message_id], unique: true`
* `user_id` references `users`
* `message_id` references `messages`