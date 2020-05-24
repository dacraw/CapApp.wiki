# Postgres Database Schema

### users

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| username | string | indexed, unique, not null |
| pw_digest | string | not null |
| session_token | string | indexed, unique, not null
| contact info | text | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `username, unique: true`
* index on `session_token, unique: true`

### portfolios

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, indexed, not null, unique |
| total_value | float | not null |
| cash_available | float | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `user_id, unique: true`
* `user_id` references `users`

### settings

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, indexed, not null, unique |
| div_reinvest | boolean | not null |
| two_factor_auth | boolean | not null |
| theme | string | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `user_id, unique: true`
* `user_id` references `users`

### stocks

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| symbol | string | indexed, unique, not null |
| pps (price per share) | float | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `symbol`

### user_stocks

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| user_id | integer | foreign key, indexed, not null |
| stock_id | integer | foreign key, indexed, not null |
| num_shares | float | not null |
| stock_value | float | not null |
| watchlist | boolean | not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `[:user_id, :stock_id], unique: true`
* `user_id` references `users`
* `stock_id` references `stocks`

### banks

| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| name | string | not null, unique |
| website_auth | string | not null, unique |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `name, unique: true`

### user_banks
| column name | data type | details |
| ---- | ---- | -    |
| id | integer | primary key, not null |
| bank_id | integer | foreign key, indexed, not null |
| user_id | integer | foreign_key, indexed, not null |
| created_at | datetime | not null|
| updated_at | datetime | not null |

* index on `[:user_id, :bank_id], unique: true`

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