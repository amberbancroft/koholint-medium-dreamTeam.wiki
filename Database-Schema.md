Users
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userName| varchar|not null, unique|
|email|varchar|not null, indexed, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Comments
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|content| varchar|not null|
|userId|varchar|not null, unique|
|storyId|varchar|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Stories
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|content| varchar|not null|
|userId|varchar|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Follows
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|followerId| integer|not null, unique|
|followedId|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

Likes
| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId| integer|not null, unique|
|storyId| integer|not null, unique|




