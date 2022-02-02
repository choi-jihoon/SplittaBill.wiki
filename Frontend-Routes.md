# User-facing routes

### `/`

* Splash page for logged out user
* Displays log in and sign up buttons
* Redirect to `/dashboard` if user session exists


### `/dashboard`

* Redirect to `/` if user session does not exist
* Left sidebar with
  * Logout button
  * User info
    * Current balance
  * Add Friend
* Navigation top/center for different tabs
  * Transaction history, friends, bills/expenses

### `/transaction-history`
* List of transaction records related to session user's bills/expenses

### `/friends`
* List of friends and balances

### `/friends/:friendId`
* List of expenses related to specific friend (navigate by clicking on friend from /friends)

### `/bills-and-expenses`
* List of bills/expenses related to session user
  * Clicking on a bill/expense will open up details about bill/expense, including comments



