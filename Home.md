Java Data Models

**User**
id : long
name : string
accounts : List<CurrencyAccount>

**CurrencyAccount**
id : long
currency : Currency

**Currency**
id : long
name : String

DB Data Models

**User:**
- id (long, private key)
- name (varchar)

**CurrencyAccount:**
- id (long, private key)
- user_id (long, foreign_key)
- currency_type_id (long, foreign key)
- balance (long)

**Currency:**
- id (long, primary key)
- currency_type (varchar)


REST API
User:
|POST|/users|Add new user|{
|GET|/users/{id}|Get user|
|PUT|/users/{id}|Update user|
|DELETE|/users/{id}|Delete user|
Account:
|POST|/users/{id}/accounts|Add new user account|
|GET|/users/{id}/accounts/{a_id}|Get user|
|PUT|/users/{id}/accounts/{a_id}|Update user|
|DELETE|/users/{id}/accounts/{a_id}|Delete user|
Currency:
|POST|/currencies|Add new currency|
|GET|/currencies/{id}|Get currency|
|PUT|/currencies/{id}|Update currency|
|DELETE|/currencies/{id}|Delete |
Operations:
|POST|/operations/transfer|{fromUser:u1_id, toUser:u2_id, amount:money_amount, currency:currency_id}