# API Routes
This web app uses the following API routes.

## Friends
* A logged in user may get, add, and delete their friends. Any time a friend is added, two rows in the Friends table is created (mutual friendship).
  * `GET /api/users/:userId/friends` OR `/api/friends`
  * `POST /api/users/:userId/friends` OR `/api/friends`
  * `DELETE /api/users/:userId/friends/:friendId` OR `/api/friends/:friendId`

## Bills
* A logged in user may get, add, edit, and delete their bills.
  * `GET /api/users/:userId/bills` OR `/api/bills`
  * `POST /api/users/:userId/bills` OR `/api/bills`
    * An expense for each specific user involved in a bill is created when a bill is created.
    * Balance attribute in Friends table gets updated
  * `PUT /api/bills/:billId`
  * `DELETE /api/bills/:billId`

## Expenses
* A logged in user may get, edit(make payments toward), and delete an expense.
  * `GET /api/users/:userId/expenses` OR `/api/expenses`
  * `DELETE /api/expenses/:expenseId`

## Comments
* A logged in user may get, add, edit, and delete comments on a bill.
  * `GET /api/bills/:billId/comments`
  * `POST /api/bills/:billId/comments`
  * `PUT /api/comments/:commentId`
  * `DELETE /api/comments/:commentId`

## Transaction Records
* A logged in user may see all the transaction records related to bills they are associated with. A transaction record is created when a user pays an expense, and the corresponding expense is updated.
  * `GET /api/users/:userId/transaction-records`
  * `POST /api/transaction-records`
    * An expense's amount_due and settled attributes are updated when a transaction record is created.
    * Balance attribute in Friends table gets updated