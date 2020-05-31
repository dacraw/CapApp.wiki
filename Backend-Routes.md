## HTML
- `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
- `GET /api/users/:id` - Displays the user's dashboard
- `POST /api/users` - Signs the user up
### `session`
- `POST /api/session` - Login user
- `DELETE /api/session` - Logout user
### `stocks`
- `GET api/stocks` - display all stocks symbols
### `user_stocks`
- `GET api/users/:id/user_stocks` - display all of a user's stocks
- `POST api/users/:id/user_stocks` - purchase a stock
- `DELETE api/users/:id/user_stocks/:stock_symbol` - COMPLETELY sell or trade a stock
- `PATCH api/users/:id/user_stocks/:stock_symbol` - PARTIALLY sell or trade a stock
### `watchlists`
note: user must be logged in for the following
- `GET api/watchlists` - display all watchlists 
- `POST api/watchlists` - create a new watchlist 
- `GET api/watchlists/:id` - show the selected watchlist 
- `DELETE api/watchlists/:id` - delete a watchlist (only if user is the author)
- `PATCH api/watchlists/:id` - update a watchlist (only if user is the author)
### `user_messages`
- `GET api/users/:id/messages` - retrieve user's messages
- `DELETE api/users/:id/messages/:message_id` - delete a user's message