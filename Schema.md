# **Database Schema**
***
### `users`
***

|     Column Name | Data type |                   Details |
|----------------:|----------:|--------------------------:|
|             `id`|   integer |     not null, primary key |
|       `username`|    string | not null, unique, indexed |
|          `email`|    string | not null, unique, indexed |
|`password_digest`| string    | not null                  |
|`session_token`  | string    | not null, unique, indexed |
|`created_at`     | datetime  | not null                  |
|`updated_at`     | datetime  | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* `user` has_many `server_memberships`
* `user` has_many `servers` through `server_memberships`
* `user` has_many `friendships`
* `user` has_many `friends` through `friendships`
* `user` has_many `servers` (`admin_id`)
* `user` has_many `direct_chats` through `friendships`
* `user` has_many `channels` (`admin_id`)
### `servers`
***
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
|`id`         | integer   | not null, unique, primary key  |
|`name`       | string    | not null, unique, indexed      |
|`admin_id`   | integer   | not null, indexed, foreign key |
|`created_at` | datetime  | not null                       |
|`updated_at` | datetime  | not null                       |


* index on `name`
* index on `admin_id`
* `admin_id` references `users`
* `server` has_many `server_memberships`


### `channels`
***

| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
|`id`         | integer   | not null, unique, primary key |
|`name`       | string    | not null, unique, indexed     |
|`admin_id`   | integer   | not null, foreign key         |
|`server_id`  | integer   | not null, foreign key         |
|`created_at` | datetime  | not null                      |
|`updated_at` | datetime  | not null                      |

* index on `name`
* `admin_id` references `users`
* `server_id` references `servers`
***
### `server_memberships`
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
|`id`         | integer   | not null, unique, primary key |
|`server_id`  | integer   | not null, foreign key, indexed|
|`user_id`    | integer   | not null, foreign key, indexed|
|`created_at` | datetime  | not null                      |
|`updated_at  | datetime  | not null                      |
* index on `user_id`
* index on `server_id`
* `user_id` references `users`
* `server_id` references `servers`
### `friendships`
***
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
|`id               | integer   | not null, unique, primary key |
|`first_friend_id` | integer   | not null, foreign key, indexed|
|`second_friend_id`| integer   | not null, foreign key, indexed|
|`accepted`        | boolean   | default: false                |
|`created_at`      | datetime  | not null                      |
|`updated_at`      | datetime  | not null                      |
* `first_friend_id` references `users`
* `second_friend_id` references `users`
* `friendship` has_one `direct_chat`

### `direct_chats`
***
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
|`id`           | integer   | not null, unique, primary key  |
|`friendship_id`| integer   | not null, foreign key, indexed |
|`created_at`   | datetime  | not null                       |
|`updated_at`   | datetime  | not null                       |
* `friendship_id` references `friendships`
* index on `friendship_id`
