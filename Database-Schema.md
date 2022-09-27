![Screen Shot 2022-09-27 at 10 59 03 AM](https://user-images.githubusercontent.com/101391912/192601905-b6fa24e5-fba7-4523-8258-ddb9f1b878d7.png)

 ** Users Table **
| Column      | Data Types | Details     |
|-------------|------------|-------------|
| id          | integer    | primary key |
| first_name  | string     |             |
| last_name   | string     |             |
| phone       | integer    |             |
| password    | string     |             |
| email       | string     |             |
| profile_pic | url        |             |


** Businesses Table **
| Column      | Data Types | Details     |
|-------------|------------|-------------|
| id          | integer    | primary key |
| name        | string     |             |
| description | string     |             |
| phone       | integer    |             |
| address     | string     |             |
| city        | string     |             |
| zip         | integer    |             |
| country     | string     |             |
| owner_id    | integer    | foreign key |
| email       | string     |             |
| image       | url        |             |

* owner_id references users table

** Review Table **
| Column      | Data Types | Details     |
|-------------|------------|-------------|
| id          | integer    | primary key |
| user_id     | integer    | foreign key |
| business_id | integer    | foreign key |
| reviews     | string     |             |
| rating      | integer    |             | 

* user_id references users table
* business_id references businesses table
