![](https://previews.dropbox.com/p/thumb/ABOQ0USGf1Pg22NFJhDljU1NCLAat01tt-AXY9YN-8sWqhILfBYpdixIQJefIUDsURDyEV14toaO1jpgMmYWiH8ziymO6uPe3GH73lA0udvq4Z4B9QOVdwDKasAlh6vzt_RwMtISjvKCf9w3ZsZHi7QggUCdFpTdnew3zEKRIl8XWV6opP6ue8Ul-QG0MGtdOuGP19LPhVVePSeUWnvyp-muEZ5v1Vv9eYmweAZyI_tI2M1lFycSQ7iNZHxuzqWil5X4r767qNCBeqOFFYQDCPUDg5V3gZvSyfCF-Xx9N78gVRKJfBmnqDc3O1yNeWE4AUqbEL_824368vPCpQ5QHPw7G_s-6G6F4HFXPnDH72ClMA/p.png?fv_content=true&size_mode=5)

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
| location     | string    | not null              |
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
| spot_id     | integer.  | not null              |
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
- `user_id` references `users` table
