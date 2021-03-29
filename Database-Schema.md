# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userName | varchar | Not Null, Unique, 30 chars or less |
| firstName | varchar | Not Null, 30 chars or less |
| lastName | varchar | Not Null, 30 chars or less |
| email | varchar | Not Null, Unique, 50 chars or less |
| hashedPassword | string.binary | Not Null |
| profileImage | text | Nullable |
| following | array | Not Null, Default: [] |
| followers | array | Not Null, Default: [] |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* Unique index on `[username, email]`
* Migration `hasMany` `Posts` association.
* Migration `hasMany` `Comments` association.
* Migration `hasMany` `Likes` association.

***

  
***
## Visual Aid
![Schema](https://drawsql.app/aaprojects/diagrams/golfhub)
***

