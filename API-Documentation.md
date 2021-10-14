## API-Routes
 - This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for the following specific features.

### Pagination
 - A user clicking on this will be sent back a JSON object with array of movies which can then be rendered
    * GET /api/genres/:id

### Ratings (with stars)
 - A user can click on how many stars they would like to rate a movie and this is updated dynamically on the specific movie
    * POST /api/movies/:id/ratings
    * PUT /api/movies/:id/ratings