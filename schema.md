# Database Schema
## **users**

|   column name   | data type |          details          |
|:---------------:|:---------:|:-------------------------:|
|        id       |  integer  |   not null, primary key   |
|      email      |   string  |     not null, indexed     |
|    first_name   |   string  |          not null         |
|    last_name    |   string  |          not null         |
|  session_token  |   string  | not null, indexed, unique |
| password_digest |   string  |          not null         |
|    created_at   |  datetime |          not null         |
|    updated_at   |  datetime |          not null         |

## **businesses**

|  column name | data type |             details            |
|:------------:|:---------:|:------------------------------:|
|      id      |  integer  |      not null, primary key     |
|     name     |   string  |            not null            |
|     price    |   string  |            not null            |
|   location   |   string  |            not null            |
| phone_number |  integer  |            not null            |
|    user_id   |  integer  | not null, foreign key, indexed |
|  created_at  |  datetime |            not null            |
|  updated_at  |  datetime |            not null            |
* price presence: inclusion: {in: ['$', '$$', '$$$', '$$$$', '$$$$$']}

## **tags**

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|     name    |   string  |   not null, indexed   |
|  created_at |  datetime |        not null       |
|  updated_at |  datetime |        not null       |

## **taggings**

| column name | data type |        details        |
|:-----------:|:---------:|:---------------------:|
|      id     |  integer  | not null, primary key |
|    tag_id   |  integer  | not null, foreign key |
| business_id |  integer  | not null, foreign key |
|  created_at |  datetime |        not null       |
|  updated_at |  datetime |        not null       |
* index on [business_id, tag_id], unique: true

## **reviews**

| column name | data type |             details            |
|:-----------:|:---------:|:------------------------------:|
|      id     |  integer  |      not null, primary key     |
|   user_id   |  integer  | not null, foreign key, indexed |
| business_id |  integer  | not null, foreign key, indexed |
|     body    |    text   |            not null            |
|    rating   |  integer  |            not null            |
|  created_at |  datetime |            not null            |
|  updated_at |  datetime |            not null            |
* rating presence: inclusion: {in: [1, 2, 3, 4, 5]}