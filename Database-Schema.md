# Database Scheme

## users

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| username          | string        | not null, unique      |
| email             | string        | not null, unique      |
| hashedPassword    | string        | not null              |
| profile_photo_url | string        |                       |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

## user_followers

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null, unique      |
| follower_id       | integer       | not null, unique      |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

## photos

## comments

## likes