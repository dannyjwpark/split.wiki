# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/` '- returns a single user's information (bills, transactions, comments, friends) 
+ `POST /api/` '- create a new user account'

### `session`
+ `POST /api/` - 'user login'
+ `DELETE /api/` - 'user logout'

### `friends`
+ `POST /api/` - 'add a new friend'
+ `DELETE /api/` - 'deletes a friend'

### `comments`
+ `POST /api/` - 'creates a comment'
+ `DELETE /api/` - 'deletes a comment'

### `bills`
+ `GET /api/` - 'return all bills'
+ `GET /api/` - 'returns a specific bill's details'
+ `POST /api/` - 'creates a bill'
+ `PATCH /api/` - 'edits a bill'
+ `DELETE /api/` - 'deletes a bill'


