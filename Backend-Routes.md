## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - Displays the user's dashboard
- `POST /api/users` - Signs the user up
### `session`
- `POST /api/session` - Login user
- `DELETE /api/session` - Logout user
### `portfolios`
- `GET api/portfolios/user_id` - Fetches user owned stocks
- `POST api/portfolios/user_id/st
### `stocks`
- `GET api/stocks` - display all stocks symbols
### `user_stocks`
- `GET api/users/:id/user_stocks` - display all of a user's stocks
- `POST api/users/:id/user_stocks` - purchase a stock
- `DELETE api/users/:id/user_stocks/:stock_symbol` - COMPLETELY sell or trade a stock
- `PATCH api/users/:id/user_stocks/:stock_symbol` - PARTIALLY sell or trade a stock
### `watched_stocks`
- `GET api/watched_stocks/:user_id` - display a user's watchlist
- `PATCH api/watched_stocks/:user_id` - update a user's watchlist 
### `user_messages`
- `GET api/users/:id/messages` - retrieve user's messages
- `DELETE api/users/:id/messages/:message_id` - delete a user's message