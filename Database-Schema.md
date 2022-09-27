![Screen Shot 2022-09-27 at 10 59 03 AM](https://user-images.githubusercontent.com/101391912/192601905-b6fa24e5-fba7-4523-8258-ddb9f1b878d7.png)

 ** Users Table **
| Column          | Data Types | Details     |
| id              | integer    | primary key |
| first_name      | string     | not null    |
| last_name       | string     | not null    |
| phone           | integer    |             |
| email           | string     | not null    |
| password        | string     | not null    |
| image           | string     |             |



 ** Businesses Table **
| Column          | Data Types | Details     |
| id              | integer    | primary key |
| name            | string     | not null    |
| phone           | integer    | not null    |
| email           | string     | not null    |
| image           | url        |             |
| description     | string     |             |
| address         | string     |             |
| city            | string     |             |
| zip             | integer    |             |
| country         | string     |             |
| owner_id        | integer    |             |



 ** Review Table **
| Column          | Data Types | Details     |
| id              | integer    | primary key |
| user_id         | integer    | not null    |
| business_id     | integer    | not null    |
| reviews         | string     |             |
| rating          | integer    | not null    |