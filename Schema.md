### Users:

|**Column name**   |**Data type**    |**Details**                        
|:-----------------|:----------------|:---------------------------------
| `id`             | integer         | not null, primary key             
| `username`       | string          | not null, indexed, unique
| `email`          | string          | not null, indexed, unique
| `img_url`        | string          | not null
| `password_digest`| string          | not null
| `session_token`  | string          | not null, indexed, unique
| `created_at`     | datetime        | not null
| `updated_at`     | datetime        | not null

***
## ** Board Components **
***

### Boards

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key
| `title`          | string          | not null, indexed
| `admin_id`       | integer         | not null,

* `admin_id` references users
* Unique index for each user's boards (no repeat boards for user)
* Each board `has_many` members
* Each board `belongs_to` an admin

### Lists

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key, indexed    |
| `title`          | string          | not null                          |
| `board_id` (?)   | integer         | not null

* Each list `has_many` cards

### Cards

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key, indexed    |
| `title`          | string          | not null
| `description`    | text            | not null
| `taggings`       | integer (?)     |

* Each card `has_many` comments

***
## ** Card components **
***


### Comments

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key, indexed    |
| `body`           | text            | not null
| `card_id`        | integer         | not null
| `user_id`        | integer         | not null

### Labels

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key, indexed    |
| `title`          | string          | not null
| `color`          | string          | not null

### Labelings

|**Column name**   |**Data type**    |**Details**                        |
|------------------|:----------------|:----------------------------------|
| `id`             | integer         | not null, primary key, indexed    |
| `card_id`        | integer         | not null
| `tag_id`         | integer         | not null
