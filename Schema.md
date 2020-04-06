## Users
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|username   | string  | not null, indexed, unique|
|email      | string  | not null, indexed, unique|
|password_digest| string| not null|
|session_token|string|not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* Profiles Belong to User, max 5, unique id

## Shows
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|title   | string  | not null, indexed|
|description     | string  | not null|
|genres     | string  | not null|
|type    | string  | not null| (TV Show / Movie)
|runtime   | integer  | not null|
|release_date   | date  | not null|
|ratings    | integer  | |
|cast/characters     | string  | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* comments link table belongs to Movies

## MyList
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|user_id   | integer  | not null, indexed, unique|
|profile_id | integer  | not null, indexed, unique| *bonus
|movie_id | integer | not null, indexed|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* Belongs to User/Profile

## Profiles *bonus
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|user_id   | integer  | not null, indexed, unique|
|name      | string  | not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime| not null|