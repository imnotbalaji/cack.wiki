#### `users`

| Column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`              	| bigint    	| not null, primary key     	|
| `username`        	| string    	| not null, indexed, unique 	|
| `email`          	| string    	| not null, indexed, unique 	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|

* `has_many :channels`
* `has_many :direct_messages through: direct_messages_join_table`

#### `direct_messages`

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| bigint    	| not null, primary key 	|

* `has_many :members through: direct_messages_join_table`
* `has_many :messages`

#### `direct_messages_join_table`

| column name 	| data type 	| details                                               	|
|-------------	|-----------	|-------------------------------------------------------	|
| id          	| bigint    	| not null, primary key                                 	|
| dm_id       	| bigint    	| not null, indexed, foreign_key: {to: direct_messages} 	|
| member_id   	| bigint    	| not null, indexed, foreign_key: {to: users}           	|

#### `messages`

| column name 	| data type 	| details                                               	|
|-------------	|-----------	|-------------------------------------------------------	|
| id          	| bigint    	| not null, primary key                                 	|
| dm_id       	| bigint    	| not null, indexed, foreign_key: {to: direct_messages} 	|
| author_id   	| bigint    	| not null, indexed, foreign_key: {to: users}           	|
| message     	| text      	| not null                                              	|
|             	|           	|                                                       	|
