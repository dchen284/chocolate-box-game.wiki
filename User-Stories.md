# Login/Signup

* A user that is not logged in will see a log-in/sign-up page.

# Home Page

* A user that is logged in will see the home page.
* The user can access the other pages described below by clicking links on the navigation bar.
* The Board displayed will be the one saved in the database, or a preset Board if the user is newly signed-up.
* When the user makes a Move, the Move is recorded in the database.
* When the user clicks the 'New Game' button, a new Play Session is recorded to the database.
* When the user clicks the 'Undo Last Move' button, the most recent Move is deleted from the database.

# 'Load A Specific Board' Page

* The user will see a table of available Boards to play.  These are Boards seeded from the database.
* When the user clicks a Board, the user is taken back to the home page, with that Board loaded.  This also starts a new Play Session.

# 'Users' Page

* On the navigation bar, the 'Users' link is a dropdown menu with: \<Username\>, Favorite Players, Leaderboard
  * If <Username> is selected, the user is redirected to the user's 'List of Play Sessions' page.
  * If Favorite Players is selected, the user is shown a table of Users that have been tagged as Favorite Players.
  * If Leaderboard is selected, the user is shown a table of all Users, sorted by highest total score.
    * For Favorite Players and Leaderboard, when the user clicks a Players, the user is redirected to that player's 'List of Play Sessions' Page.

# '<Username's> List of Play Sessions' Page

* This page is accessed through the 'Players' Page described above.
* The user will see a table of 'Play Sessions', played by \<Username\>.
* When the user clicks a Play Session, the user is redirected to that 'Play Session' Page.

# 'Play Session' Page

* This page displays a table of all Moves made in that Play Session.
* When the user clicks the 'Show comments' button, comments for that Move will be visible.
* When the user clicks the 'Hide comments' button, comments for that Move will be hidden.
* When the user clicks the 'Add comment' button, a comment form appears.
* When the user clicks the 'Edit comment' button, a comment form for editing appears.