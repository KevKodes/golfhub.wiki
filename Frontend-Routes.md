## User-facing routes

### `/` 
Splash page
Shows buttons linking to signup and login pages.

### `/login`
Route showing a form for user login.

### `/signup`
Route showing a form for new users sign up.

### `/dashboard`
Route displaying a user's personal feed.
   * Activity feed of the user's past round scores in individual cards
   * Each card shows course, date, and stats

### `/stats`
Route displaying the user's handicap and historical statistics

### `/add_score`
Route for the logged in user to add round scores

### `/course/:courseName`
Route showing information for a golf course
   * Course name
   * Course location (address and google maps view)
   * Description
   * Course photo
   * Score card
   * Course length, par, rating, and slope

### `/course/:courseName/feed`
Feed of user comments and photos for the specified golf course

### `/course/:courseName/explore` (Bonus)
Displays hole-by-hole distances for the course