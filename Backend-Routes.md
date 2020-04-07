# Backend Routes
# HTML
* GET / StaticPagesController#root
# API Endpoints
## Users
* GET /api/users/:id - returns the user's information
* POST /api/users - sign up
## Session
* POST /api/session - log in
* DELETE /api/session - log out
## Movies/TV Shows
* GET /api/movies - displays all movies under their genres
* GET /api/movies/:id - specific movie
* GET /api/genres/ - list of all genres
* GET /api/genres/movies - all movies under specific genre
## Watchlist
* POST /api/movies/:id/mylist - adds specfic movie to My List
* DELETE /api/movies/:id/mylist - removes specfic movie from My List
* GET /api/mylist/:profile_id/movies - profiles My List movies