# Database Scheme

## users

| Column Name    | Data Type     | Details               |
| -------------- | ------------- | --------------------- |
| id             | integer       | not null, primary key |
| username       | string        | not null, unique      |
| email          | string        | not null, unique      |
| hashedPassword | string        | not null              |
| about          | text          |                       |
| full_name      | string        |                       |
| profile_photo  | string        |                       |        ​
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

## user_followers

| Column Name       | Data Type     | Details               |
| --------------    | ------------- | --------------------- |
| id                | integer       | not null, primary key |
| user_id           | integer       | not null,             |
| follower_id       | integer       | not null,             |
| createdAt         | datetime      | not null              |
| updatedAt         | datetime      | not null              |

## photos

## comments

## likes