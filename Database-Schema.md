# Database Schema
[golfhub database schema](https://drawsql.app/aaprojects/diagrams/golfhub)

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userName | varchar | Not Null, Unique, 30 chars or less |
| email | varchar | Not Null, Unique, 50 chars or less |
| hashedPassword | string.binary | Not Null |
| profileImageURL | varchar | Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`
* Migration `hasMany` `Scores` association.

***

## Rounds

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| courseId | integer | Foreign Key, Not Null |
| teeboxId | integer | Foreign Key, Not Null |
| roundDate | datetime | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userId` references `Users` table.
* `courseId` references `Courses` table.
* `teeboxId` references `Teeboxes` table.
* Migration `belongsTo` `Users` association.
* Migration `belongsTo` `Courses` association.
* Migration `belongsTo` `Teeboxes` association.

***

## Teeboxes

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| teeboxName | varchar | Not Null, 30 chars or less |
| courseId | integer | Foreign Key, Not Null |
| frontYardage | integer | Not Null |
| backYardage | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `courseId` references `Courses` table.
* Migration `belongsTo` `Courses` association.

***

## Courses

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| courseName | varchar | Not Null, Unique, 70 chars or less |
| address | varchar | Not Null, 100 chars or less |
| location | varchar | Not Null, 30 chars or less |
| description | varchar | 5000 chars or less |
| imageURL | varchar | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[courseName]`
* Migration `hasMany` `Teeboxes` association.
* Migration `hasMany` `Rounds` association.
* Migration `hasMany` `Ratings` association.
  
***

## Ratings

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| teeboxId | integer | Foreign Key, Not Null |
| courseId | integer | Foreign Key, Not Null |
| slope | integer | Not Null |
| rating | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `courseId` references `Courses` table.
* `teeboxId` references `Teeboxes` table.

***

## Scores

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| roundId | integer | Foreign Key, Not Null |
| holeId | integer | Foreign Key, Not Null |
| score | integer | Not Null |
| numPutts | integer | Not Null |
| fairway | boolean | Nullable |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `roundId` references `Rounds` table.
* `holeId` references `Holes` table.

***

## Holes

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| courseId | integer | Foreign Key, Not Null |
| teeboxId | integer | Foreign Key, Not Null |
| holeNumber | integer | Not Null |
| par | integer | Not Null |
| yardage | integer | Not Null |
| handicap | integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `courseId` references `Courses` table.
* `teeboxId` references `Teeboxes` table.
* Migration `hasMany` `Scores` association.

***
