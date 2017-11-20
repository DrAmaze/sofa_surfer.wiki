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
|`traveler` 
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |

## favorites
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`user_id`        |   integer     | not null, indexed, foreign key|
|`city`           |   string      | not null, indexed      |
|`country`        |   string      | not null, indexed      | 
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |

## references
|**column name**  | **data type** | **details**            |
|-----------------|---------------|------------------------|  
|`id`             |   integer     | not null, primary key  | 
|`user`           |   string      | not null               |
|`author_id`      |   integer     | not null, foreign key  |
|`recommendation` |   boolean     | not null               |
|`rating`         |   integer     | not null               |
|`body`           |   text        |                        |
|`created_at`     |   datetime    | not null               |
|`updated_at`     |   datetime    | not null               |
* author_id references users