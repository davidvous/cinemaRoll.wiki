### Sign-Up
 - As any type of user, I want to see the sign-up button prominently displayed on the top of the page
   - [ ] Have a button in the top-right nav bar
 - When I click on the button, I want a form displayed that will allow me to create an account with the website, so I can use it.
   - [ ] Renders log-in form on top of current page without reloading
   - [ ] The form has:
      - [ ] `email` and `password` and `confirmPassword` fields
      - [ ] `submit` button
      - [ ] Use `post` method with action of `/signup`
   - [ ] Once user is signed-up, redirect them to the homepage with signed-in credential

### Sign-In
  - As any type of user, I want to see the sign-in / sign-up button prominently displayed on the top of the page
   - [ ] Have a button in the top-right nav bar
  - When I click on the sign-in button, I want to be able to log in, so I can use the website
    - [ ] Renders log-in form on top of current page without reloading
    - [ ] The form has:
       - [ ] `email` and `password` fields
       - [ ] `submit` button
       - [ ] Use `post` method with action of `/login`
    - [ ] Once signed in, redirected to home page as logged-in user
    - [ ] Clear error validation with pre-filled `email` field


### Sign-Out
 - As a logged-in user, I want to see the `sign-out` button prominently displayed on the top of the page
   - [ ] Sign-out button replaces the two sign-in and sign-up buttons in the nav bar
   - [ ] When you click on itL
      - [ ] it should terminate your sessions
      - [ ] it should provide a clear message that you have been signed-out ("alert" "modals"??)
      - [ ] redirect to the home page ?



### Interacting with the Home page

 - As any type of user, I want to see the sign-in / sign-up button prominently displayed on the top of the page

 - As any type of user, I want to be able to see the list of top 10 rated movies.
   - [ ] Click on an individual movie, and be redirected to the page of that movie 
   - [ ] Festive posters / artwork for each movie
   - [ ] Hover on a movie poster to highlight the poster

 - As any type of user, I want to be able to search movies from the home page so that I can find the movies I like.
   - [ ] User can type search terms into the `text field` and press enter
      - [ ] needs to have a `text input field`
      - [ ] needs to have search button with a magnifying glass picture
      - [ ] needs to have `eventListers` (or `form` functionality) to trigger the actual logic
   - [ ] Once you submit your search, you will be redirected to a page with the query and the results 
   - [ ] Fuzzy search ?

 - As any type of user, I want to be able to navigate to pages with the sub-genres of movies from the home page.
   - [ ] Needs to have a div that houses all the anchors for the generes
      - [ ] The genres are gonna be grouped in a grid/flex layoout
      - [ ] Each sub-grid div is gonna have the anchors
         - [ ] Anchors are gonna be `ul` lists where each anchor is an `li` element
         - [ ] Once you click on a link, it should take you to the corresponding genre list

 - As any of type of user, I want to be able to see the footer so I can read useful information
   - [ ] We need to have our names and github links

### Interacting with Genre Lists

 - As any of type of user, I want to see the top movies of the genre, so I can see the what they are.
   - [ ] A div at the top with the description of the genre
   - [ ] A grid of movies posters
   - [ ] (stretch goal) when you mouse over a movie, a "modal"(???) shows up with movie information
      - [ ] need to decide what it's gonna show (title, rating, etc)
   - [ ] Pagination or infinit scrolling


### Interacting with My Movies lists

 - Only as a logged-in user, I want to see the lists of movies.
   - [ ] There are three pre-defined lists: All, Currently Seeing, Want to See
   - [ ] I can also add new custom lists.
   - [ ] I can edit/delete existing custom lists.
   - [ ] I can add/edit movies to any of these lists (pre-defined or custom).

### Interacting with Search Bar
 - As a logged-in user, I want to be able to enter the title of a movie and be provided a list of closest match movies.
   - [ ] There is a form with a submit button
   - [ ] Once the form is submitted, I am redirected to another page with the results of the search.

### Interacting with the movie's page

- [ ] As any type of user, I want to be able to view the movie details page
  - When I am on a `/movies/:id` page:
    - [ ] I can view movie details, artwork, and the most recent reviews
      - So that I can read and interact with the thoughts of other movie watchers on the internet

- [ ] As a logged in user, I want to be able to add movies to my lists
   - When I am on a `/movies/:id` page:
     - [ ] I can press on the `add to list` button to add a movie to one of 3 predefined lists
       - So that I can view these movies later

- [ ] As a logged in user, I want to be able to leave reviews on the movie page
    - When I am on a `/movies/:id` page:
      - [ ] I can press the `add review` button to add a movie review to the page via a form
        - So that others can see and celebrate my thoughts on the given movie

- [ ] As a logged in user, I want to be able to edit my previous reviews on the movie page
    - When I am on a `/movies/:id` page:
      - [ ] I can press the `edit review` button to change my movie review
        - So that others can see my up-to-date thoughts on the movie

- [ ] As a logged in user, I want to be able to see other user's profiles
    - When I reading user reviews for a book
      - [ ] I can press on user name and see the list of reviews that this user has left
        - So that I can see what else this user has written