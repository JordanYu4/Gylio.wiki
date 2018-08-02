### Users:

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| username         | string          | not null
| email            | string
| password_digest  | string
| session_token    | string

### Boards

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         |     |
| title            | string          |     |
| admin_id         | string          |


### Lists

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null                          |
| board_id (?)     | string          | not null


### Cards

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null
| description      | text            | not null
| taggings         | integer (?)     |
| comments         | text            |

### Comments

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| body             | text            | not null
| card_id          | integer         | not null
| user_id          | integer         | not null

### Tags

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null
| color            | string          | not null

### Taggings

|**column name**   |**data type**    |**details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| card_id          | integer         | not null
| tag_id           | integer         | not null
