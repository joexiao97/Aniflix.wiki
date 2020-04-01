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

## Movies/TV Shows
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|title   | string  | not null, indexed|
|description     | string  | not null|
|genres     | string  | not null|
|type    | string  | not null| (TV Show / Movie)
|video link    | string  | not null|
|runtime   | integer  | not null|
|ratings    | integer  | |
|cast/characters     | string  | not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* comments link table belongs to Movies

## My List
|column name|data type|details|
|-----------|---------|-------|
|id         | integer | not null, primary key|
|user_id   | integer  | not null, indexed, unique|
|profile_id      | string  | not null, indexed, unique|
|movie_id | string| not null|
|created_at|datetime|not null|
|updated_at|datetime| not null|
* Belongs to User/Profile
