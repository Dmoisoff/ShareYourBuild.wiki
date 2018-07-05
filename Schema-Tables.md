User Schema

| column name   |Data-Types     | Details|
| ------------- |-------------| -----|
| id      | integer | not null, primary key |
| Username     | string      |   not null, unique, indexed |
| Email     | string      |   not null, unique |
| age     | integer      |   not null |
| picture_url     | string      |   not null |
| session_token     | string      |   not null, unique, indexed |
| Password_digest     | string      |   not null |
| create_at     | datetime      |   not null |
| update_at     | datetime      |   not null |

-index on username, unique: true
-index on session_token, unique: true

Project Schema

| column name   |Data-Types     | Details|
| ------------- |-------------| -----|
| id      | integer | not null, primary key |
| title     | string | not null, unique |
| author_id     | integer | not null |
| view_count     | integer | not null |

