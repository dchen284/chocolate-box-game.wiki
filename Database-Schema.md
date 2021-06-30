![Imgur](https://i.imgur.com/3NF1pEa.png)

```
Table Users {
  id int [pk, increment] 
  username varchar
  hashedPassword varbinary
  currentSessionId int
}

Table FavoritePlayers {
  id int [pk, increment]
  ownerId int [ref: > Users.id]
  favoriteId int [ref: > Users.id]
}

Table PlaySessions {
  id int [pk, increment]
  score int
  moves varchar
  userId int [ref: > Users.id]
  boardId int [ref: > Boards.id]
  timestamp timestamp
}

Table Comments {
  id int [pk, increment]
  userId int [ref: > Users.id]
  playSessionId int [ref: > PlaySessions.id]
  body varchar
  timestamp timestamp
}

Table Boards {
  id int [pk, increment]
  initialBoardSetup varchar
  timestamp timestamp
}
```