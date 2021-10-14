# User-facing routes
 ## /login
  - Log in page 
     - This page display a log in form
        * GET /login
        * POST /login
 ## /signup
  - Sign up page
     - This page displays a signup form
        * GET /signup
        * POST /signup

 ## /
  - Main page
     - This page display the main page with the top 10 movies, a search bar, and also a list of genres below it. There is also a navbar at the top which users will be able to click to login or sign-up depending on their status. _If they are currently logged in_ the sign-up/login buttons will not appear, there will be a logout button, and also a link to check their current movie lists.
        * GET /

 ## /movies/:id/
  - Individual movie page
     - This page displays information regarding a specific movie. 
        * GET /movies/:id

 ## /movies/:id/reviews
  - Reviews associated with an individual movie page
     - This page displays all the reviews that users can interact with regarding a specific movie
        * GET /movies/:id/reviews
        * POST /movies/:id/reviews

 ## /movies/:id/reviews/new
   - Form page where users can submit a new review for a specific movie
     - This page displays the form for a new review
        * GET /movies/:id/reviews/new

 ## /movies/:id/reviews/:id/edit
   - Form page where users can edit their review for a specific movie
     - This page displays the form for editing a review
        * GET /movies/:id/reviews/:id/edit
        * PUT /movies/:id/reviews/:id
        * DELETE /movies/:id/reviews/:id
       
 ## /users/:id/movielists/:id
   - Page that displays the different lists that users can place their movies into
     - This page ^
        * GET /users/:id/movielists/:id
        * POST /users/:id/movielists/
        * DELETE /users/:ud/movielists/:id
        * PATCH /users/:ud/movielists/:id

 ## /genres/:id
  - Individual page for each genre
     - This page displays information regarding a specific genre of a movie.
        * GET /genres/:id



   

    