# **Database Schema**

## `Users`

| column name       | data type | details
| ----------------- | --------- | ------------------------- |
| id                | integer   | not null, primary key     |
| email             | text      | not null, indexed, unique |
| first_name        | string    | not null,                 |
| last_name         | string    | not null,                 |
| birth_date        | date      | not null                  |
| about_me          | text      | not null,                 |
| is_host           | boolean   | not null                  |
| profile_url       | text      |                           |
| hashed_password   | string    | not null,                 |
| created_at        | datetime  | not null                  |
| updated-at        | datetime  | not null                  |


- index on `email, unique: true`

## `Spots`

| column name  | data type | details               |
| ------------ | --------- | --------------------- |
| id           | integer   | not null, primary key |
| name         | string    | not null              |
| description  | text      | not null              |
| location_id  | integer   | not null              |
| pet_friendly | boolean   |                       |
| private      | boolean   | not null              |
| available    | boolean   | not null              |
| user_id      | integer   | not null, foreign key |
| created_at   | datetime  | not null              |
| updated-at   | datetime  | not null              |

- `user_id` references `users` table


## `Bookings`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| spot_id     | integer   | not null, foreign key |
| user_id     | integer   | not null, foreign key |
| start_date  | date      | not null              |
| end_date    | date      | not null              |
| created_at  | datetime  | not null              |
| updated-at  | datetime  | not null              |

- `user_id` references `users` table
- `spot_id` references `spots` table

## `Images`

| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer   | not null, primary key |
| image_url   | text      | not null,             |
| spot_id     | integer   | indexed, foreign key  |
| review_id   | integer   | indexed, foreign key  |

- `spot_id` references `spots` table
- `review_id` references `reviews` table

Option 1:
-make spot_id, spot_id, message_id - nullable and validation (take care that at least one of the validations are available)

Option2:
-make seperate tables for Review_Image, because one review can have multiple images
add the message_url back into the message table

Inquery:

- How do we keep track on the images of the messages, they need to preserve the order
- using created_at
- must have content in order to add url

## `Messages`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| content           | string    | not null              |
| user_id_sender    | integer   | not null, foreign key |
| user_id_recipient | integer   | not null, foreign key |
| message_url       | text      |                       |
| created_at        | datetime  | not null              |
| updated-at        | datetime  | not null              |

- `user_id` references `users` table


## `Reviews`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| count             | integer   | not null              |
| content           | text      | not null, foreign key |
| spot_id           | integer   | not null, foreign key |
| user_id           | integer   | not null, foreign key |
| created_at        | datetime  | not null              |
| updated-at        | datetime  | not null              |


## `Locations`

| column name       | data type | details               |
| ----------------- | --------- | --------------------- |
| id                | integer   | not null, primary key |
| name              | string    | not null              |
| created_at        | datetime  | not null              |
| updated-at        | datetime  | not null              |
