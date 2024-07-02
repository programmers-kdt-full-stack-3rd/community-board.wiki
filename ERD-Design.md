https://dbdiagram.io/d/66839ed19939893daeca688e

![schema](https://github.com/programmers-kdt-full-stack-3rd/community-board/assets/24228737/eb8c2ac3-f31e-4107-9732-693013004f20)

```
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

Ref : posts.author_id > users.id
Ref : post_likes.post_id > posts.id
Ref : post_likes.user_id > users.id
Ref : comments.author_id > users.id
Ref : comment_likes.comment_id > comments.id
Ref : comment_likes.user_id > users.id
```