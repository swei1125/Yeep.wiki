# Database Schema
## **`users`**

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
|       `id`        |  integer  |   not null, primary key   |
|      `email`      |   string  |     not null, indexed     |
|   `first_name`    |   string  |          not null         |
|   `last_name`     |   string  |          not null         |
|  `session_token`  |   string  | not null, indexed, unique |
| `password_digest` |   string  |          not null         |
| `profile_img`     |   string  |                           |
|    `created_at`   |  datetime |          not null         |
|    `updated_at`   |  datetime |          not null         |
* index on `email, unique: true`
* index on `session_token, unique: true`


## **`businesses`**

|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|      `id`      |  integer  |      not null, primary key     |
|     `name`     |   string  |       not null, indexed        |
|     `price`    |   string  |            not null            |
|   `address`    |   string  |            not null            |
|   `city`       |   string  |            not null            |
|   `latitude`   |   float  |            not null            |
|   `longitude`  |   float  |            not null            |
| `phone_number` |  integer  |            not null            |
|    `user_id`   |  integer  | not null, foreign key, indexed |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |
* price `presence: inclusion: {in: ['$', '$$', '$$$', '$$$$', '$$$$$']}`
* index on `name`
* index on `user_id`
* `user_id` references `users`

## **`tags`**

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      `id`     |  integer  | not null, primary key |
|     `name`    |   string  |   not null, indexed   |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |
* index on `name, unique: true`

## **`taggings`**

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      `id`     |  integer  | not null, primary key |
|    `tag_id`   |  integer  | not null, foreign key |
| `biz_id`      |  integer  | not null, foreign key, indexed |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |
* index on `[biz_id, tag_id], unique: true`
* index on `tag_id`
* `tag_id` references `tags`
* `biz_id` references `businesses`

## **`reviews`**

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      `id`     |  integer  |      not null, primary key     |
|   `user_id`   |  integer  | not null, foreign key, indexed |
| `biz_id` |  integer  | not null, foreign key, indexed |
|     `body`    |    text   |            not null            |
|    `rating`   |  integer  |            not null            |
|  `created_at` |  datetime |            not null            |
|  `updated_at` |  datetime |            not null            |
* rating `presence: inclusion: {in: [1, 2, 3, 4, 5]}`
* index on `user_id`
* index on `biz_id`
* `user_id` references `users`
* `biz_id` references `businesses`