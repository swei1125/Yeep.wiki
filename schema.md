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
|   `latitude`   |   string  |            not null            |
|   `longitude`  |   string  |            not null            |
| `phone_number` |  integer  |            not null            |
|    `user_id`   |  integer  | not null, foreign key, indexed |
|  `created_at`  |  datetime |            not null            |
|  `updated_at`  |  datetime |            not null            |
* price `presence: inclusion: {in: ['$', '$$', '$$$', '$$$$', '$$$$$']}`
* index on `name`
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
| `business_id` |  integer  | not null, foreign key, indexed |
|  `created_at` |  datetime |        not null       |
|  `updated_at` |  datetime |        not null       |
* index on `[business_id, tag_id], unique: true`
* index on `business_id`
* `tag_id` references `tags`
* `business_id` references `businesses`

## **`reviews`**

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      `id`     |  integer  |      not null, primary key     |
|   `user_id`   |  integer  | not null, foreign key, indexed |
| `business_id` |  integer  | not null, foreign key, indexed |
|     `body`    |    text   |            not null            |
|    `rating`   |  integer  |            not null            |
|  `created_at` |  datetime |            not null            |
|  `updated_at` |  datetime |            not null            |
* rating `presence: inclusion: {in: [1, 2, 3, 4, 5]}`
* index on `user_id`
* index on `business_id`
* `user_id` references `users`
* `business_id` references `businesses`