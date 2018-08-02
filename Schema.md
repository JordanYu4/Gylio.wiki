### Users:

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| username         | string          | not null
| email            | string
| password_digest  | string
| session_token    | string

### Boards

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         |     |
| title            | string          |     |
| admin_id         | string          |


### Lists

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null                          |
| board_id (?)     | string          | not null


### Cards

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null
| description      | text            | not null
| taggings         | integer (?)     |
| comments         | text            |

### Comments

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| body             | text            | not null
| card_id          | integer         | not null
| user_id          | integer         | not null

### Tags

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| title            | string          | not null
| color            | string          | not null

### Taggings

|**Column name**   |**Data type**    |**Details**                        |
|------------------|-----------------|-----------------------------------|
| id               | integer         | not null, primary key, indexed    |
| card_id          | integer         | not null
| tag_id           | integer         | not null
