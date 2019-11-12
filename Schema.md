# **Database Schema**
***
### **users**
***

|     Column Name | Data type |                   Details |
|----------------:|----------:|--------------------------:|
|              id |   integer |     not null, primary key |
|        username |    string | not null, unique, indexed |
|           email |    string | not null, unique, indexed |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* user has many server_memberships

### **servers**
***
| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, unique, primary key  |
| name        | string    | not null, unique, indexed      |
| admin_id    | integer   | not null, indexed, foreign key |

* index on name
* index on admin_id
* admin_id references users
* server has many server_memberships


### **channels**
***

| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, unique, primary key |
| name        | string    | not null, unique, indexed     |
| admin_id    | integer   | not null, foreign key         |
| server_id   | integer   | not null, foreign key         |

* index on name
* admin_id references users
* server_id references servers
***
### **server_memberships**
| Column Name | Data Type | Details                       |
|-------------|-----------|-------------------------------|
| id          | integer   | not null, unique, primary key |
| server_id   | integer   | not null, foreign key, indexed|
| user_id     | integer   | not null, foreign key, indexed|


### **friendships**
***
| Column Name      | Data Type | Details                        |
|------------------|-----------|--------------------------------|
| id               | integer   | not null, unique, primary key  |
| first_friend_id  | integer   | not null, foreign key, indexed |
| second_friend_id | integer   | not null, foreign key, indexed 
| accepted         | boolean   | default: false

* first_friend_id references users
* second_friend_id references users
* has one direct_chat

### **direct_chats**
***
| Column Name   | Data Type | Details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, unique, primary key  |
| friendship_id | integer   | not null, foreign key, indexed |

* friendship_id references friendships
* index on friendship_id
