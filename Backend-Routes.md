# Backend Routes
# HTML
* GET / StaticPagesController#root
# API Endpoints
## Users
* GET /api/users - returns the user's information
* POST /api/users - sign up
## Session
* POST /api/session - log in
* DELETE /api/session - log out
## Movies/TV Shows
* GET /api/movies - displays all movies under their genres
* GET /api/movies/:id - specific movie
* GET /api/genres/ - all movies under specific genre
* GET /api/mylist/:profile_id/movies - profiles My List movies
## Watchlist
* POST /api/movies/:id/mylist - adds specfic movie to My List
* DELETE /api/movies/:id/mylist - removes specfic movie from My List