# MVP Feature List


### 1. User account creation & user interactions
 - Users can
   - Sign up for a new account
   - Once they have an account, they can sign in an out
 - There will be a dedicated **demo user** log-in
 - Users have different permissions based on log-in state:
   - `Logged in`: they can do everything
   - `Not logged`: can not do the following:
      - can not view their user accounts
      - can not view or edit movie lists
      - can not leave a review
      - can not add books to movie lists from movie page
   - `Demo users`:
      - can see default movie list
      - can interact (edit/delete/add) to the default movie list
      - movie list gets reset every time they leave the site


### 2. Movies + Movie page
 - User can
   - Add a movie (??) **Who adds movies?**
   - Can view page for a single movie
 - A `movie page` will contain:
   - Rating (out of 5 stars)
   - Synopsis / Overview
   - Genres / tags
   - Cover picture
   - `Add` button to add movie to user movie list
     - If user is not logged, redirect them to log-in page
   - Display user reviews and scores on the page
   - *Fantasy land (99% certain NOT GONNA DO any of these):*
     - Director page ?? (extra credit)
     - Upvote/downvote for user comments/reviews
     - Review threads
     - Recommender system (top-scoring films from the same genre)
  

### 3. List of movies under user account

 - Users can
   - Add/delete to list of movies to watch
   - Easily move movies between lists
   - Can navigate to movie's page from the user list
 - There will 3 pre-defined lists:
   - All movies
   - Watched
   - Watching currently (relevant for long-running series)
   - Want to watch
 - Movie status should dynamically change on the movie's page
   - Movie status be settable from the movie's page
 - **Reasonable stretch goal**:
   - Users can create custom lists of movies in addition to the predefined lists


### 4. Reviews

 - Users can add reviews & scores on the movie's page
 - Other users can see the reviews


### 5. Search

- Users can search books by:
  - Title
