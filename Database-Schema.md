# Database Schema

## users
|**column name**  | **data type** | **details**                  |
|-----------------|---------------|------------------------------|      
|`id`             |    integer    | not null, primary key        | 
|`username`       |    string     | not null, indexed, unique    |     
|`email`          |    string     | not null, indexed, unique    |
|`phone`          |    string     |                              |
|`age`            |    integer    |                              |
|`hosting`        |    boolean    | not null                     |
|`city`           |    string     | indexed                      |
|`country`        |    string     | indexed                      |
|`aboutMe`        |    text       |                              |
|`img_url`        |    string     |                              |
|`password_digest`|    string     | not null                     |
|`session_token`  |    string     | not null, indexed, unique    | 
|`created_at`     |    datetime   | not null                     |
|`updated_at`     |    datetime   | not null                     |

## locations
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`city`           |   string      | not null, indexed      |
|`country`        |   string      | not null, indexed      |
|`img_url`        |   string      | not null               |
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |

## bookings
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`traveler_id`    |   integer     | not null, foreign key  |
|`host_id`        |   integer     | not null, indexed      |
|`city`           |   string      | not null, indexed      |
|`country`        |   string      | not null, indexed      |
|`arrival`        |   datetime    | not null,              |
|`departure`      |   datetime    | not null,              |
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* `traveler_id` references `users`

## favorites
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`user_id`        |   integer     | not null, indexed, foreign key|
|`city`           |   string      | not null, indexed      |
|`country`        |   string      | not null, indexed      | 
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* `user_id` references `user`

## references
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`user_id`        |   integer     | not null, indexed, foreign key|
|`author_id`      |   integer     | not null, indexed, foreign key|
|`recommendation` |   boolean     | not null               |
|`rating`         |   integer     | not null               |
|`body`           |   text        |                        |
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* `author_id` references `users`
* `user_id` references `users`