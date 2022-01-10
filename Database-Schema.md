![Database Schema](https://github.com/SuhaylKhan/levelup/blob/main/wiki-images/lvlup-db-schema.png)

# Users

| Column Name    | Datatype      | Constraints      |
|----------------|---------------|------------------|
| id             | INTEGER       | PK, NOT NULL     |
| fullName       | STRING(100)   | NOT NULL         |
| username       | STRING(50)    | NOT NULL, UNIQUE |
| email          | STRING(255)   | NOT NULL, UNIQUE |
| hashedPassword | STRING.BINARY | NOT NULL         |
| createdAt      | TIMESTAMP     | NOT NULL         |
| updatedAt      | TIMESTAMP     | NOT NULL         |

# Groups

| Column Name | Datatype    | Constraints      |
|-------------|-------------|------------------|
| id          | INTEGER     | PK, NOT NULL     |
| adminId     | INTEGER     | NOT NULL, FK     |
| name        | STRING(100) | NOT NULL, UNIQUE |
| description | TEXT        | NOT NULL         |
| createdAt   | TIMESTAMP   | NOT NULL         |
| updatedAt   | TIMESTAMP   | NOT NULL         |

- `adminId` references `Users` table

# Events

# Venues

# Members

# RSVPs

# Comments