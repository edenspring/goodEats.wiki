https://dbdiagram.io/d/6089e196b29a09603d129996

# users
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| username         | varchar   | not null, unique      |
| email            | email     | not null, unique      |
| hashed_password  | varchar   | not null              |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |

# likes

# reviews

# recipe_boxes

# recipe_box_join_table

# recipes

# ingredients

# instructions
