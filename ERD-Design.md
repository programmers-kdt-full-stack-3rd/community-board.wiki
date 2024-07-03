https://dbdiagram.io/d/66839ed19939893daeca688e

![ERD](https://github.com/programmers-kdt-full-stack-3rd/community-board/assets/24228737/79f43b06-ead7-48b8-bafb-a95da650d728)

```
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs
TABLE users {
    id integer [primary key]
    email VARCHAR UNIQUE
    nickname VARCHAR
    password TEXT
    salt TEXT
}

Table posts {
  id integer [primary key]
  title varchar
  content text
  author_id integer
  created_at timestamp
  updated_at timestamp
  views integer
}

Table post_likes {
  id integer [primary key]
  post_id integer
  user_id integer
  created_at timestamp
}

Table comments {
  id integer [primary key]
  content text
  author_id integer
  created_at timestamp
  updated_at timestamp
}

Table comment_likes {
  id integer [primary key]
  comment_id integer
  user_id integer
  created_at timestamp
}

Table refresh_token {
  id integer [primary key]
  user_id integer
  token text
  expired_at TIMESTAMP
}

Ref : posts.author_id > users.id
Ref : post_likes.post_id > posts.id
Ref : post_likes.user_id > users.id
Ref : comments.author_id > users.id
Ref : comment_likes.comment_id > comments.id
Ref : comment_likes.user_id > users.id
Ref : refresh_token.user_id > users.id
```