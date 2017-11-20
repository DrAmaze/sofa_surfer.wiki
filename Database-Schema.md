# Database Schema

## users
|**column name**  | **data type** | **details**                  |
|-----------------|---------------|------------------------------|      
|`id`             |    integer    | not null, primary key        | 
|`username`       |    string     | not null, indexed, unique    |     
|`email`          |    string     | not null, indexed, unique    |
|`phone`          |    string     | unique                       |
|`age`            |    integer    |                              |
|`hosting`        |    boolean    | not null                     |
|`location_id`    |    integer    | not_null, foreign_key, indexed|
|`aboutMe`        |    text       |                              |
|`img_url`        |    string     |                              |
|`password_digest`|    string     | not null                     |
|`session_token`  |    string     | not null, indexed, unique    | 
|`created_at`     |    datetime   | not null                     |
|`updated_at`     |    datetime   | not null                     |
* `location_id` references `location'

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
|`host_id`        |   integer     | not null, foreign key, indexed|
|`location_id`    |    integer    | not_null, foreign_key, indexed|
|`arrival`        |   datetime    | not null,              |
|`departure`      |   datetime    | not null,              |
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* `traveler_id` references `users`
* `host_id` references `users' through 'location`
* `location_id` references `location`

## favorites
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`user_id`        |   integer     | not null, indexed, foreign key|
|`location_id`    |    integer    | not_null, foreign_key, indexed|
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* `user_id` references `user`
* `location_id` references `location`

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