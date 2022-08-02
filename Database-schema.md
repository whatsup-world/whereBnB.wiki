<img width="480" alt="image" src="https://user-images.githubusercontent.com/94341993/182420195-eead1d9f-21e6-4384-a4fc-70d838051869.png">


## `users` 
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| username | string(30) | not null, unique |
| email | string(255) | not null, unique |
| hashedPassword | string(255) | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `houses`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| userId | integer | not null, foreign key|
| address | string(50) | not null, unique |
| city | string(50) | not null |
| state | string(50) | not null |
| zip | integer | not null |
| description | text(1000) | not null |
| price | integer | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `userId` references `users` table

## `bookings`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| houseId | integer | not null, foreign key|
| userId | integer | not null, foreign key|
| startDate | datetime | not null |
| endDate | datetime | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `userId` references `users` table
* `houseId` references `houses` table

## `images`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| houseId | integer(500) | nullable, foreign key|
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `houseId` references `houses` table


## `bookmarks`
| Col Name | Data Type | Details |
|---|---|---|
| id | integer | not null, pk |
| houseId | integer | not null, foreign key|
| userId | integer | not null, foreign key|
| created_at | timestamp | not null |
| updated_at | timestamp | not null |
* `houseId` references `houses` table
* `userId` references `users` table