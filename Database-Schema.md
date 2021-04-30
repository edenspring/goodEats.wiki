![Database Schema](https://github.com/edenspring/goodEats/blob/main/goodEatsDBSchema.png)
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
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| user_id          | integer   | not null, foreign key |
| recipe_id        | integer   | not null, foreign key |

# reviews
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| review           | text      | not null              |
| user_id          | integer   | not null, foreign key |
| recipe_id        | integer   | not null, foreign key |

# recipe_boxes
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| name             | varchar   | not null              |
| user_id          | integer   | not null, foreign key |

# recipe_box_join_table
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| recipe_id        | integer   | not null, foreign key |
| recipe_box_id    | integer   | not null, foreign key |

# recipes
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| name             | varchar   | not null, unique      |
| email            | email     | not null, unique      |
| created_at       | timestamp | not null              |
| updated_at       | timestamp | not null              |
| user_id          | varchar   | not null, foreign key |

# ingredients
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| name             | varchar   | not null              |
| recipe_id        | integer   | not null, foreign key |
| measurements     | text      | not null              |

# instructions
| column name      | data type | details               |
| ---------------- | --------- | --------------------- |
| id               | integer   | not null, primary key |
| specification    | text      | not null              |
| list_order       | integer   | not null              |
| recipe_id        | integer   | not null, foreign key |
