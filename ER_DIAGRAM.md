ER Diagram for Todo App
========================

Entities:
--------

User
----
- _id: ObjectId (Primary Key)
- username: String (Unique, Required)
- password: String (Required, Hashed)
- createdAt: Date
- updatedAt: Date

Task
----
- _id: ObjectId (Primary Key)
- title: String (Required)
- description: String
- status: String (Enum: 'pending', 'completed', 'deleted')
- user: ObjectId (Foreign Key -> User._id)
- createdAt: Date
- updatedAt: Date

Relationships:
-------------
- User (1) -- (N) Task
  - One user can have many tasks
  - Each task belongs to exactly one user
  - Foreign key: Task.user references User._id

Diagram (Text-based):
--------------------

    +----------------+       +----------------+
    |     User       |       |     Task       |
    +----------------+       +----------------+
    | _id (PK)       |<------| _id (PK)       |
    | username       |       | title          |
    | password       |   |   | description    |
    | createdAt      |   |   | status         |
    | updatedAt      |   |   | user (FK)      |
    +----------------+   |   | createdAt      |
                         |   | updatedAt      |
                         |   +----------------+
                         |
                         | One-to-Many Relationship
                         | (User has many Tasks)

Note: This diagram shows that each User can have multiple Tasks, but each Task belongs to only one User.
The relationship is enforced through the foreign key constraint in the Task entity.