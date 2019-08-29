## `Users`
column name     | data type | details
----------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`username `       | string    | not null, indexed, unique
`password_digest` | string    | not null
`session_token`   | string    | not null, indexed, unique
`description`     | text      |
`job_role`        | string    |
`personal_url`    | string    |


## `Collections`
column name | data type | details
------------|-----------|---------
 `id`       | integer   | not null, primary key
 `title`    | string    | not null
 `body`     | text      | not null
 `user_id`  | integer   | not null

## `Jobs`
column name | data type | details
------------|-----------|---------
 `id`       | integer   | not null
 `title`    | string    | not null
 `body`     | text      | not null
 `location` | string    |  not null


## `Talent`
column name     | data type | details
----------------|----------|---------
 `id`           | integer  | not null
 `user_id`      | integer  | not null

## `Apply Table`
column name |data type| details
------------|---------|---------
 `id`       | integer | not null
 `job_id`   | integer | not null
 `talent_id`| integer | not null


## `Website`
column name|data type| details
----------|----------|---------
 `id`     | integer  | not null
 `title`  | string   | not null
 `url`    | string   | not null
 `description` | text | not null
 `img_url` | string  | not null
 `user_id` | integer | not null
 `score_avg`| integer  | not null

## `Votes`
column name  | data type| details
-------------|----------|---------
 `id`        | integer  | not null
 `user_id`   | integer  | not null
 `website_id`| integer  | not null

## `Comments`
column name | data type | details
----------|----------|---------
 `id`     | integer  | not null
 `body`   | text     | not null
 `user_id`| integer  | not null
 `website_id`| integer  | not null