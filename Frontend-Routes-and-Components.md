## Frontend Routes
+ `/`
  + `Splash`
+ `/login`
  + `LoginForm`
+ `/signup`
  + `SignupForm`
+ `/users/:userId`
  + `BillComponent`
  + `BillIndex`
    + `BillIndexItem`
  + `FriendComponent`
  + `FriendIndex`
    + `FriendIndexItem`
+ `/users/:userId/friends/:id`
  + `FriendIndex`
    + `FriendIndexItem`
  + `BillIndex`
    + `BillIndexItem`
+ `/bills/new`
  + `BillCreateForm`- "Add an expense" popup through modal component
+ `/bills/bills/:billId/edit`
  + `BillEditForm`
