# Database Schema
## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| firstName  | string  | not null |
| lastName  | string  | not null |
| email  | datetime | not null, unique |
| password  | datetime  | not null |
## `list`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| name  | string  | not null |
| completed  | string  | not null |