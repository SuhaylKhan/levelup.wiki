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

| Column Name | Datatype    | Constraints  |
|-------------|-------------|--------------|
| id          | INTEGER     | PK, NOT NULL |
| hostId      | INTEGER     | NOT NULL, FK |
| groupId     | INTEGER     | NOT NULL, FK |
| venueId     | INTEGER     | FK           |
| name        | STRING(100) | NOT NULL     |
| description | TEXT        | NOT NULL     |
| date        | DATE        | NOT NULL     |
| capacity    | INTEGER     | NOT NULL     |
| inPerson    | BOOLEAN     | NOT NULL     |
| createdAt   | TIMESTAMP   | NOT NULL     |
| updatedAt   | TIMESTAMP   | NOT NULL     |

- `hostId` references `Users` table
- `groupId` references `Groups` table
- `venueId` references `Venues` table

# Venues

| Column Name | Datatype    | Constraints      |
|-------------|-------------|------------------|
| id          | INTEGER     | PK, NOT NULL     |
| name        | STRING(100) | NOT NULL         |
| address     | STRING(255) | NOT NULL, UNIQUE |
| city        | STRING(100) | NOT NULL         |
| state       | STRING(50)  | NOT NULL         |
| zipCode     | STRING(25)  | NOT NULL         |
| lat         | DECIMAL     | NOT NULL         |
| lng         | DECIMAL     | NOT NULL         |
| createdAt   | TIMESTAMP   | NOT NULL         |
| updatedAt   | TIMESTAMP   | NOT NULL         |

# Members

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| userId      | INTEGER   | NOT NULL, FK |
| groupId     | INTEGER   | NOT NULL, FK |
| createdAt   | TIMESTAMP | NOT NULL     |
| updatedAt   | TIMESTAMP | NOT NULL     |

- `userId` references `Users` table
- `groupId` references `Groups` table

# RSVPs

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| eventId     | INTEGER   | NOT NULL, FK |
| userId      | INTEGER   | NOT NULL, FK |
| createdAt   | TIMESTAMP | NOT NULL     |
| updatedAt   | TIMESTAMP | NOT NULL     |

- `eventId` references `Events` table
- `userId` references `Users` table

# Comments

| Column Name | Datatype  | Constraints  |
|-------------|-----------|--------------|
| id          | INTEGER   | PK, NOT NULL |
| userId      | INTEGER   | NOT NULL, FK |
| groupId     | INTEGER   | NOT NULL, FK |
| content     | TEXT      | NOT NULL     |
| createdAt   | TIMESTAMP | NOT NULL     |
| updatedAt   | TIMESTAMP | NOT NULL     |

- `userId` references `Users` table
- `groupId` references `Groups` table