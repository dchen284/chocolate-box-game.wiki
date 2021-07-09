![Imgur](https://i.imgur.com/KDj0P68.png)

```
Table Users {
  id int [pk, increment] 
  username varchar
  hashed_password varbinary
  current_session_id int
}

Table favorited_by {
  id int [pk, increment]
  owner_id int [ref: > Users.id]
  favorite_id int [ref: > Users.id]
}

Table PlaySessions {
  id int [pk, increment]
  score int
  moves varchar
  tiles varchar
  user_id int [ref: > Users.id]
  board_id int [ref: > Boards.id]
  timestamp timestamp
}

Table Comments {
  id int [pk, increment]
  user_id int [ref: > Users.id]
  play_session_id int [ref: > PlaySessions.id]
  body varchar
  timestamp timestamp
}

Table Boards {
  id int [pk, increment]
  initial_board_setup varchar
  initial_tiles varchar
  timestamp timestamp
}
```