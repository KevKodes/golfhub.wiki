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

## Scores

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| courseId | integer | Foreign Key, Not Null |
| roundDate | datetime | Not Null |
| teebox | varchar | Not Null, 50 characters or less |
| scorecard | json | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userId` references `Users` table.
* `courseId` references `Courses` table.
* Migration `belongsTo` `Users` association.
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
| ratings | json | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[courseName]`
* Migration `hasMany` `Scores` association.
  

