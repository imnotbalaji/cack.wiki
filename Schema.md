#### `users`

| column name     	| data type 	| details                              	|
|-----------------	|-----------	|--------------------------------------	|
| `id`              	| bigint    	| not null, primary key                	|
| `email`           	| string    	| not null, indexed, unique, in email regex     	|
|`password_digest` 	| string    	| not null                             	|
| `session_token`   	| string    	| not null, indexed, unique            	|
| `display_name`    	| string    	| not null, auto_generated at creation 	|
| `user_status`          	| string    	| not null, default: active            	|
| `profile_photo_url`       	| string    	| not null, auto_generated             	|
| `created_at`      	| datetime  	| not null                             	|
| `updated_at`      	| datetime  	| not null                             	|

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `display_name, unique: true`
* `has_many :dm_members`
* `has_many :dms through: :dm_members source: :direct_message`
* `has_many :channels through: :channel_members source: :channel`

#### `direct_messages`

| column name 	| data type 	| details               	|
|-------------	|-----------	|-----------------------	|
| `id`          	| bigint    	| not null, primary key 	|
| `created_at`          	| datetime    	| not null 	|
| `updated_at`          	| bigint    	| not null|

* `has_many :dm_members` 
* `has_many :members, through :dm_members, source: :member`
* `has_many :messages, as: :conversation` (polymorphic association)

#### `dm_members` (Join Table)

| column name 	| data type 	| details                                               	|
|-------------	|-----------	|-------------------------------------------------------	|
| `id`          	| bigint    	| not null, primary key                                 	|
| `dm_id`       	| bigint    	| not null, indexed, foreign_key: {to: direct_messages} 	|
| `member_id`   	| bigint    	| not null, indexed, foreign_key: {to: users}           	|

* `dm_id` references `direct_messages`
* `member_id` references `users`
* `belongs_to :direct_message`
* `belongs_to :member`

#### `messages`

| column name       	| data type 	| details                                         	|
|-------------------	|-----------	|-------------------------------------------------	|
| `id`                	| bigint    	| not null, primary_key                           	|
| `message`           	| text      	| not null                                        	|
| `author_id`         	| bigint    	| not null, indexed, foreign_key: {to:users}      	|
| `conversation_id`   	| bigint    	| not null, indexed, polymorphic: {dms, channels} 	|
| `conversation_type` 	| string    	| not null, polymorphic: {dms, channels}          	|
| `created_at`        	| datetime  	| not null                                        	|
| `updated_at`        	| datetime  	| not null                                        	|

* `author_id` references `users`
* `belongs_to: :author, primary_key: :id, foreign_key: :author_id, class_name: :User`
* `belongs_to :conversation, polymorphic: true`

#### `channels`

| column name 	| data type 	| details                         	|
|-------------	|-----------	|---------------------------------	|
| `id`          	| bigint    	| not null, primary key           	|
| `name`        	| string    	| not null, indexed, unique: true 	|
| `created_at`        	| datetime    	| not null	|
| `updated_at`        	| datetime    	| not null|

* `has_many :messages, as: :conversation` (polymorphic association)
* `has_many :members through: :channel_members, source: :member`

#### `channel_members`(Joins Table)

| column name 	| data type 	| details                                     	|
|-------------	|-----------	|---------------------------------------------	|
| `id`          	| bigint    	| not null, primary key                       	|
| `channel_id`  	| bigint    	| not null, indexed, foreign_key: {to_table: channels} 	|
| `member_id`   	| bigint    	| not null, indexed, foreign_key: {to_table: users}    	|

* `channel_id` references `channels`
* `member_id` references `users`
* `belongs_to: :channel`
* `belongs_to: :member`