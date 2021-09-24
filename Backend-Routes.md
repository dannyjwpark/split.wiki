# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` '- returns a single user's information (bills, transactions, comments, friends) 
+ `POST /api/users` '- create a new user account'

### `session`
+ `POST /api/session` - 'user login'
+ `DELETE /api/session` - 'user logout'
+ `GET /api/session`

### `friends`
+ `POST /api/friends/:id` - 'add a new friend'
+ `DELETE /api/friends/:id` - 'deletes a friend'

### `comments`
+ `POST /api/comments` - 'creates a comment'
+ `DELETE /api/comments/:id` - 'deletes a comment'

### `bills`
+ `GET /api/bills ` - 'return all bills'
+ `GET /api/bills//:id ` - 'returns a specific bill's details'
+ `POST /api/bills ` - 'creates a bill'
+ `PATCH /api/bills/:id ` - 'edits a bill'
+ `DELETE /api/bills/:id ` - 'deletes a bill'


