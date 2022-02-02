![](https://cdn.discordapp.com/attachments/834283703039033359/938232852221411348/splittabilldbschema.JPG)

# Users
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| email         | string        | not null, unique  | 
| username      | string(50)    | not null, unique  |
| hashedPassword | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

# Friends
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id       | integer       | not null, foreign key  | 
| friend_id     | integer       | not null, foreign key  |
| balance       | numeric(10,2) | default=0 |
| created_at	| datetime	| not null  |
| updated_at	| datetime	| not null  |

* `user_id` references `users` table
* `friend_id` references `users` table

# Bills
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| owner_id      | integer       | not null, foreign key  | 
| total_amount  | numeric(10,2) | not null  |
| description   | string        | not null  |
| deadline	| datetime	|           |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `owner_id` references `users` table

# Expenses
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| payer_id       | integer       | not null, foreign key  | 
| bill_id        | integer       | not null, foreign key  | 
| initial_charge | numeric(10,2) | not null  | 
| amount_due    | numeric(10,2)  | not null  |
| settled       | boolean       | default=False  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `payer_id` references `users` table
* `bill_id` references `bills` table

# Comments
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| user_id        | integer      | not null, foreign key  | 
| bill_id        | integer      | not null, foreign key  | 
| message        | string       | not null  |
| created_at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `user_id` references `users` table
* `bill_id` references `bills` table

# TransactionRecords
| Column Name   | Data Type     | Details |
| ------------- | ------------- | ------------- |
| id            | integer       | not null, primary key  | 
| payer_id      | integer       | not null, foreign key  | 
| recipient_id  | integer       | not null, foreign key  | 
| expense_id    | integer       | not null, foreign key  | 
| created-at	| datetime	| not null  |
| updated-at	| datetime	| not null  |

* `payer_id` references `users` table
* `recipient_id` references `users` table
* `expense_id` references `expenses` table


