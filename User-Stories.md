# User Stories


### Sign up
- As an unregistered user, I want to be able to sign up for a website via the sign up link
	- When I'm on that sign up page, I would like to add my username, email, and password
		* I would like the website to log me in upon a successful completion. 
            * When I enter invalid information in the signup form, I would like the website to inform me of the validations I failed to pass 
            

### Login

 - As a registered user, I would like to be able to login via the login form.
	 - When I'm on the login page
        * I would like to enter my email and password
            * I would like the website to log me in
- As a registered user using invalid data
    * I would like the website to inform me of the validations I failed to pass and repopulate the form with valid entries except my password

### Demo User
 * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
           * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
     
 * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	 * While on any page of the site:
		 * I can log out of my account and be redirected to the homepage.
			 * So that I can easily log out to keep my information secure.


### Friending

* As a logged in user, I want to see a list of my friends on the left side bar 
  * so I know who I have as friends

* As a logged in user, I want to see a add button next to my list of friends
  * Upon clicking the add button, I want to see a form to enter my friend's email
  * Upon submission, I should be able to see my new friend in my list of friends
    * So that I can add a friend by their email address

* As a logged in user, I want to see a remove button next to my list of friends
  * Upon clicking the remove button, I want to see a form with a dropdown of all my friends and a cancel button
  * Upon clicking a friend, and submitting, I should be able to see my updated friends list with that friend removed
    * So that I can remove friends I no longer need to split bills with

### Bills

* As a logged in user, I want to see a list of my bills/expenses on my dashboard organized by what I owe and what is owed to me
  * I also want to be able to see a list of my bills/expenses according to specific friends
  * If all bills/expenses have been settled up, then I want to see a message telling me that all bills/expenses have been settled up

* As a logged in user, I want to see a add an expense button
  * Upon clicking the button, I want to see a form to enter my friends' email(s), description for the bill, amount of the bill, and date deadline along with a cancel and save button.
  * Upon submission, I should be able to see the new bill/expense on my dashboard and on the corresponding friend(s) dashboards
    * So that I can split my bills with my friends and see how much we owe each other

* As a logged in user, upon clicking on an expense, I want to see the details on that expense along with an edit expense button
  * Upon clicking on the edit expense button, I want to see a prepopulated form with the friend(s) and expense information (description, amount, deadline) with a cancel and save button
    * So that I can edit the bills/expense information that I've already made

* As a logged in user, when I hover over an expense, I want to see a delete button next to it
  * Upon clicking on the delete button, I want to see a popup confirming if I want to delete that bill/expense
    * Upon clicking OK, I should see the bill/expense removed from my dashboard and the corresponding friend(s) dashboards
      * So that I can delete the bills/expense 

* As a logged in user, I want to see a settle up button
  * Upon clicking the settle up button, I want to see a form where I can choose the payer and recipient from the list of my friends as well as the amount and date paid.
  * Upon clicking save, I want that bill/expense to update according to the amount that was settled on all dashboards and transaction histories
    * So that I can settle up my bills


### Comments

* As a logged in user, when I click on an expense
  * I want to see a list of all of the comments under the expense details.
    * So that I can see a thread of comments regarding the expense

* As a logged in user, when I click on an expense
  * I want to see an add comment button and input field below the expense details and existing comments.
    * Upon filling out the comment and clicking the "add comment" button, I want to see my comment populate at the bottom of the comment thread.
       * So that I can add my own comment to the thread.

* As a logged in user, I want to see an edit button next to comments I've created.
  * Upon clicking the edit button, I want to see a pre-populated form with the current comment that I can edit and submit,
    * Upon submitting the edit, I want to see my old comment replaced by my new comment with an indication that it has been edited.
      * So that I can make changes to my comment.

* As a logged in user, I want to see a delete button next to comments I've created.
  * Upon clicking the delete button, I want to see a popup asking for confirmation to delete,
    * Upon confirming the delete, I want to see my comment removed from the comment thread,
      * So that I can delete my comments.

### Transaction History

* As a logged in user, I want to see an all expenses tab under the dashboard tab on the left sidebar.
  * Upon clicking the all expenses tab, I want to see a list of my transaction records that are related to my expenses
    * Each transaction record should detail each payment, including the payment amount and users involved.
      * So that I can keep track of payments that have been made or need to be settled.




