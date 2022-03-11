### users

| **Column Name** | **Data Type** | **Details**             |
|-----------------|---------------|-------------------------|
| `id`              | integer       | primary key, not null   |
| `username`        | string        | unique, index, not null |
| `email`           | string        | unique, not null        |
| `password_digest` | string        | not null                |
| `session_token`   | string        | unique, index, not null |
| `created_at`      | datetime      | not null                |
| `updated_at`      | datetime      | not null                |

- `email`, `username`, and `session_token` have unique constraint
- `password` minimum length of 8

### servers

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `owner_id`      | integer       | foreign key, index, not null |
| `server_name`   | string        | index, not null              |
| `public`        | boolean       | not null                     |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `owner_id` and `server_name` indexed
- `owner_id` references `users`

### channels

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `channel_name   | string        | not null                     |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `channel_name` has a not null constraint
- `server_id` references `servers`

### messages 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `sender_id`     | integer       | foreign key, index, not null |
| `parent_message_id`     | integer       | index, foreign key         |
| `body`          | text          | not null                     |
| `channel_id`    | integer       | foreign key, not null        |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `sender_id` references `users`
- `channel_id` references `channels`
- `parent_message_id` references `messages`

### direct messages 

| **Column Name** | **Data Type** | **Details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | primary key, not null |
| `user_id`       | integer       | index, not null       |
| `body`          | text          | not null              |
| `dm_id`         | integer       | foreign key, not null |
| `parent_dm_id`  | integer       | index, foreign key    |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- `dm_id` references `conversations`

### friendships 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `user_id`       | integer       | foreign key, index, not null |
| `freind_id`     | integer       | foreign key, index, not null |
| `status`        | integer       | not null                     |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `status` indicates incoming, outgoing, and friends
- `user_id` and `freind_id` references `users`

### server memberships 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `user_id`       | integer       | foreign key, index, not null |
| `server_id`     | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `user_id` references `users`
- `server_id` references `servers`

### conversation memberships 

| **Column Name**   | **Data Type** | **Details**                  |
|-------------------|---------------|------------------------------|
| `id`              | integer       | primary key, not null        |
| `user_id`         | integer       | foreign key, index, not null |
| `conversation_id` | integer       | foreign key, index, not null |
| `created_at`      | datetime      | not null                     |
| `updated_at`      | datetime      | not null                     |

- `user_id` references `users`
- `conversation_id` references `conversations`

### conversations 

| **Column Name** | **Data Type** | **Details**                  |
|-----------------|---------------|------------------------------|
| `id`            | integer       | primary key, not null        |
| `owner_id`      | integer       | foreign key, index, not null |
| `created_at`    | datetime      | not null                     |
| `updated_at`    | datetime      | not null                     |

- `owner_id` references `users`


