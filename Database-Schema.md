Users

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|email|varchar|not null, unique|
|userName| varchar|not null, unique|
|firstName|varchar|not null|
|lasttName|varchar|not null|
|hashedPassword|varchar|not null, binary string|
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

* userId references users table

* storyId references stories table

Stories

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|title| varchar|not null, unique|
|content| text|not null,unique|
|userId|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* userId references users table

Follows

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|followerId| integer|not null, unique|
|followedId|integer|not null, unique|
|created_at|timestamp|not null|
|updated_at|timestamp|not null|

* followerId references users table

* followedId references users table

Likes

| column name | data type | details |
|-------------|-----------|---------|
| id | integer|not null, primary key|
|userId| integer|not null, unique|
|storyId| integer|not null, unique|

* userId references users table

* storyId references stories table



