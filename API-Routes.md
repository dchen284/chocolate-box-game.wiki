# Auth

* /auth/login [POST] - Log in the user.
* /auth/logout [GET] - Log out the user.
* /auth/signup [POST] - Sign up a new user.

# Boards

* /boards [GET] - Get all Boards (to show on the Boards page)
* /boards/<board_id>/play_session [GET] - Get Play Sessions belonging to that board (for the leaderboard of that Board)

# Users

* /users/<user_id>/favorite_players [GET] - Get all Favorite Players for a given user.
* /users/<user_id>/favorite_players [POST] - Add a new Favorite Player for a given user.
* /users/<user_id>/favorite_players/<favorite_player_id> [DELETE] - Delete a new Favorite Player for a given user.
* /users/<user_id>/play_sessions [GET] - Get all Play Sessions for a given user.
* /users/<user_id>/play_sessions [POST] - Add a new Play Session for a given user.

# Play Sessions

* /play_sessions/<session_id> [GET] - Get a specific Play Session (for loading up a Play Session on the game board)
* /play_sessions/<session_id> [PUT] - Edit a specific Play Session (such as making a new move or undoing a move)
* /play_sessions/<session_id>/comments [GET] - Create all Comments for a specific Play Session
* /play_sessions/<session_id>/comments [POST] - Create a new Comment for a specific Play Session
* /play_sessions/<session_id>/comments/<comment_id> [PUT] - Edit a new Comment for a specific Play Session
* /play_sessions/<session_id>/comments/<comment_id> [DELETE] - Edit a new Comment for a specific Play Session