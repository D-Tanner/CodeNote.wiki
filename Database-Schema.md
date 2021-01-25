# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updated | datetime | not null|

- Users hasMany Notes association


# Notes
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| title | string |  | 
| content | text |  |
| userId | integer | not null, foreign key |
| isBookmarked | integer | not null, foreign key |
| isPublic | integer | not null, foreign key |
| createdAt | datetime | not null |
| updated | datetime | not null|

- userId references Users table
- Notes belongsTo Users association
