# Database Schema
# users

| column name 	| data type| details    |
| ------------- |:-------------:| -----:|
| id     	    | integer| not null, primary key |
| username      | string | not null, indexed, unique|
| email 	    | string | not null, indexed, unique|
| is_tasker 	    | blooean |not null|
| password_digest|string|not null|
| session_token	 |string|not null, indexed, unique|
| created_at	 |datetime|not nul|
| updated_at	 |datetime|not null|

## category
| column name 	| data type| details    |
| ------------- |:-------------:| -----:|
| id     	    | integer| not null, primary key |
| category 	    | string |not null,unique|

| created_at	 |datetime|not nul|
| updated_at	 |datetime|not null|


## tasks
| column name 	| data type| details    |
| ------------- |:-------------:| -----:|
| id     	    | integer| not null, primary key |
| tasker_id      | integer | not null, indexed, unique|
| category_id 	    | integer | not null, indexed, unique|
| location 	    | string |not null|
| when           |date|not null|
| what           |string|not null|
| created_at	 |datetime|not nul|
| updated_at	 |datetime|not null|
