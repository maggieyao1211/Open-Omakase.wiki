# users
| column name	  | data type	| details |
| ------------- |:-------------:| -----:|
|id	          |integer	|not null, primary key|
|username	  |string	|not null, indexed, unique|
|email	          |string	|not null, indexed, unique|
|password_digest   |string	|not null|
|session_token	  |string	|not null, indexed, unique|
|created_at	  |datetime	|not null|
|updated_at	  |datetime	|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

# restaurants
| column name	  | data type	| details |
| ------------- |:-------------:| -----:|
|id	          |integer	|not null, primary key|
|name	  |string	|not null, indexed|
|price_level	          |string	|not null, indexed|
|rating   |float	|not null, indexed|
|available_times	  |string	|not null, indexed|
|available_dates	  |string	|not null, indexed|
|created_at	  |datetime	|not null|
|updated_at	  |datetime	|not null|

* index on name, unique: false
* index on price_level, unique: false
* index on rating, unique: false
* index on available_times, unique: false
* index on available_dates, unique: false

# reviews
| column name	  | data type	| details |
| ------------- |:-------------:| -----:|
|id	          |integer	|not null, primary key|
|user_id	          |integer	|not null, indexed, foreign key|
|restaurant_id	          |integer	|not null, indexed, foreign key|
|comment	  |string	|not null|
|rating	  |float	|not null|
|created_at	  |datetime	|not null|
|updated_at	  |datetime	|not null|

* index on user_id, unique: false
* index on resturant_id, unique: false

# reservations
| column name	  | data type	| details |
| ------------- |:-------------:| -----:|
|id	          |integer	|not null, primary key|
|user_id	          |integer	|not null, indexed, foreign key|
|restaurant_id	          |integer	|not null, indexed, foreign key|
|reserve_time             |datetime     |not null|
|special_notice	  |string	|        |
|created_at	  |datetime	|not null|
|updated_at	  |datetime	|not null|

* index on user_id, unique: false
* index on resturant_id, unique: false