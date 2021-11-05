## Users
| Users       | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userName    | string(50) | not null, unique|
| email       | string(255)| not null, unique|
| hashed password| string  | not null|
| createdAt  | timestamp | not null  |
| updatedAt  | timestamp | not null  |

## Notebook
| Notebook    | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userId      | integer    | not null   |
| title       | string     | not null   |
| createdAt   | timestamp  | not null   |
| updatedAt   | timestamp  | not null   |

- userId references users table

## Notes
| Notes       | Data Type  | Details    |
|-------------|------------|------------|
| ID          | integer    | PK Not Null|
| userId      | integer    | not null   |
| notebookId  | integer    | not null   |
| title       | string     | not null   |
| content     | text       | not null   |
| createdAt   | timestamp  | not null   |
| updatedAt   | timestamp  | not null   |

- userId references users table
- notebookId reference Notebooks table