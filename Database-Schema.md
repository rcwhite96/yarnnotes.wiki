## Users
| Users       | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userName    | string(50) | not null, unique|
| email       | string(255)| not null, unique|
| hashed password| string  | not null|
| createdAt  | timestamp | not null  |
| updatedAt  | timestamp | not null  |

- User has many notes
- User has many notebooks

## Notebook
| Notebook    | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userId      | integer    | not null   |
| title       | string     | not null   |
| createdAt   | timestamp  | not null   |
| updatedAt   | timestamp  | not null   |

- notebooks belong to a user
- a notebook has many notes
- userId references users table

## Notes
| Notes       | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userId      | integer    | not null   |
| notebookId  | integer    | not null   |
| title       | string     | not null   |
| hook size   | string     |            |
| needle size | integer    |            |
| yarn        | string(250)| not null   |
| description | text       | not null   |
| createdAt   | timestamp  | not null   |
| updatedAt   | timestamp  | not null   |

- notes belong to a user
- notes belong to a notebook
- userId references users table
- notebookId reference Notebooks table