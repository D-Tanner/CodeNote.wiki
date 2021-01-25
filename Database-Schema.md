# Users
| column name | data type | details |
|-------------|------------|--------|
| id | integer | not null, primary key |
| username | string | not null, unique |
| email | string | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null|

- Users hasMany Notes association


# Notes
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| title | string |  | 
| content | text |  |
| userId | integer | not null, foreign key |
| isBookmarked | boolean | not null|
| isPublic | boolean | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null|

- userId references Users table
- Notes belongsTo Users association
- Notes hasMany Images association

# Images
|column name | data type | details|
|-------------|-----------|-------|
| id | integer | not null, primary key | 
| url | string |  | 
| content | text |  |
| noteId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null|

- noteId references Notes table
- Image belongsTo Notes association
