# Postgres Database Schema


## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |       
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `servers`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `server_name`        | string    | not null                       |
| `owner_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `owner_id` references `users`
+ index on `owner_id`

## `membership (user-server joins table)`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `user_id`            | integer   | not null, indexed, foreign key |
| `server_id`          | integer   | not null, indexed, foreign key |

+ `user_id` references `users`
+ `server_id` references `servers`
+ index on `[user_id, server_id]`
  
## `channels`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `channel_name`    | string    | not null                       |
| `server_id`       | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `server_id` references `servers`  
+ index on `server_id, unique: true`

## `messages`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null|
| `channel_id`      | integer   | not null, indexed, foreign key |
| `author_id`       | integer   | not null, indexed, foreign key |               
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `channel_id` references `channels`
+ `author_id` references `users`    
+ index on `channel_id, unique: true`
+ index on `author_id, unique: true`
