Database Schema for the Foodstagram project.

## Schema snapshot

![](https://res.cloudinary.com/lpriya/image/upload/v1636059506/Foodstagram/db-schema_wgem1k.png)

## users

| Column Name    | Data Type     | Details                 |
| -------------- | ------------- | ---------------------   |
| id             | integer       | not null, primary key   |
| username       | string        | not null, unique        |
| full_name      | string        |                         |
| email          | string        | not null, unique        |
| hashedPassword | string        | not null                |
| profile_photo  | string        |                         |
| about          | text          |                         |
| private        | boolean       | not null, default=False |        ​
| createdAt      | datetime      | not null                |
| updatedAt      | datetime      | not null                |

## user_followers

| Column Name       | Data Type     | Details                 |
| --------------    | ------------- | ---------------------   |
| id                | integer       | not null, primary key   |
| user_id           | integer       | not null, foreign key   |
| follower_id       | integer       | not null, foreign key   |
| confirmed         | boolean       | not null, default=False |  
| createdAt         | datetime      | not null                |
| updatedAt         | datetime      | not null                |

* user_id references users
* follower_id references users

## posts

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null, foreign key |
| description       | string        | not null              |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

* user_id references users

## photos

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| post_id           | integer       | not null, foreign key |
| photo_url         | string        | not null              |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

* post_id references posts


## comments

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null, foreign key |
| post_id           | integer       | not null, foreign key |         
| content           | string        | not null              |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

* user_id references users
* post_id references posts

## likes

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null, foreign key |
| post_id           | integer       | foreign key           |
| comment_id        | integer       | foreign key           |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

* user_id references users
* post_id references posts
* comment_id references comments