#### `users`

| column name     	| data type 	| details                              	|
|-----------------	|-----------	|--------------------------------------	|
| id              	| bigint    	| not null, primary key                	|
| email           	| string    	| not null, indexed, unique, in email regex     	|
| password_digest 	| string    	| not null                             	|
| session_token   	| string    	| not null, indexed, unique            	|
| display_name    	| string    	| not null, auto_generated at creation 	|
| status          	| string    	| not null, default: active            	|
| photo_url       	| string    	| not null, auto_generated             	|
| created_at      	| datetime  	| not null                             	|
| updated_at      	| datetime  	| not null                             	|

* `has_many :dm_members
* `has_many :dms through: :dm_members source: :direct_messages

#### `direct_messages`

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| id          	| bigint    	| not null, primary key 	|

* `has_many :dm_members 
* `has_many :members, through :dm_members, source: :members



#### `dm_members` (Join Table)

| column name 	| data type 	| details                                               	|
|-------------	|-----------	|-------------------------------------------------------	|
| id          	| bigint    	| not null, primary key                                 	|
| dm_id       	| bigint    	| not null, indexed, foreign_key: {to: direct_messages} 	|
| member_id   	| bigint    	| not null, indexed, foreign_key: {to: users}           	|

* `belongs_to :direct_message
* `belongs_to :members

#### `messages`

| column name 	| data type 	| details                                               	|
|-------------	|-----------	|-------------------------------------------------------	|
| id          	| bigint    	| not null, primary key                                 	|
| message     	| text      	| not null                                              	|
| author_id   	| bigint    	| not null, indexed, foreign_key: {to: users}           	|
| thread_id   	| bigint    	| foreign_key: {to - messages} , can be null        	|
| conversation_id      	| bigint    	| not null, indexed, polymorphic: {dms, channels}	        |       
| conversation_type    	| bigint    	| not null, indexed, polymorphic: {dms, channels}	        |       


#### `channels`

| column name 	| data type 	| details                         	|
|-------------	|-----------	|---------------------------------	|
| id          	| bigint    	| not null, primary key           	|
| name        	| string    	| not null, indexed, unique: true 	|


#### `channels_join_table`

| column name 	| data type 	| details                                     	|
|-------------	|-----------	|---------------------------------------------	|
| id          	| bigint    	| not null, primary key                       	|
| channel_id  	| bigint    	| not null, indexed, foreign_key: {to_table: channels} 	|
| member_id   	| bigint    	| not null, indexed, foreign_key: {to_table: users}    	|