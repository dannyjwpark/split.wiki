# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users/:id` '- returns a single user's information (bills, transactions, comments, friends) 
+ `POST /api/isers` '- create a new user account'

### `session`
+ `POST /` - 'user login'
+ `DELETE /` - 'user logout'

### `friends`
+ `POST /` - 'add a new friend'
+ `DELETE /` - 'deletes a friend'

### `comments`
+ `POST /` - 'creates a comment'
+ `DELETE /` - 'deletes a comment'

### `bills`
+ `GET /` - 'return all bills'
+ `GET /` - 'returns a specific bill's details'
+ `POST /` - 'creates a bill'
+ `PATCH /` - 'edits a bill'
+ `DELETE /` - 'deletes a bill'


